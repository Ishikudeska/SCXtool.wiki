# Testing

Tests use Qt Test and run under CTest. Each test is its own executable, built by the `*-debug` presets.

```sh
ctest --preset linux-debug -LE parity            # everything but parity
ctest --preset linux-debug -L engine             # one area
ctest --preset linux-debug -R tst_core_apply     # one test
build/linux-debug/tests/core/tst_core_apply gameFileTrailingNewlineShape   # one test function, run directly
```

On Linux, prefix `ctest` with `QT_QPA_PLATFORM=offscreen` so nothing opens a window. The test presets already print a failing test's output.

## Kinds of test

| Label | Where | What it checks | Needs |
|---|---|---|---|
| `unit` plus `engine`, `core` or `app` | `tests/engine`, `tests/core`, `tests/app` | One module each: `tst_p4k.cpp` tests `engine/p4k`, `tst_apply.cpp` tests `core/apply`, and so on | Nothing; fully self-contained |
| `smoke` | `tests/app` (`app_smoke`) | The real executable starts, loads its QML and exits cleanly (`SCXtool --smoke-test`) | A Qt platform plugin (`offscreen` works) |
| `parity` | `tests/parity` | Byte-for-byte equality with the original tools on a real install: the engine against unp4k/unforge, the generator and the apply against Smart Citizen's Python | A game install, the reference sources, Python |

The smoke test runs against **your real settings and data folders**, as the app normally does (it writes to the `logs` folder there). Keep that in mind when a change touches startup.

## Self-contained tests

Engine tests build their inputs in memory instead of shipping game files:

- `tests/engine/P4kBuilder.h` writes small P4K archives laid out the way CIG's are: ZIP64 everywhere, the 206-byte extra field, AES-encrypted ZSTD entries, and the off-by-1,024 directory size.
- `tests/engine/DcbBuilder.h` writes small DataForge (`.dcb`, version 8) databases.

Core tests that need recorded behaviour of the Python app read fixtures from `tests/fixtures/`:

| Fixture | Recorded by | Used by |
|---|---|---|
| `generator_calls.json` | `tools/parity/gen_generator_fixtures.py` | `tst_generator.cpp` |
| `tag_builder.json` | `tools/parity/gen_tag_fixtures.py` | `tst_tags.cpp` |
| `blueprints.json` | `tools/parity/gen_blueprint_fixtures.py` | `tst_blueprints.cpp` |
| `smartcitizen_settings_backup.zip` | A real Smart Citizen settings export | `tst_services.cpp` (importing it) |

When you change a ported behaviour on purpose, re-record the fixture with its script rather than editing the JSON by hand.

## Parity tests

The parity tests are opt-in. They skip, rather than fail, when what they need is missing:

- **The original Python app**, checked out at `Smart Citizen CPLusPLus/` in the repository root (git-ignored), for the generator and apply tests. The C# tools it relied on are kept the same way at `unp4k/`, as a porting reference.
- **A Star Citizen install**, and the caches the original tools produced from it.
- **Python** with lxml (generator) or PyQt6 (apply).

| Variable | For | Default |
|---|---|---|
| `SCX_P4K` | Path to `Data.p4k` (the engine tests skip without it) | none |
| `SCX_BASE_INI` | unp4k's `global.ini` output | `%USERPROFILE%\Documents\Smart Citizen\LIVE\cache\base.ini` |
| `SCX_FORGE_CACHE` | unforge's XML tree | `%LOCALAPPDATA%\Smart Citizen\LIVE\cache\dataforge` |
| `SCX_SC_CACHE` | Smart Citizen's `base.ini` and enhancement INIs | `%USERPROFILE%\Documents\Smart Citizen\LIVE\cache` |
| `SCX_PARITY_FULL` | `1` decodes every archive entry (reads about 158 GB) | off |

After a game patch, the reference caches are stale until the original tools regenerate them, and some parity tests fail until then.

Other test switches:

| Variable | For |
|---|---|
| `SCX_NETWORK_TESTS=1` | `tst_core_appupdater` also queries the real GitHub repository |
| `SCX_GAME_CONFIG_DIR` | A folder holding the game's `attributes.xml`, `defaultProfile.xml` and `keybinding_localization.xml` (for example the app's `<DataForge cache>/config`): `tst_core_gamesettings` checks the bundled definitions against them |
| `SCX_GAME_PROFILE_DIR` | With the above, a real `…/Profiles/default` folder: the player's files must round-trip unchanged. Only read, never written |

## Adding a test

1. Write `tests/<area>/tst_<name>.cpp` as a Qt Test class: private slots are test functions, `QTEST_GUILESS_MAIN(TestName)` at the end (`QTEST_MAIN` if it needs a GUI), and `#include "tst_<name>.moc"` after it.
2. Register it in `tests/<area>/CMakeLists.txt`:

   ```cmake
   sc_add_test(tst_core_name
       SOURCES tst_name.cpp
       LIBS sccore          # the first library is the one the test is built on
       LABELS unit core
   )
   ```

3. Use `QTemporaryDir` for anything on disk. Never write to the user's real folders: pass explicit paths, or point `SCX_SETTINGS_FILE` at a temporary file.

`app`-layer code isn't in a library, so an `app` test compiles the source files it needs directly (see `tests/app/CMakeLists.txt`).

Test names follow `tst_<area>_<module>`, matching the folder and the module under test.
