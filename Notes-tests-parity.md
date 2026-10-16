# Notes: `tests/parity`

The comments that used to sit in the source files of `tests/parity`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tests/parity`](Code-tests-parity).

## `CMakeLists.txt`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/CMakeLists.txt#L1-L3)** · above `sc_add_test(tst_parity_engine`

Parity against the original Python/.NET tools' output on a real install. Opt in: set SCX\_P4K (see tst\_parity\_engine.cpp), then

```
ctest --preset mingw-release -L parity
```

**[Lines 16–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/CMakeLists.txt#L16-L17)** · above `set_tests_properties(tst_parity_engine PROPERTIES`

The opt-in full sweep (SCX\_PARITY\_FULL=1) reads the whole 158 GB archive twice; lift QtTest's 5-minute per-function limit and CTest's timeout.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/CMakeLists.txt#L29)** · above `set_tests_properties(tst_parity_generator PROPERTIES`

Two Python generator runs of up to a few minutes each.

## `tst_parity_core.cpp`

**[Lines 1–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_core.cpp#L1-L9)** · above `#include "core/apply/ApplyService.h"`

Core parity against the original Python: the applied global.ini must be byte-equal to what Smart Citizen writes for the same base.ini, enhancement INIs and user.ini.

```
SCX_SC_CACHE  folder holding Smart Citizen's base.ini and enhancement
              INIs, default %USERPROFILE%\Documents\Smart Citizen\LIVE\cache
              (its user.ini is taken from the parent folder)
```

Needs the reference checkout ("Smart Citizen CPLusPLus/", git-ignored) and a Python with PyQt6; skips otherwise.

## `tst_parity_engine.cpp`

**[Lines 1–12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L1-L12)** · above `#include "engine/Parallel.h"`

Engine parity against the original tools' output.

Needs a real Star Citizen install and the Smart Citizen caches produced from that same build:

```
SCX_P4K          path to Data.p4k (required; every test skips without it)
SCX_BASE_INI     unp4k's global.ini output, default
                 %USERPROFILE%\Documents\Smart Citizen\LIVE\cache\base.ini
SCX_FORGE_CACHE  unforge's XML tree, default
                 %LOCALAPPDATA%\Smart Citizen\LIVE\cache\dataforge\raw
SCX_PARITY_FULL  =1 to decode every entry in P2 (reads ~158 GB)
```

After a game patch the caches are stale until Smart Citizen regenerates them, and P1/P3 fail until then.

**[Line 50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L50)** · above `const char *const kKeepSubpaths[] = {`

The subtrees Smart Citizen caches (DATAFORGE\_KEEP\_SUBPATHS).

**[Line 95](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L95)** · in `class TestParityEngine`, above `void p1BaseIni()`

P1: global.ini equals unp4k's extraction byte for byte.

**[Lines 113–114](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L113-L114)** · in `class TestParityEngine`, above `void p2Entries()`

P2: entries decode to their recorded size and their stored bytes match CIG's SHA-256. Every encrypted entry plus a sample by default.

**[Line 157](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L157)** · in `class TestParityEngine`, above `void p3DataForge()`

P3: every record unforge cached is reproduced byte for byte.

**[Line 196](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L196)** · in `TestParityEngine::p3DataForge`, on `patched.fetch_add(1);`

rewritten by Smart Citizen's patcher (lxml)

**[Line 199](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L199)** · in `TestParityEngine::p3DataForge`, above `static constexpr std::string_view kExtraFrame =`

unforge's JIT sometimes adds one stack frame to the error text.

**[Line 224](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_engine.cpp#L224)** · in `TestParityEngine::p3DataForge`, above `std::sort(cached.begin(), cached.end());`

Records the cache should hold but doesn't.

## `tst_parity_generator.cpp`

**[Lines 1–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_generator.cpp#L1-L15)** · above `#include "core/enhancements/Generator.h"`

Enhancements generator parity against the original Python: the nine \*\_enhancements.ini files must be byte-equal to what scripts/generate\_enhancements\_ini.py writes from the same base.ini and DataForge cache, for the app's default options and a customised set.

```
SCX_SC_CACHE     folder holding base.ini, default
                 %USERPROFILE%\Documents\Smart Citizen\LIVE\cache
SCX_FORGE_CACHE  DataForge cache, default
                 %LOCALAPPDATA%\Smart Citizen\LIVE\cache\dataforge
```

Needs the reference checkout ("Smart Citizen CPLusPLus/", git-ignored) and a Python with lxml; skips otherwise.

Three courier titles take their route modifiers from Python set order, so they change with PYTHONHASHSEED; for those only the modifier-free text has to match.

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_generator.cpp#L35)** · above `const QSet<QByteArray> kSeedDependentKeys = {`

Keys whose Python value depends on the hash seed.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_generator.cpp#L48)** · above `QString compareIni(const QString &expectedPath, const QString &actualPath)`

The first difference between two INI files, empty when they match.

**[Line 112](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/parity/tst_parity_generator.cpp#L112)** · in `TestParityGenerator::p4GeneratorMatchesPython_data`, above `QTest::newRow("custom") << QByteArray(R"js({`

Partial TagConfig dicts: from\_dict fills the rest with defaults.
