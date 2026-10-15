# Building and running

## Prerequisites

Every platform needs:

- **Qt 6.8 or newer** with Core, Gui, Network, Concurrent, Qml, Quick, QuickControls2, Test and QuickTest (the presets and CI use Qt 6.12)
- **CMake 3.25 or newer** and **Ninja**
- **A C++23 compiler** (GCC 13 or newer; CI uses MinGW 13.1 on Windows)

zstd, zlib and pugixml are downloaded and built by CMake at configure time, pinned by URL and SHA-256 in `cmake/Dependencies.cmake`. You don't install them.

Optional, but they make a difference:

- **lld**: Debug builds link with it when `ld.lld` is on `PATH`. GNU ld takes about 50 seconds to link the Debug app; lld takes a few. Turn it off with `-DSC_USE_LLD=OFF`.
- **ccache**: pass `-DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache` when configuring.
- **clang-format 22.1.8**: the exact version CI checks formatting with. See [Code style and CI](Dev-Style-and-CI).

### Windows

The presets expect Qt 6.12 with MinGW 13.1 installed by the Qt online installer under `C:\Qt`:

- `C:\Qt\6.12.0\mingw_64`
- `C:\Qt\Tools\mingw1310_64`
- `C:\Qt\Tools\Ninja\ninja.exe`

If your Qt lives elsewhere, copy the `mingw-base` preset into a `CMakeUserPresets.json` (git-ignored) with your own paths rather than editing `CMakePresets.json`.

### Arch Linux

```sh
sudo pacman -S --needed base-devel cmake ninja qt6-base qt6-declarative
sudo pacman -S --needed lld ccache clang   # optional
```

Other distributions need the same pieces under their own package names. The Linux presets use the system GCC and Qt, so there are no paths to set.

## Configure, build, test

Presets are in `CMakePresets.json`. Each one builds into `build/<preset>`. The MinGW presets appear only on Windows and the Linux ones only on Linux.

| Preset | Builds |
|---|---|
| `mingw-debug`, `linux-debug` | The app, the developer tools and the tests |
| `mingw-release`, `linux-release` | The app only |
| `mingw-release-portable` | The app only, as a portable build (settings and data beside the exe) |

```sh
cmake --preset linux-debug          # or mingw-debug
cmake --build --preset linux-debug
ctest --preset linux-debug -LE parity
```

`-LE parity` leaves out the parity tests, which need a real game install and the original Python app. On Linux, run the tests headless with `QT_QPA_PLATFORM=offscreen` in front of `ctest`, or the QML tests open windows.

The build options, all `ON` by default unless noted:

| Option | Effect |
|---|---|
| `SC_BUILD_TESTS` | Build the test suite |
| `SC_BUILD_TOOLS` | Build `scxtool`, `scxgen`, `scxmissions` and `scxloadout` |
| `SC_USE_PCH` | Precompile the common Qt and standard headers |
| `SC_USE_LLD` | Link Debug builds with lld when it is available |
| `SC_WARNINGS_AS_ERRORS` | `-Werror` (`OFF` by default) |
| `APP_PORTABLE` | Portable build (`OFF` by default) |
| `APP_UPDATE_REPO` | GitHub `owner/repo` for the update check; empty turns the check off |

## Running the app

The app is `build/<preset>/src/app/SCXtool` (`SCXtool.exe` on Windows). It uses your real settings and data folders, the same as an installed copy. To keep a development profile separate, point it at another settings file:

```sh
SCX_SETTINGS_FILE=$HOME/scx-dev/settings.ini build/linux-debug/src/app/SCXtool
```

Useful command-line flags, mostly for screenshots and checks:

| Flag | Does |
|---|---|
| `--smoke-test` | Starts, loads the UI, quits after half a second (what the `app_smoke` test runs) |
| `--screenshot <file.png> [page]` | Renders the window to a PNG once no job has run for a second, then exits |
| `--size <W>x<H>` | Window size for `--screenshot` |
| `--load` | Reads the cached strings without the startup prompts |
| `--explorer <path>` | Opens the P4K Explorer at an archive path |
| `--tour [n]` | Starts the guided tour, `n` steps in |

Set `SCX_DEBUG` (to any value) to log at debug level. The log goes to `<data folder>/logs/app.log` and to the Log page.

## Editor setup

`CMAKE_EXPORT_COMPILE_COMMANDS` is on, so clangd and other tools find `build/<preset>/compile_commands.json`. Two things to know:

- GCC's precompiled headers are skipped by Clang-based tools, which parse the headers themselves. Pass them `-Wno-ignored-gch`, or a `-Werror` setup makes that skip an error.
- QML modules are written to the build root, where `qmlls -b build/<preset>` looks for them.

In VS Code with CMake Tools, pick a configure preset with **CMake: Select Configure Preset**. If an old cache points at the wrong toolchain, run **CMake: Delete Cache and Reconfigure**.
