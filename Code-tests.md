# `tests`

The test suite: Qt Test executables run by CTest. How to run them, the labels, and how to add one are in [Testing](Dev-Testing). This page covers the folder's own files; each subfolder has its own page: [`tests/engine`](Code-tests-engine), [`tests/core`](Code-tests-core), [`tests/app`](Code-tests-app), [`tests/parity`](Code-tests-parity).

Source: [`tests`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tests)

Notes: [the comments that used to be in these files](Notes-tests), each linked to the line it described.

## `CMakeLists.txt`

- **`sc_add_test(name SOURCES ... LIBS ... LABELS ...)`**: the helper every test uses. It builds an executable linked with Qt Test and the given libraries, applies the project's warnings, registers it with CTest, and sets its labels and environment. The first library in `LIBS` is the one the test is "built on", which decides which shared precompiled header it uses.
- **Test environment.**
  - On Windows, the Qt and compiler `bin` folders are put on `PATH`, so tests run straight from the build tree without deploying DLLs.
  - `QT_FORCE_STDERR_LOGGING=1`, because on Windows Qt otherwise sends test output to the debugger when there's no console (as under CTest), and `--output-on-failure` would show nothing.
- **Shared precompiled headers.** Most tests are a single file, so a precompiled header per test would cost as much as it saves. Instead, each folder shares one per library the tests build on, compiled from `pch.cpp` (`sc_share_test_pch`). GCC rejects a precompiled header built with different macros, which is why it's one per folder and library: Qt Test defines the folder as `QT_TESTCASE_BUILDDIR`. A test that links an extra Qt module parses the headers itself.

## `pch.cpp`

An empty source file whose only job is to compile the shared precompiled headers described above.

## `fixtures/`

Recorded outputs of the original Python app, replayed by the core tests:

| File | Recorded by | Checked by |
|---|---|---|
| `generator_calls.json` | `tools/parity/gen_generator_fixtures.py` | `tst_generator` |
| `tag_builder.json` | `tools/parity/gen_tag_fixtures.py` | `tst_tags` |
| `blueprints.json` | `tools/parity/gen_blueprint_fixtures.py` | `tst_blueprints` |
| `smartcitizen_settings_backup.zip` | Smart Citizen's own `write_profile_zip` | `tst_services` |

Re-record a fixture with its script when a ported behaviour changes on purpose; don't edit the JSON by hand.
