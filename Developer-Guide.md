# Developer Guide

How SCXtool is built, how the code is organized, and how to change it. Start here if you want to fix a bug, add a feature or cut a release.

SCXtool is a native C++23 and Qt 6 application. It reads Star Citizen's `Data.p4k` directly, turns the game's DataForge records into enhanced localization text and in-app databases (missions, loadouts, blueprints), and writes the result back to the game. It began as a port of the Python app [Smart Citizen](https://github.com/Osiris-DevWorks/smart-citizen), and a large part of the code still reproduces that app's output byte for byte.

## Pages

| Page | What it covers |
|---|---|
| [Building and running](Dev-Building) | Prerequisites on Windows and Linux, the CMake presets, running the app and tests, editor setup |
| [Architecture](Dev-Architecture) | The three layers, how data flows from `Data.p4k` to the game, threading, how QML talks to C++, where files live |
| [Source map](Dev-Source-Map) | Every folder under `src/`, `tests/` and `tools/`, and what each module does |
| [Testing](Dev-Testing) | Unit, smoke and parity tests, test labels, environment variables, adding a test |
| [How-to recipes](Dev-How-To) | Adding a page, a setting, a UI string, a data patch, a DataForge subtree, an enhancement option |
| [Developer tools](Dev-Tools) | `scxtool`, `scxgen`, `scxmissions`, `scxloadout` and the Python scripts under `tools/` |
| [Code style and CI](Dev-Style-and-CI) | clang-format, warnings, qmllint, the i18n key check, what CI runs |
| [Packaging and releases](Dev-Packaging) | App identity, the Windows installer and portable zip, the Linux package, the update check |

The [Code notes](Code-Notes) pages hold the explanations that used to be comments in the source, one page per folder.

## Ground rules

- **The engine stays Qt-free.** `src/engine` uses only the standard library, zstd, zlib and pugixml, so it can be tested and reused without an event loop. Qt starts at `src/core`.
- **QML never touches files.** Pages call C++ controllers; the controllers do the work, on a worker thread when it is slow.
- **Ported code matches its source exactly.** Where a module says it "ports" a Python or .NET function, its output is compared byte for byte with the original by the parity tests. Python and .NET string, number and JSON behaviour is reproduced on purpose (`core/text/Py*`, `engine/gamedata/DotNet*`); don't "fix" it to Qt's behaviour.
- **Every user-visible string goes through the translation catalog** (`resources/languages/english/ui.json`), looked up by a dotted key.
- **Never lose the user's data.** Writes to the game and to `user.ini` take a backup first and are checked afterwards. Keep it that way.
