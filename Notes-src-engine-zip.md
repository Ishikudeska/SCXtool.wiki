# Notes: `src/engine/zip`

The comments that used to sit in the source files of `src/engine/zip`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/zip`](Code-src-engine-zip).

## `ZipWriter.cpp`

In `ZipWriter::finish`:

| Line | Code | Note |
|---|---|---|
| [139](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.cpp#L139) | `put16(dir, 0);` | extra |
| [140](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.cpp#L140) | `put16(dir, 0);` | comment |
| [141](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.cpp#L141) | `put16(dir, 0);` | disk |
| [142](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.cpp#L142) | `put16(dir, 0);` | internal attributes |
| [143](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.cpp#L143) | `put32(dir, 0);` | external attributes |

## `ZipWriter.h`

**[Lines 16–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.h#L16-L18)** · above `class ZipWriter`

Writes a plain (non-ZIP64) ZIP file, deflate or stored, with UTF-8 names. Used for loc-pack exports and settings backups; ZIPs are read back with p4k::Archive. The file only appears at `path` once finish() succeeds.

**[Lines 24–25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.h#L24-L25)** · in `class ZipWriter`, above `Result<void> add(std::string_view name, std::span<const std::uint8_t> data, int level = 9,`

`level` is a zlib level 1-9; 0 stores the data uncompressed. `modified` is written as the entry's DOS timestamp (local time).

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/zip/ZipWriter.h#L35)** · in `class ZipWriter`, above `Result<void> finish();`

Writes the central directory and moves the file into place.
