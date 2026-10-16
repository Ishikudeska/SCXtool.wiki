# `src/engine`

The engine is the bottom layer: it reads Star Citizen's file formats (P4K archives, DataForge, CryXML) and writes the few formats the app produces (XML caches, `game_data.json`, ZIPs). It depends only on the C++ standard library, zstd, zlib and pugixml. **No Qt**, so it can be unit-tested and reused without an event loop. The `core` layer talks to it through `core/EnginePaths.h`.

The files directly in `src/engine` are the small shared pieces every engine module uses. The subfolders each cover one format: [`p4k`](Code-src-engine-p4k), [`forge`](Code-src-engine-forge), [`cryxml`](Code-src-engine-cryxml), [`gamedata`](Code-src-engine-gamedata), [`xml`](Code-src-engine-xml), [`crypto`](Code-src-engine-crypto), [`io`](Code-src-engine-io), [`zip`](Code-src-engine-zip).

Source: [`src/engine`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine)

Notes: [the comments that used to be in these files](Notes-src-engine), each linked to the line it described.

## `Error.h`

How the engine reports failure. Nothing in the engine throws; a function that can fail returns `engine::Result<T>`, an alias for `std::expected<T, engine::Error>`.

- `Errc` says what kind of failure it was: `Io`, `NotFound`, `Locked` (another process has the file open for writing, typically the RSI Launcher while it patches `Data.p4k`), `Format` (not the expected format), `Unsupported` (valid data using a feature the engine doesn't implement), `Corrupt` (failed to decode or verify), `Cancelled`.
- `Error` pairs that code with a human-readable message, which the app shows or logs as-is.
- `fail(code, message)` builds the `std::unexpected` to return.

Callers in `core` switch on `Errc` when they need to react differently, for example telling the user to close the launcher on `Locked`.

## `Try.h`

`SC_TRY(expr)`: evaluates a `Result`-returning expression and, if it failed, returns its error from the enclosing function (which must also return a `Result`). It's the engine's equivalent of `?` in Rust and keeps the many read-then-check sequences in the format code short.

## `Parallel.h`

`parallelFor(count, threads, makeWorker, progress, cancel)`: the one work-splitting loop the engine uses, for exporting thousands of DataForge records or extracting archive entries.

- Items `0 .. count-1` are handed out one at a time from an atomic counter, so fast and slow items balance across threads automatically.
- `makeWorker` is called once **per thread** and returns the function that processes an item. That lets each thread own scratch state (a decompression buffer, an XML document) without locking.
- `threads = 0` means one per hardware thread, never more threads than items.
- `progress(done, total)` runs on the **calling** thread about ten times a second and once at the end, so a caller can update a progress bar without synchronization.
- Setting `*cancel` stops new items from being handed out; items already running finish.

Used by `forge/Exporter`, `p4k/Extractor`, the engine parity test and `scxtool`.

## `Version.h` / `Version.cpp`

`libraryVersions()` reports the versions of zstd, zlib and pugixml actually linked in, read from each library's own version macros. The app shows them in its build description (About page and log header); `tst_version` checks they match `cmake/Dependencies.cmake`.
