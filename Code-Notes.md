# Code reference

What every source file in SCXtool does, one page per folder. Each page explains the folder's role, then each file: its purpose, its main types and functions, who uses it, and the details worth knowing before changing it.

For the big picture, start with [Architecture](Dev-Architecture). For where to find things at a glance, see the [Source map](Dev-Source-Map). The code has no comments; the notes that used to be in it are in [Source notes](Notes), one page per folder, and each page below links its folder's notes.

Source links point at commit [`723dc50`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19).

## Engine: game file formats, no Qt

| Folder | What's in it |
|---|---|
| [`src/engine`](Code-src-engine) | Error handling (`Result`, `SC_TRY`), the parallel loop, library versions |
| [`src/engine/p4k`](Code-src-engine-p4k) | Reading `Data.p4k`, extracting, the browsable tree |
| [`src/engine/forge`](Code-src-engine-forge) | The DataForge database and converting records to XML |
| [`src/engine/cryxml`](Code-src-engine-cryxml) | Binary CryXML to text XML |
| [`src/engine/gamedata`](Code-src-engine-gamedata) | `game_data.json` export |
| [`src/engine/xml`](Code-src-engine-xml) | A .NET-compatible XML DOM and writer |
| [`src/engine/crypto`](Code-src-engine-crypto) | AES-128 and SHA-256 |
| [`src/engine/io`](Code-src-engine-io) | Long-path-safe files and atomic writes |
| [`src/engine/zip`](Code-src-engine-zip) | Writing ZIP files |

## Core: application logic

| Folder | What's in it |
|---|---|
| [`src/core`](Code-src-core) | Settings, paths, finding the install, identity, the rename migration |
| [`src/core/pipeline`](Code-src-core-pipeline) | Extracting `base.ini` and the DataForge cache; data patches |
| [`src/core/enhancements`](Code-src-core-enhancements) | The enhancements generator |
| [`src/core/tags`](Code-src-core-tags) | The Tag Builder |
| [`src/core/merge`](Code-src-core-merge) | Loading and layering the string sources |
| [`src/core/apply`](Code-src-core-apply) | Writing to the game: backups, validation, stamps, `user.cfg` |
| [`src/core/model`](Code-src-core-model) | The String Editor's rows, filters, sorting and preview |
| [`src/core/user`](Code-src-core-user) | `user.ini` and its snapshots |
| [`src/core/blueprints`](Code-src-core-blueprints) | The Blueprint Tracker's logic |
| [`src/core/missions`](Code-src-core-missions) | The mission catalog and place resolution |
| [`src/core/loadout`](Code-src-core-loadout) | The loadout catalog, loadouts and performance |
| [`src/core/gamesettings`](Code-src-core-gamesettings) | Game options and keybinds: reading, describing and writing the game's profile files |
| [`src/core/text`](Code-src-core-text) | INI files and Python-compatible text helpers |
| [`src/core/i18n`](Code-src-core-i18n) | UI translations |
| [`src/core/net`](Code-src-core-net) | Downloads and the update check |
| [`src/core/profile`](Code-src-core-profile) | Settings backups |
| [`src/core/log`](Code-src-core-log) | Logging and crash reports |
| [`src/core/util`](Code-src-core-util) | Progress reporting and OneDrive detection |

## App: the executable and its UI

| Folder | What's in it |
|---|---|
| [`src/app`](Code-src-app) | `main.cpp`, the `App` controller, page controllers, shared services |
| [`src/app/qml`](Code-src-app-qml) | The window and the theme |
| [`src/app/qml/pages`](Code-src-app-qml-pages) | One file per page |
| [`src/app/qml/components`](Code-src-app-qml-components) | Shared controls and overlays |

## Tests

| Folder | What's in it |
|---|---|
| [`tests`](Code-tests) | The test helper, shared precompiled headers, fixtures |
| [`tests/engine`](Code-tests-engine) | Engine unit tests and the archive and database builders |
| [`tests/core`](Code-tests-core) | Core unit tests |
| [`tests/app`](Code-tests-app) | The smoke test and app unit tests |
| [`tests/parity`](Code-tests-parity) | Byte-for-byte comparisons with the original tools |

## Tools and build

| Folder | What's in it |
|---|---|
| [`tools/scxtool`](Code-tools-scxtool) | The engine on the command line |
| [`tools/scxgen`](Code-tools-scxgen) | The generator on the command line |
| [`tools/scxmissions`](Code-tools-scxmissions) | The mission catalog on the command line |
| [`tools/scxloadout`](Code-tools-scxloadout) | The loadout catalog on the command line |
| [`cmake`](Code-cmake) | Identity, dependencies, warnings, build speed |
| [Repository root](Code-root) | The top-level build, presets, formatting and git settings |

The Python scripts under `tools/` are described in [Developer tools](Dev-Tools#python-scripts), and `packaging/` in [Packaging and releases](Dev-Packaging).
