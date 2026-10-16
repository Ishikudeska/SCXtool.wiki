# `src/core/blueprints`

The logic behind the Blueprint Tracker: which blueprints missions can award, which ones the player owns, finding owned blueprints in the game's logs, and marking owned ones in mission texts. The UI side is `app/BlueprintController`.

The hard part throughout is **matching names**. The same item appears as a bullet in a mission's "POTENTIAL BLUEPRINTS" list, as its own `item_Name` string, in the game log, and in exports from other tools. Each may carry Tag Builder tags in any style, an `[Owned]` marker, translations, or another editor's naming scheme. Much of this folder is about folding all of those to one identity.

Source: [`src/core/blueprints`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/blueprints)

Notes: [the comments that used to be in these files](Notes-src-core-blueprints), each linked to the line it described.

## `OwnedItems.h` / `OwnedItems.cpp`

Marking owned blueprints (issue #157). The user marks items they own, by display name, and `<EM4>[Owned]</EM4>` is added to those items wherever a mission lists them under its blueprint section. A port of `owned_items.py`.

- **`normalizeItemName(name, enclosings, stock)`** produces the matching identity: Unicode-normalized (NFKC), `[Owned]` removed, Tag Builder tags removed, trailing bullet annotations like `(Fuel Nozzle)` removed, whitespace collapsed, then known one-off mismatches mapped through `bulletNameAliases()` (issue #346). Tags are removed by the most reliable method available:
  1. Diffing against the item's stock text, when it's known (`stripViaStockDiff`, issue #352): whatever was added at the front or back is the tag.
  2. Otherwise by the configured bracket styles (`enclosingsFromTagConfigs` collects the styles in use, always including square brackets).
  3. Otherwise, for the "None (space only)" style, a heuristic for tag-shaped words like `Mil-S1-A` (`findNoneStyleTagWord`). It's only active when that style is configured.
- **`hasBpSection(value, header)`**: does a mission's text have a blueprint section (`POTENTIAL BLUEPRINTS`, `MULTIPLE BLUEPRINT POOLS`, or the header the user renamed it to)?
- **`extractBpItemNames(value, ...)`**: the normalized names listed in that section.
- **`applyOwnedToValue(value, owned, ...)`**: the mission text with `[Owned]` on exactly the bullets that are owned. Old markers are stripped first, so it's idempotent.
- **Names from other tools** (issue #372): another editor might write `Ind/1/B Colossus`. `resolveAgainstCatalogue` finds the real item name the foreign name ends with (on a word boundary, longest first), and `repairForeignOwnedNames` fixes up an owned set that contains such names, reporting what was renamed or dropped as a duplicate.

Values use the literal `\n` (backslash, n) that the game uses for line breaks.

## `BlueprintMeta.h` / `BlueprintMeta.cpp`

Metadata for the tracker's filters (issue #157): for each blueprint, the missions it drops from, and its type, class, size and grade. A port of `blueprint_meta.py`.

- **`buildBlueprintMetadata(entries, ...)`** scans every mission description with a blueprint section, pairs each `..._Desc_NNN` with its `..._Title_NNN` to get the mission's name, and joins each bullet to the item's own `item_Name` entry by normalized name. The result maps name to `BlueprintItem`: name, missions, type, class, size, grade and the item's tagged display name.
- Class, size and grade come from the item's tag when present (`parseComponentTag` reads any separator and element order), else from the key (`sizeFromKey`, `componentTypeFromKey`, `blueprintTypeFromKey`). `expandClassFullWord` turns `MIL` or `M` into `Military` for display.
- **`manualBlueprintItems()`**: blueprints announced outside any mission text (issue #267), such as limited-time event rewards, so they can still be tracked.
- **`knownItemNames(entries)`**: every item and vehicle name in the table. This is the catalogue that the foreign-name recovery above anchors on.

## `LogScanner.h` / `LogScanner.cpp`

Finds blueprints the player has received by reading Star Citizen's logs (issue #222). A port of `blueprint_log_scanner.py`. The game writes each received blueprint as a notification line in the channel's `Game.log`, with older logs rotated into `<channel>\logbackups`:

```
<2026-03-26T17:15:41.684Z> [Notice] <SHUDEvent_OnNotification> Added notification "Received Blueprint: Defiance Helmet Tactical: " ...
```

- Only the `SHUDEvent_OnNotification` line counts; other lines quoting the same text are UI echoes.
- Blueprints didn't exist before March 2026 (`blueprintEpoch()`), so older events and older files are ignored outright.
- **Incremental.** `findLogFiles(channelDir, since)` lists the rotated logs plus the live `Game.log`, oldest first, skipping files last written before `since`. `scanFiles` and `scanChannel` return the names received strictly after `since`, plus the newest timestamp seen. The app stores that timestamp per channel as a "watermark" in the settings, so each scan only reads what's new. An unreadable file is skipped, not fatal.
- **`channelsToScan(active, includeLinked, installed)`**: LIVE and HOTFIX share one account's progression, so scanning either also scans the other when it's installed. The active channel always comes first.

Names come back raw; `normalizeItemName` folds them before they're matched.

## `BlueprintExport.h` / `BlueprintExport.cpp`

Exporting and importing the owned list. A port of `blueprint_export.py`.

- **Export** as JSON (`exportOwnedBlueprintsJson`) in the shape of scmdb.net's export (`version`, `exportedAt`, `missions`, `blueprints[]`), so it can be used there, or as CSV with a `name` column. Items are sorted case-insensitively and written under their tagged display names. The JSON is written as Python's `json.dumps(indent=2)` did.
- **Import** (`parseImportNames`) reads this app's JSON, scmdb.net's JSON, or any UTF-8 CSV with a `name` column, and returns normalized names, or an error message for anything else.
- **`matchImportNames(imported, known, catalogue)`** splits the imported names into those matching a tracker item (in the tracker's own spelling, ready to add to the owned set) and those that don't, recovering foreign-editor names first.
