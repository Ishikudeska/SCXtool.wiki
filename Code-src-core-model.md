# `src/core/model`

The data model behind the String Editor: what one row is, how rows are categorized, filtered, sorted and previewed, and which generated files exist. It has no widgets or QML. `app/StringTableModel` wraps it for the UI, which keeps the logic unit-testable.

Source: [`src/core/model`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/model)

Notes: [the comments that used to be in these files](Notes-src-core-model), each linked to the line it described.

## `StringEntry.h` / `StringEntry.cpp`

**`StringEntry`** is one localization string, one row of the table:

| Field | Meaning |
|---|---|
| `key` | The loc key, e.g. `item_NameQDRV_RSI_S02_Hemera` |
| `sourceFile` | Which source supplied the baseline: `global`, `enhancements` or `user` |
| `category` | The table category (below) |
| `originalValue` | The merged baseline from the sources, before the user's edit |
| `customValue` | The user's edit, or empty |
| `status` | `Unmodified` (stock text), `Modified` (user edit), `Enhanced` (from the generator), `New` (not in the stock `base.ini`) |

`isModified()` is true when there's a custom value that differs from the original.

**Categories.** `extractCategory(key)` ports Smart Citizen's rule for which category a key belongs to, based on its prefix and shape: Ships, Ship Items, Gear, Missions, Commodities, Journal, Medical Consumables or Other. It's memoized and thread-safe because it runs over hundreds of thousands of keys. Keys from enhancement files take their category from the file instead (see `Enhancements.h`).

The names in `category::` are what the table shows. `kMissions` is also used internally: the blueprint scan only reads entries with exactly that category, so it's never translated.

Helper tests shared with the blueprint classifier: `hasFpsWeaponWord`, `hasArmorGearWord`, `hasShipWeaponSize`, and `isShipNameKey` (a ship's **name** key, as opposed to its description; only names take the favourite prefix and sort order, issue #329).

## `StringTable.h` / `StringTable.cpp`

The table's behaviour, in namespace `core::table`. A port of `string_table_model.py`, `ship_sort_prefix.py`, `entry_filter.py` and the preview code of Smart Citizen's main window.

**Favourites and ASOP sort order.** In the game's ship terminal (ASOP), ships list alphabetically, so the app can prefix names to reorder them:

- A **favourite prefix** (default `*`) sorts starred ships to the top: `*Avenger`.
- A **sort order** `NN-` after it orders ships explicitly: `*05-Avenger`. The `-` is required, so names starting with digits (`300i`) are never read as an order.
- `sortOrder`, `withSortOrder`, `isFavorite` and `toggleFavorite` read and write these, keeping the favourite prefix first. A value that ends up identical to the original name collapses to no edit.

**Filtering.** `FilterCriteria` holds everything the filter row offers: per-column text, a search box (key or any value), category, status, "hide unmodified", "favourites only", "ship names only", and blueprint title and description filters. `filterEntryIndices(entries, defaults, criteria)` returns the matching row indices in order.

**Sorting.**

- `sortIndices` sorts by any column, stably, like Python's `sorted(key=...)`.
- **Group sort** (on the key column) uses `groupSortKey(key)` to keep an item's name next to its description and a mission's title next to its description, instead of scattering them alphabetically.
- The Owned column sorts on whether a blueprint is owned (`isOwned`, `isBlueprintItem`, using `OwnedState`).

**Preview.** `previewHtml(key, raw, stamp)` renders a value the way the game would show it: the literal `\n` becomes a line break, `<EM3>` text is underlined, `<EM4>` highlighted, and `~mission(...)` placeholders appear as `[Token]`. `journalStampFor` adds the "Edited with SCXtool" line that applying will append to edited Journal entries, so the preview matches the game.

**Other helpers.** `filterCategories` (the category dropdown), `filteredAsTsv` ("Copy Filtered"), and `pendingEdits` / `restorePendingEdits`, which carry in-memory edits across a reload of the table.

## `Enhancements.h` / `Enhancements.cpp`

The list of generated files and the toggles that control them.

**`files()`**: the nine `*_enhancements.ini` files, **in the order they're read**. When the same key appears in two files, the later file's value and category win. In order: `ships_desc`, `components_desc`, `ship_weapons_desc`, `fps_weapons_desc`, `mission_rewards`, `commodity_crafting`, `journal`, `missile` and `medical_consumables`.

**`categories()`**: the on/off toggles on the Enhancements page and which files each controls (Ship Items covers components, ship weapons and missiles; the others are one file each).

`categoryLabelForFile` gives the table category a file's keys show under; `fileNameFor` maps a file id to its name. The merge (`merge/SourceLoader`), the generator and the Enhancements page all read these lists.
