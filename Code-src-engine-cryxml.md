# `src/engine/cryxml`

CryEngine stores many XML files in `Data.p4k` in a binary form ("CryXmlB"). This folder turns them back into text XML.

Source: [`src/engine/cryxml`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/cryxml)

Notes: [the comments that used to be in these files](Notes-src-engine-cryxml), each linked to the line it described.

## `CryXml.h` / `CryXml.cpp`

A port of unforge's `CryXmlSerializer`, so its output matches what unforge writes byte for byte.

**Detecting the format**

- `isCryXml(data)`: true when the bytes start with one of the binary headers: `CryXmlB`, `CryXml` or `CRY3SDK`.
- `isPlainXml(data)`: true when the bytes already look like text XML (optionally after a UTF-8 BOM and whitespace).

**Converting**

- `parse(data, tree)` reads the binary format into an `xml::XmlTree` and returns the root element. The format is a header followed by a node table (28 bytes per node), an attribute table (8 bytes per attribute: two string offsets), a child-index table and a string table.
- `toXml(data)` converts to text in unforge's writer format (via `xml/DotNetXmlWriter`). Text XML passed in is returned unchanged, so callers don't need to check first.

**Quirks reproduced on purpose**

These match unforge rather than "correct" behaviour, because the cache must be byte-identical:

- The magic is read as up to 7 bytes cut at the first NUL. For the 6-character `CryXml` magic, the header is then read through the *next* NUL, which over-reads into the header exactly as unforge does.
- Byte order: unforge's "big-endian" read is really a little-endian read. If the file-length field doesn't match the real size, the reader switches to swapped byte order.
- Element text that isn't blank becomes a CDATA section.

**Used by:** `core/pipeline/Extraction` (converting entries while extracting), the P4K Explorer's preview (`app/ExplorerController`), and `scxtool cryxml` / `cryxml-check`. A truncated or unknown file returns `Errc::Format` with unforge's own messages ("Unknown File Format").
