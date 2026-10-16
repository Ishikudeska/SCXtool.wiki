# `tests/engine`

Unit tests for `src/engine`, label `unit engine`. They need no game files: the inputs are built in memory by the two builder headers.

Source: [`tests/engine`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tests/engine)

Notes: [the comments that used to be in these files](Notes-tests-engine), each linked to the line it described.

## Builders

**`P4kBuilder.h`** writes small P4K archives laid out the way CIG lays out `Data.p4k`, quirks included: ZIP64 everywhere, the fixed 206-byte central-directory extra field (with lengths that include their headers), AES-encrypted ZSTD entries, a "CIG" comment followed by zero padding, and a ZIP64 directory size that's 1,024 bytes too large. If `p4k::Archive` reads these, it reads the real thing.

**`DcbBuilder.h`** writes small DataForge databases (`.dcb`, version 8): structs with inheritance, properties of every type, arrays, pointers and references, and records with paths and GUIDs.

## Tests

| File | Tests |
|---|---|
| `tst_p4k.cpp` | Opening a CIG-style archive and decoding every entry; stored SHA-256 matching; case-insensitive `find`; ZSTD entries without the magic number; corrupt data reported as `Corrupt`; non-archives rejected; a file locked by another process reported as `Locked`; glob matching; parallel extraction; extraction with a transform; and a `ZipWriter` round trip read back by `Archive`. |
| `tst_dataforge.cpp` | Loading the tables; the last record winning per path; scalar attributes; structs, pointers and arrays; the clean mode that skips null array entries; reference cycles rendering empty; invalid names becoming .NET's error text; duplicate attribute names; exporting files; rejecting bad files. |
| `tst_cryxml.cpp` | Little-endian files, big-endian detected from the length field, plain XML passed through unchanged, garbage rejected, truncated tables failing. |
| `tst_xml.cpp` | The .NET writer's indentation and empty elements, attribute escaping, `appendAttribute` versus `setAttribute` order, mixed content after CDATA, copying to pugixml, and .NET's name errors. |
| `tst_dotnetformat.cpp` | Float, double and GUID formatting against values captured from .NET. |
| `tst_gamedata.cpp` | The .NET behaviours `game_data.json` depends on (number parsing, half-to-even rounding, whitespace trimming, culture ordering, introsort), the JSON writer's exact layout, and the extraction passes end to end over synthetic records. |
| `tst_treeindex.cpp` | Building a sorted tree, a file and a folder with the same name, cancelling. |
| `tst_crypto.cpp` | AES block and CBC test vectors (SHA-256 is checked through the archive tests). |
| `tst_version.cpp` | The linked library versions match the ones pinned in `cmake/Dependencies.cmake`. |
