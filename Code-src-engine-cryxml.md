# `src/engine/cryxml`

Notes moved out of the source files in `src/engine/cryxml`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CryXml.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.cpp)

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.cpp#L58)** · `bool isBlank(std::string_view latin1)`

> .NET's char.IsWhiteSpace over Latin-1.

**[Line 101](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.cpp#L101)** · `const std::size_t fixedLen = std::min<std::size_t>(7, data.size());`

> ReadFString(7): up to 7 bytes, cut at the first NUL.

**[Line 110](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.cpp#L110-L111)** · `while (headerLength < data.size() && data[headerLength] != 0)`

> ReadCString: through the next NUL. For the 6-character "CryXml"
> this over-reads into the header, as unforge does.

**[Line 122](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.cpp#L122-L123)** · `std::int32_t fileLength = 0;`

> unforge's "BigEndian" read is really a plain little-endian read; it
> falls back to swapped order when the length field doesn't match.

**[Line 163](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.cpp#L163-L164)** · `struct Str`

> The string table runs from its offset to the end of the file (the
> size field is ignored). Empty strings map to null.

## [`CryXml.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.h#L12)** · `bool isCryXml(std::span<const std::uint8_t> data);`

> True if `data` starts with a CryXmlB, CryXml or CRY3SDK header.

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.h#L15-L16)** · `bool isPlainXml(std::span<const std::uint8_t> data);`

> True if `data` looks like text XML (optionally after a UTF-8 BOM and
> leading whitespace).

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.h#L19-L22)** · `Result<xml::XmlTree::NodeId> parse(std::span<const std::uint8_t> data, xml::XmlTree &tree);`

> Parses CryEngine binary XML into `tree` (cleared first) and returns the
> root element. Ports unforge's CryXmlSerializer: the byte order is detected
> from the file-length field, attributes are read sequentially, and
> non-blank content becomes a CDATA section.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/cryxml/CryXml.h#L25-L26)** · `Result<std::string> toXml(std::span<const std::uint8_t> data);`

> CryXmlB converted to XML text in unforge's writer format. Plain XML input
> is returned unchanged.
