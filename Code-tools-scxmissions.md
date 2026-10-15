# `tools/scxmissions`

Notes moved out of the source files in `tools/scxmissions`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxmissions/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxmissions/CMakeLists.txt#L1)** · `add_executable(scxmissions main.cpp)`

> Developer CLI: the mission catalog over a real DataForge cache. Not shipped.

**[Line 5](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxmissions/CMakeLists.txt#L5)** · `target_compile_definitions(scxmissions PRIVATE SC_PATCHES_DIR="${PROJECT_SOURCE_DIR}/resources/patches")`

> The app reads its DataForge patches from qrc; the tool, from the source tree.

## [`main.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxmissions/main.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxmissions/main.cpp#L1-L5)** · `#include "core/missions/Catalog.h"`

> scxmissions: the mission catalog outside the app, for checking it against
> real game data.
>
>   scxmissions forge &lt;Data.p4k&gt; &lt;cache-dir&gt;        DataForge cache, as the app builds it
>   scxmissions dump &lt;cache-dir&gt; &lt;base.ini&gt; [out.tsv]   the catalog as TSV, with a summary
