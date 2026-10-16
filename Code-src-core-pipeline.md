# `src/core/pipeline`

Step 1 of the app's pipeline: getting the data out of `Data.p4k`. It produces the two inputs everything else reads, the stock `base.ini` and the **DataForge cache** (an XML tree of the game's records), then fixes known CIG data bugs in that cache. See [Architecture](Dev-Architecture#from-datap4k-to-the-game) for where this fits.

Source: [`src/core/pipeline`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/pipeline)

Notes: [the comments that used to be in these files](Notes-src-core-pipeline), each linked to the line it described.

## `Extraction.h` / `Extraction.cpp`

**`extractBaseIni(archive, path)`** writes the archive's `Data/Localization/english/global.ini` to the channel's `base.ini`, the stock English strings, and stamps it with the archive's identity.

**`extractDataForge(archive, cacheDir, patchRoot, progress, cancel)`** rebuilds `<cacheDir>/raw/libs/foundry/records`:

1. Reads the DataForge database (`Data/Game2.dcb`; `Game.dcb` in older builds) and loads it with `engine::forge`.
2. Exports the record subtrees the app reads (below) to a **staging folder**, `raw.new`, in parallel.
3. Writes the tag table (`raw/tags.tsv`) and the vehicle definitions (`raw/vehicles/`), which aren't ordinary records.
4. Swaps the staging folder in for the old cache. The rename retries for a few seconds, because a virus scanner or the search indexer often holds files that were just written.
5. Applies the data patches (`Patcher`) and stamps the cache.

A failure or a cancel at any point leaves the previous cache in place. The result reports the record count and the patch report.

**What's cached.** `dataForgeKeepSubpaths()` lists the subtrees under `libs/foundry/records/` that are exported. It started as Smart Citizen's `DATAFORGE_KEEP_SUBPATHS` (items, ships, missions, contracts, crafting, ammo, reputation), plus what this app's own features need: mission locations, organizations, mission types, faction reputation and scopes (the Missions tab), and ground vehicles and manufacturers (the Loadout tab). Anything not listed isn't in the cache.

**Extra cache files.**

- `tags.tsv` (`writeTagTable`): one `guid<TAB>name<TAB>parent guid` line per DataForge tag. Tags all live in one database file that the record export never writes, but the mission catalog needs them to resolve locations.
- `vehicles/` (`writeVehicleDefinitions`): the vehicle implementation XMLs from `Data/Scripts/Entities/Vehicles/Implementations/Xml` (hardpoints, hull parts, variants), as text with lower-cased file names. The loadout catalog reads these.

Caches built before these features existed lack the files, and the readers cope with that.

**Freshness.** `P4kStamp` identifies the `Data.p4k` a cache came from, saved as `.p4k_stamp` beside it. `baseIniIsFresh` and `dataForgeCacheIsFresh` decide whether extraction can be skipped. **Only the size decides**: the RSI Launcher touches the archive's modification time on ordinary launches, but a real patch always changes the size of the roughly 150 GB file (issue #209). A cache with a stamp but no XML files, from an interrupted first run, doesn't count as fresh.

Because freshness only looks at the archive, adding a subtree to the keep list doesn't refresh existing caches. They pick it up on the next game patch or a manual re-extract.

## Game settings definitions

The [Game Settings](Game-Settings) tab needs three small files from `Data.p4k`, listed by `gameConfigEntries()`:

| Entry | Holds |
|---|---|
| `Data/Libs/Config/Profiles/default/attributes.xml` | Every option's name, console variable and default |
| `Data/Libs/Config/defaultProfile.xml` | Every bindable action with its default bindings, activation modes, and the Controls menu's option trees |
| `Data/Libs/Config/keybinding_localization.xml` | Input names per device and their localization keys |

**`extractGameConfig(archive, cacheDir)`** copies them, converting CryXML to text when needed, into `<cacheDir>/config/` (`gameConfigDir()`), with its own `.p4k_stamp`. The folder sits beside `raw/`, not inside it, so the DataForge folder swap never removes it.

**`gameConfigIsFresh(p4kPath, cacheDir)`** uses the same size-only rule as the other caches, and also requires all three files to be present.

**`extractDataForge`** refreshes these files as one of its last steps. A failure there doesn't fail the DataForge extraction, because the files are optional for every other feature: it's reported in `DataForgeExtraction::configError` and logged as a warning. The Game Settings page doesn't depend on a full DataForge extraction. When the files are missing or stale, it extracts just these three itself, which takes a few seconds (mostly opening the archive).

**`exportGameData(...)`** builds `game_data.json` from the archive with `engine::gamedata`, for the P4K Explorer's export button.

## `Patcher.h` / `Patcher.cpp`

Declarative fixes for bugs in CIG's data, applied to the DataForge cache right after extraction. A port of `dataforge_patcher.py`. Patch files live in `resources/patches/`, mirroring the record paths they fix, and are compiled into the app.

```json
{
  "target": "entities/scitem/ships/weapons/example.xml",
  "description": "What's wrong and why this fixes it.",
  "edits": [
    { "xpath": ".//AttachDef/Localization", "attribute": "Name",
      "expected": "@item_NameWrongKey", "set": "@item_NameRightKey" }
  ],
  "locstring_workarounds": [
    { "target": "some_key", "append_from": "other_key", "separator": "\\n\\n" }
  ]
}
```

**XML edits.** `applyPatches(patchRoot, recordsRoot)` loads each target file with pugixml, finds the XPath and changes the attribute, **only if it still equals `expected`**. So when CIG fixes the bug upstream, the patch simply stops applying instead of overwriting the fix; delete it then. A value already equal to `set` counts as already applied. Patched files are written back in unforge's exact format (`engine/xml/DotNetXmlWriter`), so the cache stays consistent.

`PatchReport` counts patches seen, files rewritten, and edits applied, already applied, mismatched (the value was neither `expected` nor `set`, so the data changed in some other way) and unmatched (the XPath found nothing). Its `summary()` goes into the extraction log; a mismatch or an unmatched edit is the sign that a patch needs attention after a game update.

**Loc-string workarounds.** Some bugs can't be fixed in the cache because the game itself reads the broken pointer from `Data.p4k`; for example, a contract whose description points at another mission's text. For those, `loadLocstringWorkarounds` and `applyLocstringWorkarounds(entries, ...)` append one loc string's value onto another's, so the game shows the intended text anyway. The enhancements generator applies these to its output (`enhancements/Generator`). Already-applied workarounds are skipped.
