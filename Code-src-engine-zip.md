# `src/engine/zip`

Notes moved out of the source files in `src/engine/zip`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`ZipWriter.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.cpp)

**[Line 139](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.cpp#L139)** · `put16(dir, 0); // extra`

> extra

**[Line 140](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.cpp#L140)** · `put16(dir, 0); // comment`

> comment

**[Line 141](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.cpp#L141)** · `put16(dir, 0); // disk`

> disk

**[Line 142](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.cpp#L142)** · `put16(dir, 0); // internal attributes`

> internal attributes

**[Line 143](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.cpp#L143)** · `put32(dir, 0); // external attributes`

> external attributes

## [`ZipWriter.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.h)

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.h#L16-L18)** · `class ZipWriter`

> Writes a plain (non-ZIP64) ZIP file, deflate or stored, with UTF-8 names.
> Used for loc-pack exports and settings backups; ZIPs are read back with
> p4k::Archive. The file only appears at `path` once finish() succeeds.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.h#L24-L25)** · `Result<void> add(std::string_view name, std::span<const std::uint8_t> data, int level = 9,`

> `level` is a zlib level 1-9; 0 stores the data uncompressed.
> `modified` is written as the entry's DOS timestamp (local time).

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/zip/ZipWriter.h#L35)** · `Result<void> finish();`

> Writes the central directory and moves the file into place.
