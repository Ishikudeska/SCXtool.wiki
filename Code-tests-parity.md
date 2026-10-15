# `tests/parity`

Notes moved out of the source files in `tests/parity`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/CMakeLists.txt#L1-L3)** · `sc_add_test(tst_parity_engine`

> Parity against the original Python/.NET tools' output on a real install.
> Opt in: set SCX_P4K (see tst_parity_engine.cpp), then
>   ctest --preset mingw-release -L parity

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/CMakeLists.txt#L16-L17)** · `set_tests_properties(tst_parity_engine PROPERTIES`

> The opt-in full sweep (SCX_PARITY_FULL=1) reads the whole 158 GB archive
> twice; lift QtTest's 5-minute per-function limit and CTest's timeout.

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/CMakeLists.txt#L29)** · `set_tests_properties(tst_parity_generator PROPERTIES`

> Two Python generator runs of up to a few minutes each.

## [`tst_parity_core.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_core.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_core.cpp#L1-L9)** · `#include "core/apply/ApplyService.h"`

> Core parity against the original Python (plan P5): the applied
> global.ini must be byte-equal to what Smart Citizen writes for the same
> base.ini, enhancement INIs and user.ini.
>
>   SCX_SC_CACHE  folder holding Smart Citizen's base.ini and enhancement
>                 INIs, default %USERPROFILE%\Documents\Smart Citizen\LIVE\cache
>                 (its user.ini is taken from the parent folder)
> Needs the reference checkout ("Smart Citizen CPLusPLus/", git-ignored) and
> a Python with PyQt6; skips otherwise.

## [`tst_parity_engine.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L1-L12)** · `#include "engine/Parallel.h"`

> Engine parity against the original tools' output (plan P1-P3).
>
> Needs a real Star Citizen install and the Smart Citizen caches produced
> from that same build:
>   SCX_P4K          path to Data.p4k (required; every test skips without it)
>   SCX_BASE_INI     unp4k's global.ini output, default
>                    %USERPROFILE%\Documents\Smart Citizen\LIVE\cache\base.ini
>   SCX_FORGE_CACHE  unforge's XML tree, default
>                    %LOCALAPPDATA%\Smart Citizen\LIVE\cache\dataforge\raw
>   SCX_PARITY_FULL  =1 to decode every entry in P2 (reads ~158 GB)
> After a game patch the caches are stale until Smart Citizen regenerates
> them, and P1/P3 fail until then.

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L50)** · `const char *const kKeepSubpaths[] = {`

> The subtrees Smart Citizen caches (DATAFORGE_KEEP_SUBPATHS).

**[Line 95](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L95)** · `void p1BaseIni()`

> P1: global.ini equals unp4k's extraction byte for byte.

**[Line 113](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L113-L114)** · `void p2Entries()`

> P2: entries decode to their recorded size and their stored bytes
> match CIG's SHA-256. Every encrypted entry plus a sample by default.

**[Line 157](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L157)** · `void p3DataForge()`

> P3: every record unforge cached is reproduced byte for byte.

**[Line 196](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L196)** · `patched.fetch_add(1); // rewritten by Smart Citizen's patcher (lxml)`

> rewritten by Smart Citizen's patcher (lxml)

**[Line 199](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L199)** · `static constexpr std::string_view kExtraFrame =`

> unforge's JIT sometimes adds one stack frame to the error text.

**[Line 224](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_engine.cpp#L224)** · `std::sort(cached.begin(), cached.end());`

> Records the cache should hold but doesn't.

## [`tst_parity_generator.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_generator.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_generator.cpp#L1-L15)** · `#include "core/enhancements/Generator.h"`

> Enhancements generator parity against the original Python (plan P4): the
> nine *_enhancements.ini files must be byte-equal to what
> scripts/generate_enhancements_ini.py writes from the same base.ini and
> DataForge cache, for the app's default options and a customised set.
>
>   SCX_SC_CACHE     folder holding base.ini, default
>                    %USERPROFILE%\Documents\Smart Citizen\LIVE\cache
>   SCX_FORGE_CACHE  DataForge cache, default
>                    %LOCALAPPDATA%\Smart Citizen\LIVE\cache\dataforge
> Needs the reference checkout ("Smart Citizen CPLusPLus/", git-ignored) and
> a Python with lxml; skips otherwise.
>
> Three courier titles take their route modifiers from Python set order, so
> they change with PYTHONHASHSEED; for those only the modifier-free text has
> to match.

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_generator.cpp#L35)** · `const QSet<QByteArray> kSeedDependentKeys = {`

> Keys whose Python value depends on the hash seed.

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_generator.cpp#L48)** · `QString compareIni(const QString &expectedPath, const QString &actualPath)`

> The first difference between two INI files, empty when they match.

**[Line 112](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/parity/tst_parity_generator.cpp#L112)** · `QTest::newRow("custom") << QByteArray(R"js({`

> Partial TagConfig dicts: from_dict fills the rest with defaults.
