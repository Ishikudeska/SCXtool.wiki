# `tests/app`

Tests for `src/app`. The app layer is an executable rather than a library, so these tests compile the source files they need directly (see `CMakeLists.txt`).

Source: [`tests/app`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tests/app)

Notes: [the comments that used to be in these files](Notes-tests-app), each linked to the line it described.

## `CMakeLists.txt`

- **`app_smoke`** (labels `smoke app`): runs the real `SCXtool --smoke-test` headless (`QT_QPA_PLATFORM=offscreen`) with a 30-second timeout. It passes if the app starts, loads all its QML and exits cleanly, which catches QML errors that only show up at run time. It runs against your real settings and data folders, as the app normally does, so it writes to the `logs` folder there.
- The two unit tests below, each compiling the app source file it tests.

## `tst_taskrunner.cpp`

The job queue behind the progress overlay: jobs run one at a time, in order, off the GUI thread, with results back on the GUI thread; `cancelAll` drops the queue and cancels the current job; jobs chained from a `done` callback still run one at a time; a job that throws is reported and its `done` still runs.

## `tst_stringtablemodel.cpp`

The String Editor's model over the core filter and sort functions: loading and sorting by key, case-insensitive search, and edits updating the row's status and the counts.
