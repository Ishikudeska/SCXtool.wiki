# `tests`

Notes moved out of the source files in `tests`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/CMakeLists.txt#L1-L4)** · `get_filename_component(SC_COMPILER_BIN "${CMAKE_CXX_COMPILER}" DIRECTORY)`

> Test suite (Qt Test + CTest).
>
>   ctest --preset mingw-debug                 all unit tests
>   ctest --preset mingw-debug -L parity       parity tests (need SCX_P4K, see tests/parity)

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/CMakeLists.txt#L6)** · `get_filename_component(SC_COMPILER_BIN "${CMAKE_CXX_COMPILER}" DIRECTORY)`

> Runtime DLL directories, so tests run from the build tree without deployment.

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/CMakeLists.txt#L13-L15)** · `set(SC_TEST_ENV "QT_FORCE_STDERR_LOGGING=1")`

> On Windows Qt sends QtTest's text log and qDebug/qInfo to the debugger, not
> stdout, when the process has no console (as under CTest); without this,
> --output-on-failure shows nothing.

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/CMakeLists.txt#L18-L23)** · `function(sc_share_test_pch name base)`

> Tests share precompiled headers: most are a single file, so a header per
> test would cost as much as it saves. GCC rejects a header built with other
> macros, so each folder has its own (Qt Test defines the folder as
> QT_TESTCASE_BUILDDIR), one per library the tests are built on. A test that
> links another Qt module (which defines QT_&lt;MODULE&gt;_LIB, tested in &lt;QTest&gt;)
> parses the headers itself.

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/CMakeLists.txt#L40-L41)** · `set_source_files_properties("${CMAKE_CURRENT_BINARY_DIR}/${name}_autogen/mocs_compilation.cpp"`

> Each test includes its own .moc, leaving AUTOMOC's file empty; loading
> the header there costs seconds for nothing.

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/CMakeLists.txt#L46-L47)** · `function(sc_add_test name)`

> sc_add_test(&lt;name&gt; SOURCES &lt;files...&gt; LIBS &lt;targets...&gt; [LABELS &lt;labels...&gt;])
> The first of LIBS is the library the test is built on.

## [`pch.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/pch.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/pch.cpp#L1)**

> Builds the tests' shared precompiled headers (see tests/CMakeLists.txt).
