# `cmake`

Notes moved out of the source files in `cmake`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`AppIdentity.cmake`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/AppIdentity.cmake)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/AppIdentity.cmake#L1-L8)** · `set(APP_NAME     "Smart Citizen++")`

> Single source of truth for the application's identity.
>
> APP_NAME is the display name; it also names the settings file location
> (%APPDATA%\&lt;APP_ORG&gt;\) and the default data folders (Documents\&lt;APP_NAME&gt;\,
> %LOCALAPPDATA%\&lt;APP_NAME&gt;\). APP_EXE_NAME names the executable and the
> release files (&lt;exe&gt;-&lt;version&gt;-Setup.exe, which the update check looks
> for), so it stays plain ASCII: GitHub renames release assets with symbols
> such as '+'. Nothing else in the tree hard-codes the name.

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/AppIdentity.cmake#L15-L17)** · `set(APP_UPDATE_REPO "Ishikudeska/Smart-Citizen-plus-plus" CACHE STRING "GitHub owner/repo for the update check")`

> GitHub "owner/repo" whose releases the in-app update check reads. Empty
> turns the check off (no network call is made); distro packages pass
> -DAPP_UPDATE_REPO= so updates come from the package manager instead.

## [`BuildSpeed.cmake`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/BuildSpeed.cmake)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/BuildSpeed.cmake#L1)** · `option(SC_USE_PCH "Precompile the common Qt and standard headers" ON)`

> Build speed: precompiled headers, and the lld linker for Debug builds.

**[Line 3](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/BuildSpeed.cmake#L3-L7)** · `option(SC_USE_PCH "Precompile the common Qt and standard headers" ON)`

> The Qt and standard headers most files include, parsed once per target
> instead of once per file. Clang tools reading compile_commands.json
> (clazy, clang-tidy, clangd) skip GCC's precompiled headers and parse the
> headers themselves; pass them -Wno-ignored-gch, or -Werror makes the skip an
> error.

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/BuildSpeed.cmake#L16)** · `function(sc_precompile target)`

> sc_precompile(&lt;target&gt; [headers...]): the common headers plus `headers`.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/BuildSpeed.cmake#L23-L25)** · `option(SC_USE_LLD "Link Debug builds with lld when it is available" ON)`

> GNU ld takes about 50 s to link the Debug app; lld takes a few. Used when
> a working ld.lld is on PATH (LLVM, which GitHub's Windows runners have),
> else the default linker. Release builds, which ship, keep GNU ld.

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/BuildSpeed.cmake#L28-L29)** · `find_program(SC_LLD ld.lld)`

> find_program looks again on each configure until it succeeds, so a
> build picks lld up once LLVM is installed; the check's result sticks.

## [`Dependencies.cmake`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/Dependencies.cmake)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/Dependencies.cmake#L1-L2)** · `include(FetchContent)`

> Third-party libraries, built from source with the same toolchain as the app.
> Pinned by URL + SHA-256 so builds are reproducible.

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/Dependencies.cmake#L6)** · `set(ZSTD_BUILD_PROGRAMS       OFF CACHE BOOL "" FORCE)`

> --- zstd (P4K entries are ZSTD frames) -------------------------------------

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/Dependencies.cmake#L21)** · `set(ZLIB_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)`

> --- zlib (raw DEFLATE entries; zip writer) ---------------------------------

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/Dependencies.cmake#L30)** · `set(PUGIXML_BUILD_TESTS OFF CACHE BOOL "" FORCE)`

> --- pugixml (XML DOM + XPath for DataForge records) ------------------------

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/Dependencies.cmake#L41-L42)** · `target_include_directories(zlibstatic INTERFACE`

> zlib's CMakeLists does not attach include directories to its targets, and
> zconf.h is generated into the binary dir.

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/cmake/Dependencies.cmake#L48)** · `foreach(_dep libzstd_static zlibstatic pugixml-static)`

> Third-party code is not ours to warn about.
