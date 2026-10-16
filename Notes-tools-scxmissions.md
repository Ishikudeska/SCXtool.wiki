# Notes: `tools/scxmissions`

The comments that used to sit in the source files of `tools/scxmissions`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tools/scxmissions`](Code-tools-scxmissions).

## `CMakeLists.txt`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxmissions/CMakeLists.txt#L1)** · above `add_executable(scxmissions main.cpp)`

Developer CLI: the mission catalog over a real DataForge cache. Not shipped.

**[Line 5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxmissions/CMakeLists.txt#L5)** · above `target_compile_definitions(scxmissions PRIVATE SC_PATCHES_DIR="${PROJECT_SOURCE_DIR}/resources/patches")`

The app reads its DataForge patches from qrc; the tool, from the source tree.

## `main.cpp`

**[Lines 1–5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxmissions/main.cpp#L1-L5)** · above `#include "core/missions/Catalog.h"`

scxmissions: the mission catalog outside the app, for checking it against real game data.

```
scxmissions forge <Data.p4k> <cache-dir>        DataForge cache, as the app builds it
scxmissions dump <cache-dir> <base.ini> [out.tsv]   the catalog as TSV, with a summary
```
