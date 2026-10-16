# Notes: `tests`

The comments that used to sit in the source files of `tests`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tests`](Code-tests).

## `CMakeLists.txt`

**[Lines 1–4](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/CMakeLists.txt#L1-L4)** · above `get_filename_component(SC_COMPILER_BIN "${CMAKE_CXX_COMPILER}" DIRECTORY)`

Test suite (Qt Test + CTest).

```
ctest --preset mingw-debug                 all unit tests
ctest --preset mingw-debug -L parity       parity tests (need SCX_P4K, see tests/parity)
```

**[Line 6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/CMakeLists.txt#L6)** · above `get_filename_component(SC_COMPILER_BIN "${CMAKE_CXX_COMPILER}" DIRECTORY)`

Runtime DLL directories, so tests run from the build tree without deployment.

**[Lines 13–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/CMakeLists.txt#L13-L15)** · above `set(SC_TEST_ENV "QT_FORCE_STDERR_LOGGING=1")`

On Windows Qt sends QtTest's text log and qDebug/qInfo to the debugger, not stdout, when the process has no console (as under CTest); without this, --output-on-failure shows nothing.

**[Lines 18–23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/CMakeLists.txt#L18-L23)** · above `function(sc_share_test_pch name base)`

Tests share precompiled headers: most are a single file, so a header per test would cost as much as it saves. GCC rejects a header built with other macros, so each folder has its own (Qt Test defines the folder as QT\_TESTCASE\_BUILDDIR), one per library the tests are built on. A test that links another Qt module (which defines QT\_&lt;MODULE>\_LIB, tested in &lt;QTest>) parses the headers itself.

**[Lines 40–41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/CMakeLists.txt#L40-L41)** · above `set_source_files_properties("${CMAKE_CURRENT_BINARY_DIR}/${name}_autogen/mocs_compilation.cpp"`

Each test includes its own .moc, leaving AUTOMOC's file empty; loading the header there costs seconds for nothing.

**[Lines 46–47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/CMakeLists.txt#L46-L47)** · above `function(sc_add_test name)`

sc\_add\_test(&lt;name> SOURCES &lt;files...> LIBS &lt;targets...> \[LABELS &lt;labels...>\]) The first of LIBS is the library the test is built on.

## `pch.cpp`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/pch.cpp#L1)** · at the end of the file

Builds the tests' shared precompiled headers (see tests/CMakeLists.txt).
