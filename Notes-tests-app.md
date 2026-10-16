# Notes: `tests/app`

The comments that used to sit in the source files of `tests/app`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tests/app`](Code-tests-app).

## `CMakeLists.txt`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/CMakeLists.txt#L1)** · above `add_test(NAME app_smoke COMMAND scapp --smoke-test)`

Launches the real executable headlessly and expects a clean exit.

**[Line 10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/CMakeLists.txt#L10)** · above `sc_add_test(tst_app_taskrunner`

The app layer is an executable, so its units compile straight into the test.

## `tst_stringtablemodel.cpp`

**[Lines 9–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/tst_stringtablemodel.cpp#L9-L10)** · above `class TestStringTableModel : public QObject`

The String Editor's model over the core filter/sort functions: rows, search, edits and their counts, and sorting.

**[Line 57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/tst_stringtablemodel.cpp#L57)** · in `TestStringTableModel::loadsAndSortsByKey`, on `m.sortBy(ColKey);`

same column again: descending

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/tst_stringtablemodel.cpp#L61)** · in `TestStringTableModel::loadsAndSortsByKey`, on `m.sortBy(ColCurrent);`

a new column starts ascending

**[Line 76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/tst_stringtablemodel.cpp#L76)** · in `TestStringTableModel::searchesCaseInsensitively`, on `m.setSearchText(QStringLiteral("avenger"));`

the same filter: no refilter, no signal

**[Line 80](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/tst_stringtablemodel.cpp#L80)** · in `TestStringTableModel::searchesCaseInsensitively`, on `QCOMPARE(m.visibleCount(), 0);`

both filters apply

## `tst_taskrunner.cpp`

**[Lines 12–13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/tst_taskrunner.cpp#L12-L13)** · above `class TestTaskRunner : public QObject`

The job queue behind the progress overlay: one job at a time, results on the GUI thread, cancellation, and failures surfaced.

**[Line 69](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/app/tst_taskrunner.cpp#L69)** · in `class TestTaskRunner`, above `void jobsChainedFromDoneRunOneAtATime()`

A `done` that queues two jobs must not get them run side by side.
