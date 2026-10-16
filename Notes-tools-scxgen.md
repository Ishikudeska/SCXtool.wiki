# Notes: `tools/scxgen`

The comments that used to sit in the source files of `tools/scxgen`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tools/scxgen`](Code-tools-scxgen).

## `CMakeLists.txt`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxgen/CMakeLists.txt#L1)** · above `add_executable(scxgen main.cpp)`

Developer CLI: the enhancements generator over a real DataForge cache (P4 parity). Not shipped.

## `main.cpp`

**[Lines 1–5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxgen/main.cpp#L1-L5)** · above `#include "core/enhancements/Generator.h"`

Runs the C++ enhancements generator outside the app, for parity runs against tools/parity/run\_python\_generator.py (same options JSON).

```
scxgen --base-ini <base.ini> --forge-dir <dataforge> --out <dir>
       [--options opts.json] [--patches <dir>] [--threads N]
```

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxgen/main.cpp#L60)** · in `main`, above `QDir().mkpath(outDir);`

main() writes beside its base.ini: give it a private copy.

**[Line 72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxgen/main.cpp#L72)** · in `main`, on `options.missionTitleTags.insert(QStringLiteral("rep_track"), false);`

the app's default
