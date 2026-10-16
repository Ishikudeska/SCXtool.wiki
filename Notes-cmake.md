# Notes: `cmake`

The comments that used to sit in the source files of `cmake`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`cmake`](Code-cmake).

## `AppIdentity.cmake`

**[Lines 1–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/AppIdentity.cmake#L1-L8)** · above `set(APP_NAME "SCXtool")`

Single source of truth for the application's identity.

APP\_NAME is the display name; it also names the settings file location (%APPDATA%\\&lt;APP\_ORG>\\) and the default data folders (Documents\\&lt;APP\_NAME>\\, %LOCALAPPDATA%\\&lt;APP\_NAME>\\). APP\_EXE\_NAME names the executable and the release files (&lt;exe>-&lt;version>-Setup.exe, which the update check looks for), so it stays plain ASCII: GitHub renames release assets with symbols such as '+'. Nothing else in the tree hard-codes the name.

**[Lines 15–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/AppIdentity.cmake#L15-L17)** · above `set(APP_LEGACY_NAME "Smart Citizen++")`

The app's former name. Its settings and data folders are moved to the current name on first launch (src/core/LegacyData.cpp), and its stamps in the game text and its settings backups are still recognized.

**[Lines 19–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/AppIdentity.cmake#L19-L21)** · above `set(APP_UPDATE_REPO "Ishikudeska/SCXtool" CACHE STRING "GitHub owner/repo for the update chec…`

GitHub "owner/repo" whose releases the in-app update check reads. Empty turns the check off (no network call is made); distro packages pass -DAPP\_UPDATE\_REPO= so updates come from the package manager instead.

## `BuildSpeed.cmake`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/BuildSpeed.cmake#L1)** · above `option(SC_USE_PCH "Precompile the common Qt and standard headers" ON)`

Build speed: precompiled headers, and the lld linker for Debug builds.

**[Lines 3–7](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/BuildSpeed.cmake#L3-L7)** · above `option(SC_USE_PCH "Precompile the common Qt and standard headers" ON)`

The Qt and standard headers most files include, parsed once per target instead of once per file. Clang tools reading compile\_commands.json (clazy, clang-tidy, clangd) skip GCC's precompiled headers and parse the headers themselves; pass them -Wno-ignored-gch, or -Werror makes the skip an error.

**[Line 16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/BuildSpeed.cmake#L16)** · above `function(sc_precompile target)`

sc\_precompile(&lt;target> \[headers...\]): the common headers plus `headers`.

**[Lines 23–25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/BuildSpeed.cmake#L23-L25)** · above `option(SC_USE_LLD "Link Debug builds with lld when it is available" ON)`

GNU ld takes about 50 s to link the Debug app; lld takes a few. Used when a working ld.lld is on PATH (LLVM, which GitHub's Windows runners have), else the default linker. Release builds, which ship, keep GNU ld.

**[Lines 28–29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/BuildSpeed.cmake#L28-L29)** · above `find_program(SC_LLD ld.lld)`

find\_program looks again on each configure until it succeeds, so a build picks lld up once LLVM is installed; the check's result sticks.

## `Dependencies.cmake`

Sections: zstd (P4K entries are ZSTD frames) · zlib (raw DEFLATE entries; zip writer) · pugixml (XML DOM + XPath for DataForge records)

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/Dependencies.cmake#L1-L2)** · above `include(FetchContent)`

Third-party libraries, built from source with the same toolchain as the app. Pinned by URL + SHA-256 so builds are reproducible.

### pugixml (XML DOM + XPath for DataForge records)

**[Lines 41–42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/Dependencies.cmake#L41-L42)** · above `target_include_directories(zlibstatic INTERFACE`

zlib's CMakeLists does not attach include directories to its targets, and zconf.h is generated into the binary dir.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/cmake/Dependencies.cmake#L48)** · above `foreach(_dep libzstd_static zlibstatic pugixml-static)`

Third-party code is not ours to warn about.
