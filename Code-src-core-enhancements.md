# `src/core/enhancements`

The enhancements generator: step 2 of the pipeline, and the heart of the app's in-game text. It reads the DataForge XML cache and writes the nine `*_enhancements.ini` files that get layered over `base.ini`: name tags, stat blocks, mission details and rewards, hauling routes, crafting data and more.

It's a port of Smart Citizen's `scripts/generate_enhancements_ini.py`, and its output must match the Python **byte for byte**; the generator parity test checks this. Many oddities in this folder (the order files are scanned, Python-style float formatting, exceptions that skip a record) exist to reproduce that script exactly. Before "fixing" something that looks strange here, check whether the Python does the same.

Values in the output use the literal two characters `\n` (backslash, n) as line breaks, which is how the game's loc strings encode them.

Source: [`src/core/enhancements`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/enhancements)

Notes: [the comments that used to be in these files](Notes-src-core-enhancements), each linked to the line it described.

## How a run works

```mermaid
flowchart LR
    cache[("DataForge XML cache")] --> store["RecordStore<br/>(list files once)"]
    store --> w1["Wave 1: lookups, in parallel<br/>ammo, items, controllers, armor,<br/>reputation, standings"]
    w1 --> ctx["Context"]
    ctx --> w2["Wave 2: categories, in parallel<br/>components, missiles, ship weapons,<br/>FPS weapons, ships, missions,<br/>commodities + journal, medical"]
    w2 --> wa["loc-string workarounds"]
    wa --> out["nine *_enhancements.ini<br/>beside base.ini"]
```

## `Generator.h` / `Generator.cpp`

The entry point. **`generateEnhancements(options, progress, cancel)`**:

1. Loads `base.ini` for the language being generated, plus the English `base.ini` when generating another language. Tags and annotations are derived from English descriptions (`tagLoc`), because the patterns they parse are English.
2. Scans the cache once (`RecordStore`).
3. **Wave 1**: builds the cross-reference lookups in parallel (`Lookups`).
4. **Wave 2**: runs the category passes in parallel, each producing an ordered key-to-value map.
5. Applies the loc-string workarounds from the data patches (`pipeline/Patcher`).
6. Writes each category's file beside `base.ini`, sorted by key.

**`GeneratorOptions`** carries every input: paths, which categories to generate, the Tag Builder configs, the mission section headers and which detail lines and title tags to show, stats placement, ship-name and ore-name options, and the thread count. Two ways to fill it:

- `optionsFromSettings(settings)`: from the app's settings, as the app does.
- `applyOptionsJson(options, json)`: from the same JSON `tools/parity/run_python_generator.py` takes, as `scxgen --options` does, so both generators can be run with identical options.

`kGeneratorCategories` and `outputFileName` map category ids to file names.

## `Context.h`

Everything the category passes read, built once per run (the Python's `ctx` dict): the record store, both `base.ini` maps, the Wave 1 lookups, and the options. `config(category)`, `missionHeader(key)`, `showField` and `showTitleTag` resolve options with their defaults.

## `RecordStore.h` / `RecordStore.cpp`

The cache's file list, built once and shared by every pass.

**Why order matters.** When two records point at the same loc key, the **last one processed wins**. So the generator must visit files in exactly the order the Python did: `pathlib.rglob` order, where a directory's own files come when its parent is scanned and its subdirectories later, from a LIFO stack. On top of that, directory listings follow NTFS's order (an upper-cased UTF-16 comparison, `ntfsLess`). `indexRglob`, `filesIn`, `rglob` and `glob` reproduce the Python's different ways of listing files, so each port uses the same one the original did.

## `Xml.h` / `Xml.cpp`

The generator was written against Python's lxml. This file provides the same operations over pugixml, so ported code reads almost line for line like the original:

- `XmlDoc::load(path)` parses a record (null when missing or not XML, like lxml's `ParseError`).
- `find` and `findAll` implement lxml's ElementPath: `tag`, `a/b`, `.//tag`, `.//tag[@attr='v']`.
- `iter` yields an element and its descendants in document order; `children` lists element children.
- `get` tells a missing attribute from an empty one, and `getOr` supplies a default.

## `Common.h` / `Common.cpp`

Shared pieces:

- `Loc`: an `IniMap`, insertion-ordered like a Python dict. It's used for `base.ini` and for every output.
- The section separators: `\n\n--- STATS ---\n`, `\n\n--- EFFECT ---\n`, and the one used when stats go above the text.
- `appendEnhancements(existing, block, separator, prepend)`: adds a stats block after (or before) the description, **replacing** any block from an earlier run. Running the generator twice never doubles the stats.
- `fmt(value, unit, decimals)`: the stat number format (`1,234 m/s`, `?` for missing).
- Loc-key helpers: `locKey`, `locNameKey`, `missionLocKey`, and the tests for CIG's placeholder keys and texts (`LOC_UNINITIALIZED` and similar).
- `synthesizeDescription`: a stand-in description for an item `base.ini` doesn't know.
- Record-name helpers: `extractItemSize` (`COOL_AEGS_S01_Bracer_SCItem` gives `S1`), `polyType`, `recordClassName`, `humanizeKey`.

## `Lookups.h` / `Lookups.cpp`

Wave 1: tables the category passes look things up in.

- `buildAmmoLookup`: ammo records for vehicle and FPS weapons, for damage figures.
- `buildScitemLookups`: magazines (an entity's ammo and capacity), entity display names by reference and by file name, and the component tags used in blueprint lists.
- `buildControllerLookup`: ships' flight controllers, for speeds.
- `buildArmorLookup`: ships' armor records.
- `buildReputationLookup`: reputation reward amounts.
- `buildStandings`: rank names and reputation track names, for "750 XP (Hauling)" and required ranks.

## `Categories.h` / `Categories.cpp`

The per-category passes over item and ship records: `generateComponents`, `generateMissiles`, `generateShipWeapons`, `generateFpsWeapons`, `generateShips`, `generateMedicalConsumables`.

Most are built on `scanEntityDir(store, dir, fn, loc, options)`: for every record under a folder, find its loc key, run `fn` to build the stats block, optionally add a name tag, and record the augmented value. `ScanOptions` controls the name tagger, its placement, the separator, and stats placement.

`mirrorScitemSiblings` copies enhanced values onto the other spellings of the same item's key, so every screen that shows the item gets the enhanced text.

## `Stats.h` / `Stats.cpp`

The `--- STATS ---` blocks: one function per item kind (`enhancementsShield`, `enhancementsPowerplant`, `enhancementsCooler`, `enhancementsQuantumDrive`, `enhancementsRadar`, `enhancementsMissile`, `enhancementsBombRack`, `enhancementsMiningLaser`, `enhancementsSalvageTool`, `enhancementsWeapon`, `enhancementsShip`), plus helpers for fire rates, fire modes, damage by type, resource consumption and armor.

**`PyError`**: in the Python, some records made the stats code raise, and the scan then skipped that record. `PyError` reproduces that: it's thrown where the Python would have raised (`requireFloat` on a non-number, for example) and caught by the scan, which skips the record. It can only be thrown through `raise()`, so it can't be sliced or thrown by accident.

## `Tags.h` / `Tags.cpp`

The name tags on item names (`[MIL-S1-A] Bracer`, `[IR-S2] Arrester`, `[Energy-S3] ...`), read from the item's English description and record and rendered through the Tag Builder (`core/tags`):

- `componentNameTag`: class, size and grade for components; leaner items fall back to `[TYPE-Sx]` from their "Item Type" line.
- `missileNameTag`: tracking type and size.
- `shipWeaponNameTagger`: the damage type of the weapon's ammo, plus size. Mining lasers get the component Type and Size shape instead (`miningLaserTagConfig`).
- Bare-type tags (`bareTypeTags`) for size-less items like fuel nozzles.

`RecordLookup` (records keyed by reference, kept alive with their documents) is defined here and used by the lookups.

## `Missions.h`, `MissionDetails.cpp`, `MissionRewards.cpp`

The mission half of the generator (`generateMissions`), the largest part of it. One header, two implementation files:

- **`MissionDetails.cpp`**: the MISSION DETAILS block on mission descriptions (`enhancementsMission`): engagement type (Ship, FPS, or both, from the key), difficulty, spawns (hostile, friendly and objective counts by type), turrets, reputation and XP with its track, and mission flags such as ace pilots. Each line can be turned off in the options. Also the hauling routes in titles (`Area18 > Lorville`, resolved through nested route tokens, `deriveRouteFragment`) and cargo-size shortening ("Extra Small" to "XS", `sizeAbbreviationOverrides`).
- **`MissionRewards.cpp`**: the pass itself (`generateMissions`), and the POTENTIAL BLUEPRINTS and ITEM REWARDS sections, read from contract generators and blueprint pools, with rank labels and deduplication across systems. Also the title tags (`[BP]`, `[BP?]`, `[ACE]`, reputation), and the resource-signature (`[RS ####]`) tags and breakdowns on Recco Battaglia scan and mining contracts.

`OrderedMap` is a small insertion-ordered map used where the Python relied on dict order.

## `Crafting.h` / `Crafting.cpp`

Commodities and the Mining Compendium (`generateCommodityJournal`, which returns both outputs):

- Commodity name tags like `[CF|QDRV]`: what a crafting material is used for, from the blueprint categories it appears in, using the Tag Builder's usage codes and legend.
- BLUEPRINT DATA sections on crafting materials, listing what they craft (condensed: `condenseCraftedItems`, quantum drive size ranges) and where to find them.
- Locations parsed from the Mining Compendium journal (`parseCompendiumLocations`), and the compendium entry itself, rewritten with each ore's base RS value next to its locations.
