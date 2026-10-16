# Notes: `src/engine/xml`

The comments that used to sit in the source files of `src/engine/xml`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/xml`](Code-src-engine-xml).

## `DotNetXmlWriter.cpp`

**[Lines 59–60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/DotNetXmlWriter.cpp#L59-L60)** · above `void appendCData(std::string &out, std::string_view text)`

NewLineHandling.Replace turns \\r\\n, \\r and \\n into CRLF inside CDATA, and "\]\]>" has to be split across two sections.

**[Lines 101–102](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/DotNetXmlWriter.cpp#L101-L102)** · in `writeElement`, above `bool mixed = depth == 0 ? false : parentMixed;`

The root never inherits mixed content; deeper elements inherit their parent's state at the time they start.

**[Lines 128–129](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/DotNetXmlWriter.cpp#L128-L129)** · above `std::optional<std::string> checkPart(std::string_view part)`

XmlDocument.CheckName: every character must be an NCName character. It does not check the first character specially.

**[Lines 170–171](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/DotNetXmlWriter.cpp#L170-L171)** · in `dotNetNameError`, above `std::string_view prefix;`

XmlNode.SplitName: a colon that is neither first nor last separates a prefix; otherwise the whole name is the local name.

## `DotNetXmlWriter.h`

**[Lines 11–16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/DotNetXmlWriter.h#L11-L16)** · above `void writeDotNet(const XmlTree &tree, XmlTree::NodeId root, std::string &out);`

Serializes `root` the way .NET's XmlWriter does with unforge's settings: UTF-8 without BOM or declaration, two-space indent, CRLF line breaks, " />" for empty elements, and no newline at the end. In attribute values &amp; &lt; > " are escaped, \\t \\n \\r become &amp;#x9; &amp;#xA; &amp;#xD;, and other control characters become &amp;#xN;. After a CDATA section the rest of that element is written without indentation (.NET's "mixed content" rule).

**[Lines 19–22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/DotNetXmlWriter.h#L19-L22)** · above `std::optional<std::string> dotNetNameError(std::string_view latin1);`

The exception message System.Xml.XmlDocument throws when asked to create an element or attribute with this name, or nothing if the name is accepted. `latin1` holds one character per byte, as DataForge and CryXml store names.

**[Line 25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/DotNetXmlWriter.h#L25)** · above `void appendLatin1AsUtf8(std::string &out, std::string_view latin1);`

Appends Latin-1 text (one character per byte) as UTF-8.

## `XmlTree.h`

**[Lines 15–20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/XmlTree.h#L15-L20)** · above `class XmlTree`

Small arena DOM with System.Xml.XmlDocument's append semantics, so ports of

**.NET code that build XML node by node produce the same document.**

Nodes are created detached and appended later; a node that is never appended is simply never written. Strings are copied into the tree. string\_views returned by accessors are invalidated by the next mutation.

**[Lines 36–37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/XmlTree.h#L36-L37)** · in `class XmlTree`, above `void appendAttribute(NodeId element, std::string_view name, std::string_view value);`

XmlAttributeCollection.Append: an existing attribute with the same name is removed first, so the new one always ends up last.

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/XmlTree.h#L39)** · in `class XmlTree`, above `void setAttribute(NodeId element, std::string_view name, std::string_view value);`

XmlElement.SetAttribute: an existing value is replaced in place.

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/XmlTree.h#L61)** · in `class XmlTree`, above `void copyTo(NodeId node, pugi::xml_node parent) const;`

Copies `node` and its subtree under `parent` (e.g. a pugi::xml\_document).

**[Lines 64–65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/xml/XmlTree.h#L64-L65)** · in `class XmlTree`, above `NodeId copyFrom(pugi::xml_node node);`

Copies a pugixml element and its subtree into this tree (elements, attributes and CDATA/text content) and returns the new node, detached.
