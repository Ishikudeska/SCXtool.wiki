# `src/core`

The application logic: everything the app does that isn't drawing the UI. It uses Qt Core and Network but no widgets or Qt Quick, so every piece can be unit-tested without a window. It builds as the `sccore` static library on top of the engine.

The files directly in `src/core` hold the app's settings, the paths built from them, the Star Citizen install, and the app's identity. The subfolders hold the features:

| Folder | Feature |
|---|---|
| [`pipeline`](Code-src-core-pipeline) | Extracting `base.ini` and the DataForge cache, and patching the cache |
| [`enhancements`](Code-src-core-enhancements) | The enhancements generator |
| [`tags`](Code-src-core-tags) | Name tags and mission-title routes |
| [`merge`](Code-src-core-merge) | Layering base, enhancements and user edits |
| [`apply`](Code-src-core-apply) | Writing the game's `global.ini`, backups, stamps |
| [`model`](Code-src-core-model) | The String Editor's rows, filters and preview |
| [`user`](Code-src-core-user) | `user.ini`, the user's edits |
| [`blueprints`](Code-src-core-blueprints) | The Blueprint Tracker |
| [`missions`](Code-src-core-missions) | The mission catalog |
| [`loadout`](Code-src-core-loadout) | The ship loadout catalog |
| [`gamesettings`](Code-src-core-gamesettings) | The game's own options and keybinds (`attributes.xml`, `actionmaps.xml`) |
| [`text`](Code-src-core-text) | INI parsing and Python-compatible string, number and JSON helpers |
| [`i18n`](Code-src-core-i18n) | UI translations |
| [`net`](Code-src-core-net) | Downloads and the update check |
| [`profile`](Code-src-core-profile) | Settings backups |
| [`log`](Code-src-core-log) | Logging and crash reports |
| [`util`](Code-src-core-util) | Progress reporting, OneDrive detection |

Source: [`src/core`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core)

Notes: [the comments that used to be in these files](Notes-src-core), each linked to the line it described.

## `Settings.h` / `Settings.cpp`

Typed access to the app's settings file, an INI file read and written through `QSettings`. Everything the user chooses that should survive a restart lives here.

- **Where the file is.** `defaultFilePath()`: `SCX_SETTINGS_FILE` if set; `data/settings.ini` beside the executable in portable builds; `%APPDATA%\SCXtool\settings.ini` on Windows; Qt's app config folder elsewhere (`~/.config/SCXtool/SCXtool/settings.ini` on Linux). `Settings(path)` opens any other file, for tests and tools.
- **Keys** keep Smart Citizen's names where the setting means the same thing, so settings carry over from the original app. Keys used in several places are in the `key` namespace at the top of the `.cpp`.
- **What it covers**, grouped as in the header:
  - The install and channel: install root, active channel (falls back to LIVE for unknown values), language, per-language download overrides.
  - Folder overrides for user data and the cache; empty means the default.
  - The strings table: favourites and their sort prefix.
  - Enhancements: one on/off toggle per category; Tag Builder configs (a JSON blob per category, upgraded from older versions on load); mission section headers, detail lines and title tags; stats placement; ship-name and ore-name options.
  - Appearance and mode: theme, Simple or Advanced, whether "New" lines are applied.
  - The Blueprint Tracker: the owned set (a JSON list, as Smart Citizen stored it), display options, and per-channel "watermarks" recording how far the log scan has read.
- **Shared constants:** `channels()` (LIVE, PTU, EPTU, HOTFIX, TECH-PREVIEW, in display order), `kDefaultChannel`, `kDefaultLanguage`, `kMissionFieldKeys`, `kMissionTitleTagKeys`.
- `scLanguageId(language)` maps the app's language folder names to the ids Star Citizen uses for its Localization folder and `g_language` (`portuguese_br` becomes `portuguese_(brazil)`).
- `languageBaseUrl(...)` decides where a language's community translation downloads from: the user's override, else `resources/languages/sources.json`. Empty for English, which comes from the local `Data.p4k`.
- `migrateTitleTagSettings()` is a one-time upgrade of settings from before version 2.2 of the original app.

`QSettings` is thread-safe, and a `Settings` per thread is fine; background jobs construct their own.

## `Paths.h` / `Paths.cpp`

Works out where every file lives for the active channel and language, from the settings and a set of `PathRoots`.

```
user data      Documents\SCXtool\              (or the override, or <exe>\data\ when portable)
  <channel>\user.ini, backups\, cache\base.ini, cache\*_enhancements.ini
  <channel>\cache\lang\<language>\base.ini     non-English languages
  logs\                                        shared by all channels
DataForge      %LOCALAPPDATA%\SCXtool\<channel>\cache\dataforge\   (or the override)
game           <install root>\<channel>\Data.p4k, user.cfg,
               data\Localization\<SC language id>\global.ini
```

- `PathRoots` holds the machine locations everything is built from: the Documents folder (which follows OneDrive redirection), `%LOCALAPPDATA%`, the portable root. `PathRoots::defaults()` reads them from the system; tests pass temporary folders instead.
- Overrides may contain `%VAR%` references, which are expanded as Python's `os.path.expandvars` did on Windows.
- Getters only compute paths. Whoever writes a file creates its folder.
- Game paths are empty when no install root is configured.

## `ScInstall.h` / `ScInstall.cpp`

Finding the Star Citizen install.

- An install root is a folder with at least one channel folder in it (`isScInstallRoot`). `normalizeInstallRoot` accepts either the root or a channel folder (`...\LIVE`) and returns the root.
- `installedChannels(root)`: the channels that actually have a `Data.p4k`.
- `scanCommonInstallLocations()` checks the usual RSI Launcher folders (`Program Files\Roberts Space Industries\StarCitizen` and three variants) on every drive.
- `pickLiveInstall(candidates)` chooses among several finds: the one whose newest `Data.p4k` is most recent. An abandoned old install keeps an outdated archive, and reading it made every later step fail (issue #370).
- `locateScInstall()` combines the two; the app calls it on first run.

## `AppInfo.h` / `AppInfo.cpp`

- `applyIdentity()` sets Qt's application name, organization and version from `AppIdentity.h`. Call it right after constructing the application object; `QSettings` and `QStandardPaths` derive folder names from it.
- `buildDescription()` gives the one-line build description shown on the About page and at the top of the log, for example `SCXtool 0.1.0 (Qt 6.12.0, zstd 1.5.7, zlib 1.3.1, pugixml 1.15)`, with "portable" for portable builds.

## `AppIdentity.h.in`

The template CMake fills from `cmake/AppIdentity.cmake` into the generated `core/AppIdentity.h`: `kAppName`, `kLegacyAppName`, `kOrgName`, `kVersion`, `kUserModelId`, `kPortable`, `kExeName`, `kUpdateRepo`. Code reads the identity from here and never hard-codes the name. See [Packaging and releases](Dev-Packaging#app-identity).

## `LegacyData.h` / `LegacyData.cpp`

Moves user data left under the app's former name (Smart Citizen++) to the current name. `main.cpp` calls it once at startup, before anything reads settings.

- `legacyDataLocations()` works out the old and new settings folders for this platform, plus the data and cache roots.
- `migrateLegacyData(where)` moves the old settings folder, `Documents\<old>` and `%LOCALAPPDATA%\<old>`, and updates the data and cache folder settings when they point at a folder named after the old name.
- When the new folder already exists, the two are **merged**: whatever the new one lacks moves over, matching subfolders are merged, and nothing already there is overwritten. A clash leaves the old copy behind, and the log says how many.
- It skips portable builds. `main.cpp` also skips it under `--smoke-test` and when `SCX_SETTINGS_FILE` is set.
- It returns one log line per folder moved.

## `EnginePaths.h`

The glue at the core/engine boundary: `fsPath(QString)` converts to a `std::filesystem::path` through UTF-16, so non-ASCII Windows paths survive. `errorText(engine::Error)` turns an engine error into a `QString` message.
