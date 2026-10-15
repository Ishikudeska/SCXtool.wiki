# `src/engine/io`

Notes moved out of the source files in `src/engine/io`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`FileSystem.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.cpp)

**[Line 83](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.cpp#L83-L84)** · `Result<void> walk(const std::wstring &dir, const std::string &relative,`

> Depth-first walk over `dir` (a \\?\ path). `relative` is the UTF-8 prefix
> for entries found in it.

**[Line 164](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.cpp#L164)** · `std::size_t pos = 4;`

> Skip the `\\?\C:\` or `\\?\UNC\server\share\` root, then create each level.

**[Line 167](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.cpp#L167)** · `pos = full.find(L'\\', 8); // end of server`

> end of server

**[Line 169](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.cpp#L169)** · `pos = full.find(L'\\', pos + 1); // end of share`

> end of share

**[Line 171](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.cpp#L171)** · `pos = full.find(L'\\', pos); // after drive`

> after drive

## [`FileSystem.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.h#L15-L17)** · `std::wstring longPath(const std::filesystem::path &path);`

> Absolute, normalized, `\\?\`-prefixed form of `path`, so Win32 calls accept
> it past MAX_PATH without the machine-wide LongPathsEnabled policy. DataForge
> record paths run to 170 characters before the cache root is added.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.h#L25-L27)** · `Result<void> forEachFile(const std::filesystem::path &root,`

> Calls `visit` with the '/'-separated path (UTF-8) of every regular file
> under `root`, relative to it. Long-path safe on Windows, where
> std::filesystem's iterators stop at MAX_PATH.

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.h#L31)** · `Result<void> removeAll(const std::filesystem::path &path);`

> Removes `path` and everything under it; long-path safe. Missing is fine.

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.h#L34)** · `Result<void> createDirectories(const std::filesystem::path &dir);`

> Like std::filesystem::create_directories, but long-path safe on Windows.

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/FileSystem.h#L37-L40)** · `class OutputFile`

> A file being written. With `atomic` the bytes go to "&lt;target&gt;.part" and only
> replace the target on commit(), so an interrupted write never leaves a
> truncated file behind (unp4k's skip-if-exists rule then made such files
> permanent). An uncommitted file is deleted on destruction.

## [`RandomAccessFile.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/RandomAccessFile.h)

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/RandomAccessFile.h#L11-L17)** · `class RandomAccessFile`

> Read-only file with positional reads. Every read names its own offset, so
> one instance can be shared by any number of threads.
>
> On Windows the file is opened with FILE_SHARE_READ only, matching unp4k: a
> process that has Data.p4k open for writing (the RSI Launcher while it
> patches) makes open() fail with Errc::Locked rather than letting us read a
> half-written archive.

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/io/RandomAccessFile.h#L34)** · `Result<void> readAt(std::uint64_t offset, std::span<std::uint8_t> buffer) const;`

> Fills `buffer` from `offset`. Fails if the file ends first.
