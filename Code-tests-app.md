# `tests/app`

Notes moved out of the source files in `tests/app`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/CMakeLists.txt#L1)** · `add_test(NAME app_smoke COMMAND scapp --smoke-test)`

> Launches the real executable headlessly and expects a clean exit.

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/CMakeLists.txt#L10)** · `sc_add_test(tst_app_taskrunner`

> The app layer is an executable, so its units compile straight into the test.

## [`tst_stringtablemodel.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_stringtablemodel.cpp)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_stringtablemodel.cpp#L9-L10)** · `class TestStringTableModel : public QObject`

> The String Editor's model over the core filter/sort functions: rows,
> search, edits and their counts, and sorting.

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_stringtablemodel.cpp#L57)** · `m.sortBy(ColKey); // same column again: descending`

> same column again: descending

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_stringtablemodel.cpp#L61)** · `m.sortBy(ColCurrent); // a new column starts ascending`

> a new column starts ascending

**[Line 76](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_stringtablemodel.cpp#L76)** · `m.setSearchText(QStringLiteral("avenger")); // the same filter: no refilter, no signal`

> the same filter: no refilter, no signal

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_stringtablemodel.cpp#L80)** · `QCOMPARE(m.visibleCount(), 0); // both filters apply`

> both filters apply

## [`tst_taskrunner.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_taskrunner.cpp)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_taskrunner.cpp#L12-L13)** · `class TestTaskRunner : public QObject`

> The job queue behind the progress overlay: one job at a time, results on
> the GUI thread, cancellation, and failures surfaced.

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/app/tst_taskrunner.cpp#L69)** · `void jobsChainedFromDoneRunOneAtATime()`

> A `done` that queues two jobs must not get them run side by side.
