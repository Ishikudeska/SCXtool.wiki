# Notes: `src/engine/io`

The comments that used to sit in the source files of `src/engine/io`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/io`](Code-src-engine-io).

## `FileSystem.cpp`

**[Lines 83–84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.cpp#L83-L84)** · above `Result<void> walk(const std::wstring &dir, const std::string &relative,`

Depth-first walk over `dir` (a \\\\?\\ path). `relative` is the UTF-8 prefix for entries found in it.

**[Line 164](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.cpp#L164)** · in `createDirectories`, above `std::size_t pos = 4;`

Skip the `\\?\C:\` or `\\?\UNC\server\share\` root, then create each level.

**[Line 167](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.cpp#L167)** · in `createDirectories`, on `pos = full.find(L'\\', 8);`

end of server

**[Line 169](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.cpp#L169)** · in `createDirectories`, on `pos = full.find(L'\\', pos + 1);`

end of share

**[Line 171](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.cpp#L171)** · in `createDirectories`, on `pos = full.find(L'\\', pos);`

after drive

## `FileSystem.h`

**[Lines 15–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.h#L15-L17)** · above `std::wstring longPath(const std::filesystem::path &path);`

Absolute, normalized, `\\?\`-prefixed form of `path`, so Win32 calls accept it past MAX\_PATH without the machine-wide LongPathsEnabled policy. DataForge record paths run to 170 characters before the cache root is added.

**[Lines 25–27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.h#L25-L27)** · above `Result<void> forEachFile(const std::filesystem::path &root,`

Calls `visit` with the '/'-separated path (UTF-8) of every regular file under `root`, relative to it. Long-path safe on Windows, where std::filesystem's iterators stop at MAX\_PATH.

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.h#L31)** · above `Result<void> removeAll(const std::filesystem::path &path);`

Removes `path` and everything under it; long-path safe. Missing is fine.

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.h#L34)** · above `Result<void> createDirectories(const std::filesystem::path &dir);`

Like std::filesystem::create\_directories, but long-path safe on Windows.

**[Lines 37–40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/FileSystem.h#L37-L40)** · above `class OutputFile`

A file being written. With `atomic` the bytes go to "&lt;target>.part" and only replace the target on commit(), so an interrupted write never leaves a truncated file behind (unp4k's skip-if-exists rule then made such files permanent). An uncommitted file is deleted on destruction.

## `RandomAccessFile.h`

**[Lines 11–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/RandomAccessFile.h#L11-L17)** · above `class RandomAccessFile`

Read-only file with positional reads. Every read names its own offset, so one instance can be shared by any number of threads.

On Windows the file is opened with FILE\_SHARE\_READ only, matching unp4k: a process that has Data.p4k open for writing (the RSI Launcher while it patches) makes open() fail with Errc::Locked rather than letting us read a half-written archive.

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/io/RandomAccessFile.h#L34)** · in `class RandomAccessFile`, above `Result<void> readAt(std::uint64_t offset, std::span<std::uint8_t> buffer) const;`

Fills `buffer` from `offset`. Fails if the file ends first.
