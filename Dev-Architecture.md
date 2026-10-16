# Architecture

## Three layers

```mermaid
flowchart TB
    qml["QML pages<br/>src/app/qml"]
    app["app: controllers and models<br/>src/app (QObject view-models)"]
    core["core: application logic<br/>src/core (Qt Core, no widgets)"]
    engine["engine: game file formats<br/>src/engine (no Qt)"]
    libs["zstd · zlib · pugixml"]
    qml --> app --> core --> engine --> libs
```

Each layer is its own CMake target and only depends downward.

| Layer | Target | What it is | May use |
|---|---|---|---|
| `src/engine` | `scengine` (static library) | Reading P4K archives, decrypting and decompressing entries, CryXML, DataForge (`.dcb`) to XML, `game_data.json`, ZIP writing | The standard library, zstd, zlib, pugixml. **No Qt.** |
| `src/core` | `sccore` (static library) | Settings and paths, the INI merge, the enhancements generator, blueprints, missions and loadout catalogs, applying to the game, backups, i18n, logging | Qt Core and Network, `scengine` |
| `src/app` | `scapp` (the `SCXtool` executable) | The controllers QML binds to, and the QML UI itself | Qt Quick, `sccore` |

The engine reports failures as `engine::Result<T>` (a `std::expected`) rather than throwing; `engine/Try.h` has a macro that propagates the error. `core/EnginePaths.h` converts between `QString` and `std::filesystem::path` at the boundary.

## From `Data.p4k` to the game

The app's main job is a four-step pipeline. In Simple mode one button runs all of it; in Advanced mode each step has its own control.

```mermaid
flowchart LR
    p4k[("Data.p4k")]
    base["base.ini<br/>stock English strings"]
    forge["DataForge XML cache"]
    enh["*_enhancements.ini<br/>(nine files)"]
    user["user.ini<br/>your edits"]
    lang["community translation<br/>(non-English)"]
    merged["merged strings"]
    game[("global.ini<br/>in the game folder")]

    p4k -- "1 Extract" --> base
    p4k -- "1 Extract" --> forge
    forge -- "patches" --> forge
    forge -- "2 Generate" --> enh
    base --> merged
    lang --> merged
    enh --> merged
    user --> merged
    merged -- "3 Merge, 4 Apply" --> game
```

1. **Extract** (`core/pipeline`). Opens `Data.p4k` with `engine/p4k`, writes the stock `global.ini` as `base.ini`, and converts the DataForge database to an XML tree, keeping only the record subtrees the app reads (`dataForgeKeepSubpaths()` in `Extraction.h`). Declarative fixes for known CIG data bugs (`resources/patches/**/*.patch.json`) are then applied to the cache by `Patcher`. A freshness check skips extraction when `Data.p4k` hasn't changed.
2. **Generate** (`core/enhancements`). `Generator` reads the XML cache and writes nine `*_enhancements.ini` files beside `base.ini`: name tags, stat blocks, mission details and rewards, hauling routes, crafting and mining data. Lookups run in parallel first, then the category passes. The output matches the original Python generator byte for byte.
3. **Merge** (`core/merge`). Sources are layered in order, later winning: `global` (base.ini, plus a community translation for non-English languages), `enhancements`, then `user` (the channel's `user.ini`). `syncKeyVariants` then makes the different spellings of one item's key agree.
4. **Apply** (`core/apply`). `ApplyService` takes a backup of the game's `global.ini`, writes the merged strings in `base.ini`'s line order (UTF-8 with a BOM, CRLF, as the game's loader needs), checks the written file and restores the backup if the check fails. It also stamps the main-menu version line and edited Journal entries, and sets `g_language` in `user.cfg`.

The same XML cache feeds the in-app databases: `core/missions` (the Missions tab), `core/loadout` (the Loadout tab) and `core/blueprints` (the Blueprint Tracker). Each reads its text from `base.ini` in the selected language.

## How QML reaches C++

- `AppController` is the `App` singleton. It owns the app's state (channel, language, theme, mode, paths) and every top-level action: loading the string table, extracting, generating, applying, backups. It also owns the shared services below.
- **Page controllers** (`MissionsController`, `LoadoutController`, `BlueprintController`, `ExplorerController`, `EnhancementsController`, `ConfigController`, `DocsController`, `TutorialController`) are `QML_ELEMENT` types that a page creates for itself, for example `MissionsController { active: page.active }`. Pages that load a lot only do so once they become `active`.
- **Shared services** owned by `App` and marked uncreatable in QML: `TaskRunner` (`App.tasks`), `PromptService` (`App.prompts`), `UpdateController` (`App.updates`), `WindowLayout` (`App.windowLayout`), and the String Editor's `StringTableModel` (`App.strings`).

Controllers expose `Q_PROPERTY`s and `Q_INVOKABLE` methods. QML binds to the properties and calls the methods; it never reads or writes a file itself.

## Threading

Long work (extraction, generation, loading the table, applying, catalog builds) runs through `TaskRunner`:

```cpp
app().tasks()->run<Result>(
    title, /*cancellable*/ true,
    [](TaskRunner::Job &job) -> Result {
        job.report("Reading records", done, total);  // drives the progress overlay
        if (job.cancelled()) return {};
        return doTheWork();                           // runs on the thread pool
    },
    [this](Result r) { useTheResult(r); });           // back on the GUI thread
```

Jobs run one at a time, in the order they were submitted, off the GUI thread. The QML `ProgressOverlay` shows the current job's title, message and progress, and its Cancel button sets the flag `job.cancelled()` reads. Work that fans out across cores inside a job reports through `core/util/Progress.h` and splits its work with `engine/Parallel.h`.

Asking the user something from C++ goes through `PromptService::ask()` with a callback; prompts queue, so two flows never stack dialogs.

## Where files live

`core/Paths` works out every location. The defaults, all overridable on the Config page:

| What | Installed build | Portable build |
|---|---|---|
| Settings | `%APPDATA%\SCXtool\settings.ini`; on Linux `~/.config/SCXtool/SCXtool/settings.ini` | `<exe>\data\settings.ini` |
| User data: per-channel `user.ini`, backups, `base.ini`, generated INIs; `logs\` | `Documents\SCXtool\` | `<exe>\data\` |
| DataForge cache | `%LOCALAPPDATA%\SCXtool\<channel>\cache\dataforge\`; on Linux `~/.local/share/SCXtool/...` | `<exe>\data\cache\` |
| The game's files | `<install root>\<channel>\Data.p4k`, `user.cfg`, `data\Localization\<language>\global.ini` | same |
| The game's options and keybinds | `<install root>\<channel>\user\client\0\Profiles\default\attributes.xml`, `actionmaps.xml` (folder names in any case) | same |
| Game settings definitions | `<DataForge cache>\config\` | same |

`SCX_SETTINGS_FILE` replaces the settings file location, for development and screenshots. On first launch, `core/LegacyData` moves folders left under the app's former name (SCXtool) to the current one.

## Translations

UI text lives in `resources/languages/<language>/ui.json`: a tree of sections whose leaves are `{"ht": "human translation", "at": "machine translation"}`. A leaf shows `ht`, else `at`, else the English text. QML asks for text with `qsTr("section.key")`; C++ with `text("section.key")` or `i18n::tr(...)`. The help, FAQ, about and legal pages are Markdown under `resources/docs` and `resources/languages/<language>/`, shown by `DocsController`.

Everything under `resources/languages`, `resources/patches`, `resources/docs` and `resources/tutorial.json` is compiled into the executable as Qt resources.
