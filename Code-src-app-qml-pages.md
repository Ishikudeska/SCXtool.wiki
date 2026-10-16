# `src/app/qml/pages`

One file per page of the app. Each page binds to its C++ controller (see [`src/app`](Code-src-app)) and is built from the shared [components](Code-src-app-qml-components). Pages are listed and ordered in `Main.qml`; to add one, see [How-to: add a page](Dev-How-To#add-a-page).

Pages that load a lot have an `active` property bound to whether they're showing, and load on their first activation. That keeps startup fast.

Source: [`src/app/qml/pages`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/app/qml/pages)

Notes: [the comments that used to be in these files](Notes-src-app-qml-pages), each linked to the line it described.

## `StringsPage.qml`: String Editor

Every localization string, from `App.strings` (`StringTableModel`).

- Across the top: the search box, category and status filters, and the toggles (hide unmodified, favourites only, ship names only, blueprint titles or descriptions only), plus the actions (apply to the game, export as INI or as a loc-pack, copy the filtered rows).
- The table: a `TableView` with a header that sorts on click (group sort on the key column), a **per-column filter row** under the header, and inline editing of the Custom Value and the ship sort order. Column widths are remembered through `App.windowLayout`.
- A side editor for long text, and a **preview** pane rendering the selected row as the game would show it (`previewHtml`).
- The selected row is tracked by key, so it survives filtering and reloads.

## `ConfigPage.qml`: Config

Built from `Section` cards, through `ConfigController` and `App`:

- **Star Citizen**: the install folder (browse or detect), channel and language.
- **Data.p4k**: the status of `base.ini` and the DataForge cache, and the extract buttons.
- **Data folders**: the data and cache locations, with overrides and resets.
- **user.ini tools**: Import INI, reset, restore a snapshot, preview what applying would write.
- **Settings backups**: export and import.
- **Appearance and preferences**: theme, mode, including "New" lines, the tour.

Import INI opens a **conflict dialog** when the imported file disagrees with existing edits: one row per conflicting key, each resolved as keep, use the imported value, append, prepend, or custom text.

The INI file dialog's filters come from a translation string in the old `"A (*.ini);;B (*)"` form; the page splits it into separate filters, which Linux dialogs need.

## `EnhancementsPage.qml`: Enhancements

Through `EnhancementsController`:

- **Categories**: a toggle per enhancement category, with Apply, and the Generate button.
- **Generator options**: which MISSION DETAILS lines and title tags to show, stats above or below, ship-name standardization, RS values on ore names.
- **Mission labels**: the section headers (MISSION DETAILS, POTENTIAL BLUEPRINTS, ...) and their emphasis style, renamable.
- **Tag Builder**: per category, the elements in order with on/off, style and up/down; the separator, brackets, placement and mission-title options; and a live preview of the resulting tags. Edits are staged until "Save Tag Changes".

## `BlueprintsPage.qml`: Blueprint Tracker

Available and owned blueprints side by side, through `BlueprintController`. Each list supports Ctrl/Shift multi-selection, and double-clicking a row moves it to the other list. Above them: the search box, facet filters (mission, type, class, size, grade), Scan Logs, import, export, and the option to also scan the linked channel.

## `MissionsPage.qml`: Missions

Through `MissionsController`: a searchable, filterable list of every mission and contract (category, system, payout kind, blueprints only, sort), and a details panel for the selected one: description, contractor, payout, reputation, blueprint pools, required rank, and the places it can send you. Shows a prompt to extract game data when the cache is missing or predates the catalog.

## `LoadoutPage.qml`: Loadout

The largest page, through `LoadoutController`:

- Ship picker with search.
- The loadout as **cards**, one per top-level slot, listing what's fitted and what it holds, with each item's key stats. Editable slots open a list of compatible items to swap in.
- The **power** screen: pips per consumer, NAV mode.
- **Totals**: damage by group, defense, power and cooling, flight, quantum.
- Simulations: quantum travel time over a chosen distance, and **versus**, the time to drop another ship's shields and destroy it with this loadout.
- Saved loadouts per ship: save, load, delete, reset to stock.

## `ExplorerPage.qml`: P4K Explorer

Through `ExplorerController`: a `TreeView` over the archive (and the DataForge records once loaded), a search box with results, a preview pane (XML, text or hex, with pointer and reference depth settings for records), extract with optional CryXML conversion, and game-data export. The archive opens on the page's first visit. `--explorer <path>` reveals a path once it's open; a path inside `<dcb> (records)` loads the records first.

## `SimplePage.qml`: Simple mode

One big button that runs the whole pipeline with the saved settings (`App.simpleApply()`), and a way back to Advanced mode.

## `LogPage.qml`: Log

The session log from `LogModel`, filtered by minimum level, with auto-scroll to follow new lines, clear and export.

## `DocsPage.qml`: About, FAQ, Help, Legal

Shows one bundled Markdown document (`document: "ABOUT"`, `"FAQ"`, `"HELP"` or `"LEGAL"`) in the selected language, from `DocsController`. The same file serves all four tabs.
