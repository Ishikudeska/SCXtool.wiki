# Notes: `src/engine`

The comments that used to sit in the source files of `src/engine`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine`](Code-src-engine).

## `CMakeLists.txt`

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/CMakeLists.txt#L1-L2)** · above `add_library(scengine STATIC`

Format library: P4K archives, DataForge, CryXML, game-data export. Deliberately Qt-free so it can be tested and reused without an event loop.

## `Error.h`

In `enum class Errc`:

| Line | Code | Note |
|---|---|---|
| [10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Error.h#L10) | `Io,` | a read or write failed |
| [11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Error.h#L11) | `NotFound,` | file or archive entry missing |
| [12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Error.h#L12) | `Locked,` | file held open by another process (e.g. the RSI Launcher patching Data.p4k) |
| [13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Error.h#L13) | `Format,` | not the format we expected |
| [14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Error.h#L14) | `Unsupported,` | valid data using a feature we don't implement |
| [15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Error.h#L15) | `Corrupt,` | data failed to decode or verify |

## `Parallel.h`

**[Lines 17–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Parallel.h#L17-L21)** · above `template <class MakeWorker>`

Runs work items \[0, count) on `threads` threads (0 = hardware concurrency). `makeWorker` is called once per thread and returns a callable taking an item index, so each thread can own scratch state. `progress` is called on the calling thread about ten times a second and once at the end. Stops handing out items once `cancel` is set.

## `Try.h`

**[Lines 6–7](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Try.h#L6-L7)** · above `#define SC_TRY(expr) \`

Propagates the error of a Result-returning expression from the enclosing function, which must itself return a Result.

## `Version.cpp`

**[Line 11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Version.cpp#L11)** · in `libraryVersions`, on `const int pugi = PUGIXML_VERSION;`

e.g. 1150 for 1.15

## `Version.h`

**[Line 7](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/Version.h#L7)** · above `struct LibraryVersions`

Versions of the third-party libraries linked into the engine.
