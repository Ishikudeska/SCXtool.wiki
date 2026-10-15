# `src/engine`

Notes moved out of the source files in `src/engine`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/CMakeLists.txt#L1-L2)** · `add_library(scengine STATIC`

> Format library: P4K archives, DataForge, CryXML, game-data export.
> Deliberately Qt-free so it can be tested and reused without an event loop.

## [`Error.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Error.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Error.h#L10)** · `Io,          // a read or write failed`

> a read or write failed

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Error.h#L11)** · `NotFound,    // file or archive entry missing`

> file or archive entry missing

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Error.h#L12)** · `Locked,      // file held open by another process (e.g. the RSI Launcher patching Data.p4k)`

> file held open by another process (e.g. the RSI Launcher patching Data.p4k)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Error.h#L13)** · `Format,      // not the format we expected`

> not the format we expected

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Error.h#L14)** · `Unsupported, // valid data using a feature we don't implement`

> valid data using a feature we don't implement

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Error.h#L15)** · `Corrupt,     // data failed to decode or verify`

> data failed to decode or verify

## [`Parallel.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Parallel.h)

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Parallel.h#L17-L21)** · `template <class MakeWorker>`

> Runs work items [0, count) on `threads` threads (0 = hardware
> concurrency). `makeWorker` is called once per thread and returns a
> callable taking an item index, so each thread can own scratch state.
> `progress` is called on the calling thread about ten times a second and
> once at the end. Stops handing out items once `cancel` is set.

## [`Try.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Try.h)

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Try.h#L6-L7)** · `#define SC_TRY(expr)                                                                                         \`

> Propagates the error of a Result-returning expression from the enclosing
> function, which must itself return a Result.

## [`Version.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Version.cpp)

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Version.cpp#L11)** · `const int pugi = PUGIXML_VERSION; // e.g. 1150 for 1.15`

> e.g. 1150 for 1.15

## [`Version.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Version.h)

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/Version.h#L7)** · `struct LibraryVersions`

> Versions of the third-party libraries linked into the engine.
