# `src/app`

The executable, `SCXtool`: the C++ objects the QML interface binds to, and `main.cpp`. This layer turns `core`'s functions into properties and actions for the UI. It decides **when** things happen (prompts, background jobs, chaining one step into the next), while `core` decides **how**. Nothing in QML touches a file; it calls in here.

The QML itself is under [`qml`](Code-src-app-qml), [`qml/pages`](Code-src-app-qml-pages) and [`qml/components`](Code-src-app-qml-components). How the two sides connect is in [Architecture](Dev-Architecture#how-qml-reaches-c).

Source: [`src/app`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/app)

Notes: [the comments that used to be in these files](Notes-src-app), each linked to the line it described.

## `main.cpp`

Startup, in order:

1. Create the `QGuiApplication`, apply the app identity, and set the desktop file name (so Wayland pairs the window with its menu entry and icon).
2. Move data left under the former name (`core/LegacyData`), except under `--smoke-test` or with `SCX_SETTINGS_FILE` set.
3. Create the one `AppController`, install logging into the data folder's `logs` and the crash handler, and log what the migration moved.
4. Load `Main.qml` from the `ScApp` QML module, passing initial properties from the command line.
5. Handle the developer flags: `--smoke-test` (quit after half a second), `--screenshot <file> [page]` with `--size`, `--load`, `--explorer <path>`, `--tour [n]`. See [Building and running](Dev-Building#running-the-app).

## `AppController.h` / `AppController.cpp`

The `App` singleton: the app's state and every top-level action. A port of the orchestration in Smart Citizen's `main_window.py`.

**State, as properties:** channel and installed channels, install root, language and available languages, theme, Simple or Advanced mode, favourite prefix, status-bar text, `busy`, `loaded`, `applyDirty` (edits not yet applied), and the paths and freshness status of `base.ini`, `Data.p4k` and the DataForge cache. Changing channel or language reloads what depends on it.

**Owned services:** the String Editor's table (`strings`), `TaskRunner` (`tasks`), `PromptService` (`prompts`), `UpdateController` (`updates`), `WindowLayout` (`windowLayout`).

**Startup** (`startup()`, called once the window is up): start the update check; warn if the data folder is inside OneDrive; find the Star Citizen install if none is set; then check whether `base.ini` and the DataForge cache are current for the installed `Data.p4k`, offering to extract if not; then load the string table; then check whether the enhancements are stale (the game data or the Tag Builder settings changed since they were generated) and offer to regenerate.

**Actions** (`Q_INVOKABLE`), each run as a background job where it's slow:

- `reload()` / `loadEntries`: read the sources and rebuild the table (`core/merge`), keeping unsaved edits.
- `extractFromP4k(thenGenerate)`, `extractDataForge(thenGenerate)`, `generateEnhancements()`: the pipeline steps. Each can chain into the next, so one click does the whole job.
- `applyToGame()`: save `user.ini` first, then `core/apply::applyToGame`, weaving `[Owned]` tags in on the way; report the outcome, including a rollback.
- `simpleApply()`: Simple mode's one button: extract if needed, generate, reload, apply. It sends the user to Advanced mode if the game folder isn't set, since Config is hidden in Simple mode.
- `backups()`, `restoreBackup`, `clearLocalization` (delete the custom `global.ini`, back to stock), `clearCache`, `exportLocPack`.
- Small helpers QML needs: `copyText`, `copyFilteredRows`, `openFolder`, `urlToPath` / `pathToUrl`, `tr(key, args)`, `fmt`.

**Closing.** `requestClose()` is how the window asks to close. Quitting mid-job would hide the window but leave the process running until the job ended, because Qt waits for its thread pool. So a running job is cancelled first and the app closes once idle; an apply, which can't be cancelled, finishes its writes first. Edits are saved on close, guarded by `UserIni::shouldAutosave`.

`text(key, args)` is the C++ side's translation helper; it goes through `core/i18n`.

## `StringTableModel.h` / `StringTableModel.cpp`

The String Editor's table, a `QAbstractTableModel` owned by `App`. It **owns the entries**; `App` reads them back to save and apply.

- Columns, filtering, sorting and preview come from `core/model/StringTable`; this class adapts them to Qt's model API and adds roles QML needs (`KindRole` tells the cell delegate whether a cell is a star, a sort order, an owned marker, a status or plain text).
- Filters are properties the QML filter row binds to (category, status, search, the toggles, and per-column text through `setColumnFilter`). Any change re-filters, and keeps the selected row selected by key if it's still visible.
- `sortBy(column)` toggles direction on repeated header clicks; `sortGrouped()` keeps names next to descriptions.
- Edits: `setCustom(row, text)`, `toggleFavorite(row)`, and `effectiveValue` / `customValue` / `previewHtml` for the editor and preview pane.
- Counts (`totalCount`, `visibleCount`, `modifiedCount`, `enhancedCount`) feed the status footer.

## Page controllers

Each is a `QML_ELEMENT` the page creates for itself. They reach app state through `AppController::instance()`.

| Controller | Page | What it does |
|---|---|---|
| `ConfigController` | Config | Install, data and cache folders (moving data when the data folder changes, warning about OneDrive), the `user.ini` tools (reset, restore a snapshot, preview the apply), **Import INI** with per-key conflict resolution (keep, use, append, prepend, or custom text) through a dialog, settings backup export and import, per-language download URLs, and preferences. A port of `config_tab.py`. |
| `EnhancementsController` | Enhancements | Category toggles and generator options, and the whole Tag Builder: elements, styles, order, separators and flags per category, with a live preview. Toggles and Tag Builder edits are **staged** and only saved by "Apply" / "Save Tag Changes", as on Smart Citizen's page. Changing an option marks the enhancements as needing regeneration (`generateDirty`). |
| `BlueprintController` | Blueprint Tracker | The available and owned lists with search and facet filters (mission, type, class, size, grade), owning and un-owning, scanning the game logs (`scanLogs`, using the per-channel watermark, optionally both LIVE and HOTFIX, or a forced full rescan), import and export, and re-applying `[Owned]` tags. A port of `blueprint_tracker_tab.py`. |
| `MissionsController` | Missions | Builds the mission catalog in the background the first time the page is shown, and rebuilds it when the game data or language changes. Exposes rows, filters and one mission's details for the side panel. Offers to re-extract a cache that predates the catalog. |
| `LoadoutController` | Loadout | Builds the loadout catalog in the background on first show. Ship selection, the slot tree as cards, compatible items for a slot, swapping, the power screen (pips per consumer, NAV mode), totals formatted for display, quantum travel time, and named saved loadouts per ship. |
| `ExplorerController` | P4K Explorer | Opens any channel's `Data.p4k` (or another archive), optionally loads its DataForge database as a browsable folder of records, searches, previews entries (CryXML as XML, text, or hex; records as XML with adjustable pointer and reference depth), extracts a selection, and exports `game_data.json`. |
| `DocsController` | About, FAQ, Help, Legal | Returns the bundled Markdown for a page in the selected language, falling back to English. |
| `TutorialController` | The guided tour | Steps come from `resources/tutorial.json` (page, spotlight target, side, text), with translations overriding the text. QML draws the coach marks; this only sequences them. Runs on a version's first launch unless disabled or in Simple mode. |
| `LogModel` | Log | The session's log lines at or above a chosen level (the last 2,000), live as they're logged; export to a file. A port of `log_tab.py`. |

## `P4kTreeModel.h` / `P4kTreeModel.cpp`

The P4K Explorer's tree, a `QAbstractItemModel` for QML's `TreeView`, over an `engine/p4k/TreeIndex`. Items are the archive's entries, plus, when the DataForge database is loaded, its records listed as a virtual folder `<dcb> (records)/libs/foundry/records/...` beside the `.dcb`. Columns show the name, size, compressed size, and compression method and encryption. The underlying data is immutable once built, so worker threads (search, extract) can share it. `nodeAt` and `indexOfNode` convert between QML's model indexes and tree node ids.

## Shared services

**`TaskRunner`** runs long jobs on the thread pool, **one at a time, in submission order**, and publishes the current job's title, message, progress and cancellability for the single progress overlay. It replaced the Python app's eight separate worker threads: a job is a plain function, cancellation is a flag it polls, and its result comes back on the GUI thread. `cancel()` stops the current job; `cancelAll()` also drops the queue. If a job throws, its `done` still runs with a default result, so the UI never hangs waiting. See [Architecture: threading](Dev-Architecture#threading).

**`PromptService`** shows message boxes for C++ flows. A flow calls `ask()` (or `info`, `confirm`) with a callback and continues there; QML's `PromptHost` shows the current prompt and calls `answer()`. Prompts queue, so two flows never stack dialogs. A prompt can have custom buttons, a monospace detail block, a "don't ask again" checkbox, or a list to choose from.

**`UpdateController`** (`App.updates`) runs the update check (`core/net/AppUpdater`). `check(interactive)`: the startup check only speaks up when a newer release exists, while a manual check also reports "up to date" and errors. On Windows it can download the installer, verify it, run it silently, and quit; the installer relaunches the app.

**`WindowLayout`** (`App.windowLayout`) remembers machine-local sizes: the window's geometry and the String Editor's column widths. `resetWindowProportions()` forgets both after asking.
