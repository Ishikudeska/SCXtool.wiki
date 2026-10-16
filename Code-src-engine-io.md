# `src/engine/io`

File access for the engine. Two problems drive this folder: Windows path-length limits, and making sure the app never leaves a half-written file behind. Each file has a Windows implementation (Win32 API) and a POSIX one, selected with `#ifdef _WIN32`.

Source: [`src/engine/io`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/io)

Notes: [the comments that used to be in these files](Notes-src-engine-io), each linked to the line it described.

## `FileSystem.h` / `FileSystem.cpp`

Long-path-safe file operations and safe writes.

**Long paths (Windows)**

DataForge record paths run to about 170 characters before the cache folder is even added, which pushes full paths past Windows' 260-character `MAX_PATH`. Rather than requiring the machine-wide `LongPathsEnabled` policy, every Win32 call goes through `longPath(path)`, which returns the absolute, normalized, `\\?\`-prefixed form that Win32 accepts at any length. `std::filesystem`'s iterators still stop at `MAX_PATH`, so this file has its own:

- `forEachFile(root, visit)`: calls `visit` with the `/`-separated, UTF-8 path of every regular file under `root`, relative to it.
- `removeAll(path)`: deletes a tree; a missing path is fine.
- `createDirectories(dir)`: like `std::filesystem::create_directories`.
- `exists(path)`.
- `systemErrorMessage(code)`: Windows error codes as text, for `Error` messages.

**Safe writes: `OutputFile`**

`OutputFile::create(target, atomic = true)` opens a file for writing. With `atomic`, the bytes go to `<target>.part`, and only `commit()` moves it over the target (`MoveFileEx` with replace, or `rename` on POSIX). An `OutputFile` destroyed without `commit()` deletes its partial file.

This matters because unp4k skips files that already exist: a file truncated by a crash or a cancel would otherwise become permanent in the cache. `writeFile(target, bytes)` wraps the create-write-commit sequence for whole-buffer writes.

**Used by:** the DataForge exporter, the extractor, the ZIP writer, the patcher and the enhancement record store in `core`.

## `RandomAccessFile.h` / `RandomAccessFile.cpp`

A read-only file with positional reads: `readAt(offset, buffer)` names its own offset every time and fails if the file ends first. There is no shared file position, so one instance can be read by any number of threads at once. `p4k/Archive` keeps one open for the whole archive and decompresses entries in parallel through it.

On Windows the file is opened with `FILE_SHARE_READ` only, matching unp4k. If another process has `Data.p4k` open for writing (the RSI Launcher while it patches), `open()` fails with `Errc::Locked` instead of reading a half-written archive; the app turns that into "close the launcher and try again".
