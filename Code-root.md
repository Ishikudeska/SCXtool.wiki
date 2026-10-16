# Repository root

The files at the top of the repository.

Source: [repository root](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19)

Notes: [the comments that used to be in these files](Notes-root), each linked to the line it described.

## `CMakeLists.txt`

The top of the build:

1. Requires CMake 3.25, includes `cmake/AppIdentity.cmake`, and declares the project (`ScApp`) with the app's version.
2. C++23 without compiler extensions; exports `compile_commands.json` for editors.
3. Options `SC_BUILD_TESTS` and `SC_BUILD_TOOLS` (both on by default).
4. Finds Qt 6.8 or newer: Core, Gui, Network, Concurrent, Qml, Quick, QuickControls2, Test, QuickTest. QML modules are written to the build root, where `qmlls -b <build dir>` finds them.
5. Includes the dependency, warning and build-speed modules (see [`cmake`](Code-cmake)).
6. Adds `src/engine`, `src/core` and `src/app`, then the tools and tests when enabled.

## `CMakePresets.json`

Configure, build and test presets: `mingw-debug`, `mingw-release` and `mingw-release-portable` for Windows (Qt 6.12 with MinGW 13.1 under `C:\Qt`), and `linux-debug` and `linux-release` for Linux (the system GCC and Qt). Each preset is only offered on its own platform, through a `hostSystemName` condition. Personal variations go in a git-ignored `CMakeUserPresets.json`. See [Building and running](Dev-Building#configure-build-test).

## `.clang-format`

The C++ formatting rules: LLVM-based, 4-space indent, 110 columns, braces on their own line after classes, structs and functions, no `} // namespace x` closers (`FixNamespaceComments: false`), and include groups (project headers, then Qt, then other libraries, then the standard library). Within the library group `<windows.h>` always sorts first, because headers such as `<dbghelp.h>` need it included before them. Check with clang-format **22.1.8**, the version CI uses. See [Code style and CI](Dev-Style-and-CI).

## `.git-blame-ignore-revs`

Commits that only reformatted code, hidden from `git blame`. GitHub reads it automatically; locally, run `git config blame.ignoreRevsFile .git-blame-ignore-revs` once.

## `.gitattributes`

Line-ending rules. Text files are checked out with LF, except Windows-only files (`*.bat`, `*.cmd`, `*.iss`, `*.rc`), which keep CRLF: `packaging/installer.iss` must keep Windows line endings even when edited on Linux. `tests/fixtures/` and `resources/patches/` are byte-exact and never normalized, since the tests and patches compare bytes.

## `.gitignore`

Ignored paths: the build trees (`build/`, `out/`, `dist/`), local CMake and editor state (`CMakeUserPresets.json`, `.vscode/`, `.idea/`, ...), parity-test scratch output, and the two **reference checkouts** kept locally as porting references and test oracles but never committed: the original Python app at `Smart Citizen CPLusPLus/`, and the C# tools at `unp4k/`.

## `README.md`, `LICENSE`, `NOTICE`, `CODE_OF_CONDUCT.md`

The project README (what SCXtool is, downloads, building, installing on Linux, acknowledgements), the Apache 2.0 license, the project's notice file (copyright, third-party attributions, and the statement that SCXtool isn't affiliated with Cloud Imperium Games), and the code of conduct.
