# Source map

What lives where. Each module's header describes it in more detail; "ports X" means its output is checked against the original Python or .NET code X.

## Top level

| Path | What it is |
|---|---|
| `CMakeLists.txt`, `CMakePresets.json` | The build and its presets. See [Building and running](Dev-Building). |
| `cmake/` | `AppIdentity.cmake` (app name, version, executable name, update repo), `Dependencies.cmake` (zstd, zlib, pugixml), `Warnings.cmake`, `BuildSpeed.cmake` (precompiled headers, lld) |
| `src/engine/` | Game file formats, no Qt |
| `src/core/` | Application logic |
| `src/app/` | The executable: controllers and the QML UI |
| `resources/` | Translations, docs, data patches, the guided tour, the icon |
| `tests/` | Unit, smoke and parity tests, and their fixtures |
| `tools/` | Command-line developer tools and Python helper scripts |
| `packaging/` | Windows installer and packaging script, the Arch package, the Linux desktop entry |
| `.github/workflows/` | CI (`ci.yml`) and releases (`release.yml`) |

## `src/engine`: game file formats

| Folder | Modules |
|---|---|
| `p4k/` | `Archive`: opens a P4K (a ZIP64 variant), lists entries, reads them (stored, deflate or ZSTD, optionally AES-encrypted) and verifies their SHA-256. `Extractor`: unp4k-style bulk extraction with its filter rules. `TreeIndex`: a browsable folder tree over 1.37 million flat entry paths. |
| `forge/` | `DataForge`: the `Game2.dcb` database, held in memory and read in place. `RecordBuilder`: builds one record as XML, reproducing unforge's output including its quirks. `Exporter`: writes records as XML files in parallel. `DotNetFormat`: numbers formatted exactly as .NET does, so the XML matches unforge's byte for byte. |
| `cryxml/` | Converts CryEngine binary XML to text XML. |
| `gamedata/` | `GameData`: builds `game_data.json` (weapons, ship armor, vehicles, missile racks); ports `sc.gamedata` from odw-fast-unp4k. `DotNet`, `Json`: the .NET number, sort and JSON behaviours that output depends on. |
| `xml/` | `XmlTree`: a small DOM with .NET `XmlDocument` append semantics. `DotNetXmlWriter`: serializes XML the way .NET's `XmlWriter` does with unforge's settings. |
| `crypto/` | AES-128 (CBC, for encrypted P4K entries) and SHA-256. |
| `io/` | `FileSystem`: long-path-safe paths, atomic file writes, recursive listing. `RandomAccessFile`: positional reads shareable across threads. |
| `zip/` | `ZipWriter`: plain ZIP output, for loc-pack exports and settings backups. |
| (root) | `Error`/`Try` (`Result<T>` and `SC_TRY`), `Parallel` (a work-splitting loop), `Version` (linked library versions) |

## `src/core`: application logic

| Folder | Modules |
|---|---|
| (root) | `Settings` (every persisted setting, in an INI file), `Paths` (where everything lives for the active channel and language), `ScInstall` (finding the Star Citizen install), `AppInfo` (applying the app identity), `LegacyData` (moving folders left under the former name), `EnginePaths` (QString to filesystem path glue) |
| `pipeline/` | `Extraction`: `base.ini` and the DataForge cache from `Data.p4k`, which record subtrees to keep, freshness checks. `Patcher`: applies `resources/patches/**/*.patch.json` to the cache. |
| `enhancements/` | The enhancements generator. `Generator` runs it; `Lookups` builds the cross-reference tables first; `Categories` does the per-category passes; `Stats`, `Tags`, `Missions` and `Crafting` produce the text; `RecordStore` lists the cache in the order the Python generator saw it; `Xml` is lxml's API over pugixml; `Context` and `Common` are shared state and helpers. Ports `generate_enhancements_ini.py`. |
| `tags/` | `TagBuilder`: the configurable `[MIL-S2-A]`-style name tags, mission-title routes and title shortening, shared by the generator and the Enhancements page. |
| `merge/` | `SourceLoader`: reads `base.ini`, the enabled enhancement INIs and `user.ini` as named sources. `Merger`: layers them and syncs item key variants. |
| `apply/` | `ApplyService`: the whole apply (merge, stamp, write, validate, roll back). `GameFile`: builds the game's `global.ini`. `Backups`: rotating copies of `global.ini`. `Stamps`: main-menu and Journal watermarks. `UserCfg`: the `g_language` line. `LocPack`: zipped `global.ini` export. |
| `model/` | `StringEntry` and `StringTable`: the String Editor's rows, filters, sorting and preview HTML, without widgets. `Enhancements`: the generated files and the categories the user can toggle. |
| `user/` | `UserIni`: the channel's `user.ini` (your edits), with a snapshot before every change. |
| `blueprints/` | `OwnedItems` (the `[Owned]` tag in mission texts), `BlueprintMeta` (filters: missions, type, class, size, grade), `LogScanner` (blueprints received, from the game's logs), `BlueprintExport` (JSON and CSV, compatible with scmdb.net). |
| `missions/` | `Catalog`: every mission and contract with its text, contractor, payout and rewards. `Places`: resolves a mission's location tags to named places. |
| `loadout/` | `Catalog`: every player ship's hardpoints and stock loadout, and every ship item's stats. `Loadout`: a ship's fitted items as an editable tree. `Performance`: what a loadout adds up to. |
| `gamesettings/` | `GameProfile` (profile paths, is the game running), `Attributes` (`attributes.xml`), `SettingsCatalog` (describing every option), `Bindings` (actions, option trees, key names, key capture), `ActionMapsFile` (`actionmaps.xml`). |
| `text/` | `IniFile` (ordered key/value map with Python dict semantics), `IniText` (decoding INI bytes), and `PyText`, `PyFormat`, `PyJson`: Python's string, number and JSON behaviour, which ported output depends on. |
| `i18n/` | `Translator`: UI text from `ui.json`. |
| `net/` | `Downloader` (conditional GET for remote INI sources), `AppUpdater` (the GitHub release check and installer download). |
| `profile/` | `SettingsProfile`: settings backup zips, export and import (also reads Smart Citizen's). |
| `log/` | `Log` (message handler, ring buffer, log file), `CrashHandler` (crash reports and, on Windows, minidumps). |
| `util/` | `Progress` (progress and cancellation for parallel work), `OneDrive` (detecting OneDrive-synced folders). |

## `src/app`: controllers and UI

| File | Role |
|---|---|
| `main.cpp` | Startup: identity, legacy-data migration, logging, crash handler, the QML engine, command-line flags |
| `AppController` | The `App` singleton: app state and every top-level action |
| `StringTableModel` | The String Editor's table model (`App.strings`) |
| `ConfigController`, `EnhancementsController`, `BlueprintController`, `MissionsController`, `LoadoutController`, `GameSettingsController`, `ExplorerController` (with `P4kTreeModel`), `DocsController`, `TutorialController`, `LogModel` | One per page |
| `TaskRunner`, `PromptService`, `UpdateController`, `WindowLayout` | Shared services owned by `App` |
| `qml/Main.qml` | The window: navigation, the page stack, Simple mode |
| `qml/Theme.qml` | Colours and sizes (a singleton) |
| `qml/pages/` | One file per page |
| `qml/components/` | Shared controls: `AppButton`, `AppCheckBox`, `Section`, `NavBar`, `StatusFooter`, `ProgressOverlay`, `PromptHost`, `CoachMarkOverlay` |

## `resources`

| Path | What it is |
|---|---|
| `languages/<language>/ui.json` | UI text, by dotted key |
| `languages/<language>/HELP.md`, `FAQ.md` | Translated help pages |
| `languages/<language>/global.ini`, `languages.ini` | Per-language files shipped to the game |
| `languages/sources.json` | Where each language's community translation is downloaded from |
| `docs/english/` | About, FAQ, Help and Legal in English |
| `patches/` | Fixes for CIG data bugs, applied to the DataForge cache |
| `gamesettings/settings.json` | How the Game Settings tab presents each game option: tab, section, label, control, choices |
| `tutorial.json` | The guided tour's steps |
| `icon/` | The app icon: `app.svg` (48 px and up), `app-small.svg` (16 to 32 px), `app.ico` built from them |

## `tests` and `tools`

See [Testing](Dev-Testing) and [Developer tools](Dev-Tools).
