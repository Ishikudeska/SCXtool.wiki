# `src/engine/xml`

Notes moved out of the source files in `src/engine/xml`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`DotNetXmlWriter.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.cpp)

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.cpp#L59-L60)** · `void appendCData(std::string &out, std::string_view text)`

> NewLineHandling.Replace turns \r\n, \r and \n into CRLF inside CDATA, and
> "]]&gt;" has to be split across two sections.

**[Line 101](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.cpp#L101-L102)** · `bool mixed = depth == 0 ? false : parentMixed;`

> The root never inherits mixed content; deeper elements inherit their
> parent's state at the time they start.

**[Line 128](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.cpp#L128-L129)** · `std::optional<std::string> checkPart(std::string_view part)`

> XmlDocument.CheckName: every character must be an NCName character. It
> does not check the first character specially.

**[Line 170](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.cpp#L170-L171)** · `std::string_view prefix;`

> XmlNode.SplitName: a colon that is neither first nor last separates a
> prefix; otherwise the whole name is the local name.

## [`DotNetXmlWriter.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.h)

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.h#L11-L16)** · `void writeDotNet(const XmlTree &tree, XmlTree::NodeId root, std::string &out);`

> Serializes `root` the way .NET's XmlWriter does with unforge's settings:
> UTF-8 without BOM or declaration, two-space indent, CRLF line breaks,
> " /&gt;" for empty elements, and no newline at the end. In attribute values
> &amp; &lt; &gt; " are escaped, \t \n \r become &amp;#x9; &amp;#xA; &amp;#xD;, and other control
> characters become &amp;#xN;. After a CDATA section the rest of that element is
> written without indentation (.NET's "mixed content" rule).

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.h#L19-L22)** · `std::optional<std::string> dotNetNameError(std::string_view latin1);`

> The exception message System.Xml.XmlDocument throws when asked to create
> an element or attribute with this name, or nothing if the name is
> accepted. `latin1` holds one character per byte, as DataForge and CryXml
> store names.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/DotNetXmlWriter.h#L25)** · `void appendLatin1AsUtf8(std::string &out, std::string_view latin1);`

> Appends Latin-1 text (one character per byte) as UTF-8.

## [`XmlTree.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/XmlTree.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/XmlTree.h#L15-L20)** · `class XmlTree`

> Small arena DOM with System.Xml.XmlDocument's append semantics, so ports of
> .NET code that build XML node by node produce the same document.
>
> Nodes are created detached and appended later; a node that is never
> appended is simply never written. Strings are copied into the tree.
> string_views returned by accessors are invalidated by the next mutation.

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/XmlTree.h#L36-L37)** · `void appendAttribute(NodeId element, std::string_view name, std::string_view value);`

> XmlAttributeCollection.Append: an existing attribute with the same name
> is removed first, so the new one always ends up last.

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/XmlTree.h#L39)** · `void setAttribute(NodeId element, std::string_view name, std::string_view value);`

> XmlElement.SetAttribute: an existing value is replaced in place.

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/XmlTree.h#L61)** · `void copyTo(NodeId node, pugi::xml_node parent) const;`

> Copies `node` and its subtree under `parent` (e.g. a pugi::xml_document).

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/xml/XmlTree.h#L64-L65)** · `NodeId copyFrom(pugi::xml_node node);`

> Copies a pugixml element and its subtree into this tree (elements,
> attributes and CDATA/text content) and returns the new node, detached.
