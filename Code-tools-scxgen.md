# `tools/scxgen`

Notes moved out of the source files in `tools/scxgen`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxgen/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxgen/CMakeLists.txt#L1)** · `add_executable(scxgen main.cpp)`

> Developer CLI: the enhancements generator over a real DataForge cache (P4 parity). Not shipped.

## [`main.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxgen/main.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxgen/main.cpp#L1-L5)** · `#include "core/enhancements/Generator.h"`

> Runs the C++ enhancements generator outside the app, for parity runs
> against tools/parity/run_python_generator.py (same options JSON).
>
>   scxgen --base-ini &lt;base.ini&gt; --forge-dir &lt;dataforge&gt; --out &lt;dir&gt;
>          [--options opts.json] [--patches &lt;dir&gt;] [--threads N]

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxgen/main.cpp#L60)** · `QDir().mkpath(outDir);`

> main() writes beside its base.ini: give it a private copy.

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxgen/main.cpp#L72)** · `options.missionTitleTags.insert(QStringLiteral("rep_track"), false); // the app's default`

> the app's default
