# `src/engine/xml`

Building and writing XML exactly as the .NET tools did. The DataForge cache, CryXML conversions and `game_data.json`'s inputs were all produced by .NET programs (unforge, sc.gamedata). To match their output byte for byte, the engine needs .NET's DOM semantics and .NET's serializer, which is what this folder provides. For *reading* and querying XML, the code uses pugixml directly.

Source: [`src/engine/xml`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/xml)

Notes: [the comments that used to be in these files](Notes-src-engine-xml), each linked to the line it described.

## `XmlTree.h` / `XmlTree.cpp`

A small DOM that behaves like .NET's `System.Xml.XmlDocument`, so ported code that builds XML node by node produces the same document.

- Storage is an arena: nodes, attributes and one string pool in flat vectors, referred to by 32-bit ids. That makes building millions of nodes (a full DataForge export) fast and cheap.
- Nodes are elements or CDATA sections. They're created **detached** (`createElement`, `createCData`) and attached with `appendChild`; a node that is never appended is never written, matching .NET.
- Two ways to add an attribute, mirroring .NET's two APIs:
  - `appendAttribute` is `XmlAttributeCollection.Append`: an existing attribute with the same name is removed first, so the new one ends up **last**.
  - `setAttribute` is `XmlElement.SetAttribute`: an existing value is replaced **in place**.

  Attribute order shows up in the output, so the port uses whichever the original used.
- `copyFrom(pugi::xml_node)` and `copyTo(node, pugi::xml_node)` convert to and from pugixml, for code that reads with pugixml and writes with this tree.

`string_view`s returned by accessors point into the pool and are invalidated by the next change to the tree.

## `DotNetXmlWriter.h` / `DotNetXmlWriter.cpp`

`writeDotNet(tree, root, out)` serializes a tree the way .NET's `XmlWriter` does with unforge's settings:

- UTF-8 without a BOM or an XML declaration; two-space indent; CRLF line breaks; no newline at the end.
- Empty elements as `<name />`, with the space.
- In attribute values, `& < > "` are escaped; tab, line feed and carriage return become `&#x9;`, `&#xA;`, `&#xD;`; other control characters become `&#xN;`.
- After a CDATA section, the rest of that element is written without indentation (.NET's "mixed content" rule).

Also here:

- `dotNetNameError(name)` returns the exact exception message `XmlDocument` throws for an invalid element or attribute name. unforge wrote those messages into the cache instead of the element, so the port must produce the same text.
- `appendLatin1AsUtf8(out, text)`: DataForge and CryXML store names as one byte per character (Latin-1); this converts them to UTF-8 as .NET did.

**Used by:** `forge/RecordBuilder` and `forge/Exporter` (the DataForge cache), `cryxml` (text conversion), `gamedata`, `core/pipeline/Patcher` (writing patched files back in the same format), and the P4K Explorer's preview.
