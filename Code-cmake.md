# `cmake`

The CMake modules the top-level `CMakeLists.txt` includes. Build options and presets are covered in [Building and running](Dev-Building).

Source: [`cmake`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/cmake)

Notes: [the comments that used to be in these files](Notes-cmake), each linked to the line it described.

## `AppIdentity.cmake`

The single source of the app's identity: `APP_NAME`, `APP_ORG`, `APP_EXE_NAME`, `APP_VERSION`, `APP_USER_MODEL_ID`, `APP_LEGACY_NAME`, `APP_UPDATE_REPO` and the `APP_PORTABLE` option. It's included before `project()`, because the project version comes from it. `src/core/AppIdentity.h.in` turns these into C++ constants, and `packaging/package.ps1` and the release workflow read the file directly. What each variable controls, and what changing one does to existing users, is in [Packaging and releases](Dev-Packaging#app-identity).

## `Dependencies.cmake`

zstd 1.5.7, zlib 1.3.1 and pugixml 1.15, fetched with `FetchContent` and pinned by URL and SHA-256, so every build uses exactly the same sources. All three are built as static libraries with the project's own compiler, with their programs, tests and install rules switched off.

Two adjustments:

- zlib's CMake doesn't attach its include folders to its target, and generates `zconf.h` into the build folder, so both are added to `zlibstatic` here.
- Warnings are silenced (`-w`) and Qt's automatic code generation is turned off for the three third-party targets.

The Arch package builds without the network by pointing `FETCHCONTENT_SOURCE_DIR_*` at pre-downloaded copies with the same hashes.

## `Warnings.cmake`

`sc_set_warnings(target)` applies the project's warnings to a target: `-Wall -Wextra -Wpedantic -Wshadow -Wnon-virtual-dtor -Woverloaded-virtual` on GCC and Clang (`/W4 /permissive- /utf-8` on MSVC). With `SC_WARNINGS_AS_ERRORS=ON`, which CI uses, warnings become errors. Every first-party target calls it.

## `BuildSpeed.cmake`

Two build-time savers:

- **Precompiled headers** (`SC_USE_PCH`, on by default). `sc_precompile(target [headers...])` precompiles the standard and Qt headers most files include (`SC_PCH_HEADERS`), plus any extras, so they're parsed once per target instead of once per file. Clang-based tools reading `compile_commands.json` (clangd, clang-tidy, clazy) skip GCC's precompiled headers and parse the headers themselves. Pass them `-Wno-ignored-gch`, or a `-Werror` setup turns that skip into an error.
- **The lld linker for Debug builds** (`SC_USE_LLD`, on by default). GNU ld takes about 50 seconds to link the Debug app; lld takes a few. It's used only when a working `ld.lld` is on `PATH`, and the check repeats on each configure until it succeeds, so installing LLVM later is picked up automatically. Release builds, which ship, keep GNU ld.
