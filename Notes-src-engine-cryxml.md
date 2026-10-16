# Notes: `src/engine/cryxml`

The comments that used to sit in the source files of `src/engine/cryxml`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/cryxml`](Code-src-engine-cryxml).

## `CryXml.cpp`

**[Line 58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.cpp#L58)** · above `bool isBlank(std::string_view latin1)`

**.NET's char.IsWhiteSpace over Latin-1.**

**[Line 101](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.cpp#L101)** · in `parse`, above `const std::size_t fixedLen = std::min<std::size_t>(7, data.size());`

ReadFString(7): up to 7 bytes, cut at the first NUL.

**[Lines 110–111](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.cpp#L110-L111)** · in `parse`, above `while (headerLength < data.size() && data[headerLength] != 0)`

ReadCString: through the next NUL. For the 6-character "CryXml" this over-reads into the header, as unforge does.

**[Lines 122–123](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.cpp#L122-L123)** · in `parse`, above `std::int32_t fileLength = 0;`

unforge's "BigEndian" read is really a plain little-endian read; it falls back to swapped order when the length field doesn't match.

**[Lines 163–164](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.cpp#L163-L164)** · in `parse`, above `struct Str`

The string table runs from its offset to the end of the file (the size field is ignored). Empty strings map to null.

## `CryXml.h`

**[Line 12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.h#L12)** · above `bool isCryXml(std::span<const std::uint8_t> data);`

True if `data` starts with a CryXmlB, CryXml or CRY3SDK header.

**[Lines 15–16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.h#L15-L16)** · above `bool isPlainXml(std::span<const std::uint8_t> data);`

True if `data` looks like text XML (optionally after a UTF-8 BOM and leading whitespace).

**[Lines 19–22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.h#L19-L22)** · above `Result<xml::XmlTree::NodeId> parse(std::span<const std::uint8_t> data, xml::XmlTree &tree);`

Parses CryEngine binary XML into `tree` (cleared first) and returns the root element. Ports unforge's CryXmlSerializer: the byte order is detected from the file-length field, attributes are read sequentially, and non-blank content becomes a CDATA section.

**[Lines 25–26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/cryxml/CryXml.h#L25-L26)** · above `Result<std::string> toXml(std::span<const std::uint8_t> data);`

CryXmlB converted to XML text in unforge's writer format. Plain XML input is returned unchanged.
