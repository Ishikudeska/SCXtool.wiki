# Notes: `src/engine/forge`

The comments that used to sit in the source files of `src/engine/forge`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/forge`](Code-src-engine-forge).

## `DataForge.cpp`

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L14)** · above `constexpr std::uint64_t kPoolEntrySize[] = {`

Entry sizes of the value pools, in Pool order.

| Line | Code | Note |
|---|---|---|
| [16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L16) | `1,` | Int8 |
| [17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L17) | `2,` | Int16 |
| [18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L18) | `4,` | Int32 |
| [19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L19) | `8,` | Int64 |
| [20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L20) | `1,` | UInt8 |
| [21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L21) | `2,` | UInt16 |
| [22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L22) | `4,` | UInt32 |
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L23) | `8,` | UInt64 |
| [24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L24) | `1,` | Boolean |
| [25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L25) | `4,` | Single |
| [26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L26) | `8,` | Double |
| [27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L27) | `16,` | Guid |
| [28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L28) | `4,` | String |
| [29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L29) | `4,` | Locale |
| [30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L30) | `4,` | Enum |
| [31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L31) | `8,` | StrongPointer |
| [32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L32) | `8,` | WeakPointer |
| [33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L33) | `20,` | Reference |
| [34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L34) | `4,` | EnumOption |

**[Line 141](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L141)** · in `DataForge::load`, above `std::int64_t counts[24];`

Header: u16, u16, i32 version, 4 x u16, then 24 i32 counts.

**[Line 183](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L183)** · in `DataForge::load`, on `pos += std::uint64_t(counts[cEnum]) * 8;`

enum definitions: not needed for export

**[Line 189](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L189)** · in `DataForge::load`, above `const int poolCountIndex[] = {cI8, cI16, cI32, cI64, cU8, cU16, cU32,`

Pools are stored in a different order from the header's counts.

**[Lines 239–241](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L239-L241)** · in `DataForge::load`, above `if (df.mappings_.size() > df.structs_.size())`

Instance data: struct i's instances follow those of every earlier mapping. unforge keys this by the mapping's struct index but takes the record size from the struct at the mapping's own position.

**[Line 255](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L255)** · in `DataForge::load`, above `df.structNames_.resize(df.structs_.size());`

Names.

**[Line 271](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L271)** · in `DataForge::load`, above `df.structProperties_.resize(df.structs_.size());`

Flattened property lists: the root ancestor's properties first.

**[Line 295](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.cpp#L295)** · in `DataForge::load`, above `df.byPath_.reserve(df.records_.size());`

Path and GUID maps, last record wins.

## `DataForge.h`

**[Line 38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L38)** · above `std::string dataTypeName(std::uint16_t type);`

unforge's EDataType name ("varStrongPointer"), or the number if unknown.

**[Line 62](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L62)** · in `struct PropertyDef`, on `std::uint16_t index = 0;`

struct index for Class properties

**[Line 78](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L78)** · in `struct RecordDef`, on `std::uint32_t teamOffset = 0;`

version 8+

**[Line 85](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L85)** · above `enum class Pool : std::uint8_t {`

Value pools, in file order.

**[Lines 114–116](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L114-L116)** · above `class DataForge`

A DataForge database (Game2.dcb), held in memory and read in place. Ports unforge's DataForge: non-legacy files, version 5 and later (LIVE is version 8). Immutable after load, so it can be shared across threads.

**[Lines 130–131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L130-L131)** · in `class DataForge`, above `std::optional<std::string_view> text(std::uint64_t offset) const;`

Latin-1 C-strings from the text and blob tables. Empty optional when the offset is past the table, where unforge throws.

**[Lines 136–137](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L136-L137)** · in `class DataForge`, above `const std::string &structName(std::uint32_t index) const { return structNames_[index]; }`

Struct and property names, converted to UTF-8 at load, and whether System.Xml accepts them as element/attribute names.

In `class DataForge`:

| Line | Code | Note |
|---|---|---|
| [143](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L143) | `std::string_view recordName(std::uint32_t index) const;` | Latin-1 |
| [144](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L144) | `std::string_view recordFileName(std::uint32_t index) const;` | Latin-1, e.g. libs/foundry/records/... |
| [145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L145) | `std::string_view recordTeam(std::uint32_t index) const;` | Latin-1 |

**[Line 147](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L147)** · in `class DataForge`, above `const std::vector<std::uint32_t> &structProperties(std::uint32_t structIndex) const`

Properties of a struct including inherited ones, root ancestor first.

**[Lines 153–154](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L153-L154)** · in `class DataForge`, above `std::optional<std::uint64_t> instanceOffset(std::uint32_t structIndex, std::uint32_t variant) const;`

Offset into bytes() of instance `variant` of a struct, or nothing if the struct has no data mapping.

**[Line 158](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L158)** · in `class DataForge`, above `const std::uint8_t *poolEntry(Pool pool, std::uint64_t index) const;`

Pointer to entry `index` of a value pool, or nullptr if out of range.

**[Line 161](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L161)** · in `class DataForge`, above `std::optional<std::uint32_t> recordByPath(std::string_view path) const;`

unforge's maps: the last record with a given path or GUID wins.

**[Lines 165–166](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L165-L166)** · in `class DataForge`, above `const std::vector<std::uint32_t> &fileRecords() const { return fileRecords_; }`

The record unforge writes for each distinct file path, in order of the path's first appearance.

**[Line 186](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DataForge.h#L186)** · in `class DataForge`, on `std::vector<std::int64_t> structDataOffsets_;`

relative to dataOffset\_, -1 if unmapped

## `DotNetFormat.cpp`

**[Lines 13–14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DotNetFormat.cpp#L13-L14)** · above `void layoutGeneral(std::string &out, const char *scientific, std::size_t length, bool negative,`

Lays out shortest round-trip digits the way .NET's FormatGeneral does. `scientific` is std::to\_chars output such as "1.093429e+09" or "5e-01".

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DotNetFormat.cpp#L29)** · in `layoutGeneral`, on `++p;`

'e'

**[Line 38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DotNetFormat.cpp#L38)** · in `layoutGeneral`, above `const int scale = exponent + 1;`

**.NET's Number.Scale: value = 0.d1d2d3... x 10^scale.**

**[Line 127](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DotNetFormat.cpp#L127)** · in `appendGuid`, above `hex(b[7]);`

a = int32 at \[4..7\], b = int16 at \[2..3\], c = int16 at \[0..1\], all little-endian.

## `DotNetFormat.h`

**[Lines 8–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DotNetFormat.h#L8-L15)** · above `void appendSingle(std::string &out, float value);`

Text that .NET Core 3.0+ produces for `$"{value}"` under the invariant culture. unforge formats every number this way, and the DataForge cache has to match it byte for byte.

Floating point uses the shortest round-trip digits, laid out by Number.FormatGeneral: plain decimal unless the decimal exponent exceeds max(digits, 9 for float / 17 for double) or the value is below 1e-4, in which case it is d.dddE+XX. So 161410900, 1.093429E+09, 1E-05, -0.

**[Lines 22–23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/DotNetFormat.h#L22-L23)** · above `void appendGuid(std::string &out, const std::uint8_t *bytes);`

System.Guid in "D" format, lowercase, from DataForge's on-disk byte order: bytes \[0..1\] are c, \[2..3\] b, \[4..7\] a, \[8..15\] k..d (reversed).

## `Exporter.cpp`

**[Line 38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.cpp#L38)** · in `exportRecords`, on `std::mutex mutex;`

guards stats.failures and createdDirs

**[Line 58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.cpp#L58)** · in `exportRecords`, on `return io::writeFile(path, xml, false);`

`/*atomic=*/` labelled the argument after it.

## `Exporter.h`

**[Lines 20–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.h#L20-L21)** · in `struct ExportOptions`, above `std::function<bool(std::string_view path)> include;`

Which record paths to write (e.g. "libs/foundry/records/entities/..."); all when empty.

**[Line 23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.h#L23)** · in `struct ExportOptions`, on `unsigned threads = 0;`

0 = hardware concurrency

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.h#L24)** · in `struct ExportOptions`, above `std::function<void(std::size_t done, std::size_t total)> progress;`

Called on the calling thread, roughly ten times a second.

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.h#L32)** · in `struct ExportStats`, on `std::size_t skipped = 0;`

rendered empty; unforge writes nothing for these

**[Lines 37–38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.h#L37-L38)** · above `std::vector<std::uint32_t> selectRecords(const DataForge &forge,`

The records unforge's Save() writes (one per distinct path, last record wins), filtered by `include`.

**[Lines 42–44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.h#L42-L44)** · above `Result<ExportStats> exportRecords(const DataForge &forge, const std::filesystem::path &outRoot,`

Writes each selected record to &lt;outRoot>/&lt;record path> in parallel, in unforge's exact format. Files are written in place: point outRoot at a staging folder and swap it in afterwards.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/Exporter.h#L48)** · above `std::filesystem::path recordOutputPath(const std::filesystem::path &outRoot, std::string_view recordPath);`

"libs/foundry/records/a/b.xml" -> outRoot/libs/foundry/records/a/b.xml

## `RecordBuilder.cpp`

Sections: Primitive reads · Node creation (XmlDocument validates names) · Records · Structs · Values · Arrays

**[Lines 18–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L18-L19)** · above `struct DotNetException`

A .NET exception in flight. unforge catches these at three levels and writes either ToString() (type, message, stack) or just the message.

**[Lines 37–41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L37-L41)** · above `constexpr const char *kArrayFrame = " at unforge.DataForgeStructDefinition.ReadArrayValueAsXml(XmlNode "`

The stack .NET reports for a bad index inside ReadArrayValueAsXml. It is the only exception the LIVE data raises (a null pointer inside an array), so this text is what lands in the cache. In 69 of \~27k cases the JIT had not yet inlined ReadDataMappingAtIndex and an extra frame appears; that is nondeterministic, so the single-frame form is the one reproduced.

**[Line 88](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L88)** · above `std::string pointerText(const std::string &structName, std::uint16_t variant)`

"{StructName}\[{variant:X4}\]", what unforge writes for weak pointers.

### Primitive reads

**[Line 146](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L146)** · in `RecordBuilder::textAt`, above `throwIndexOutOfRange(`

ReadTextAtOffset's own message; its stack can't be reproduced.

### Node creation (XmlDocument validates names)

**[Lines 180–181](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L180-L181)** · above `NodeId RecordBuilder::withValue(NodeId element, std::string_view value)`

Extensions.CreateElementWithValue: adds value="..." and returns null when the value is empty.

**[Lines 188–190](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L188-L190)** · above `RecordBuilder::Child RecordBuilder::appendPropertyAttribute(NodeId target, std::uint32_t property,`

Extensions.CreateAttributeWithValue, appended straight to its parent: the

**.NET code appends each attribute as soon as it is produced, so this is the**

same order.

### Records

**[Line 204](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L204)** · above `NodeId RecordBuilder::readRecordAtIndex(std::uint32_t index)`

DataForge.ReadRecordAtIndexAsXml

**[Line 224](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L224)** · above `NodeId RecordBuilder::recordAsXml(std::uint32_t index)`

DataForgeRecordDefinition.ReadAsXml

### Structs

**[Line 260](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L260)** · above `NodeId RecordBuilder::readStructAtIndex(NodeId node, std::uint32_t structIndex, std::uint32_t variant)`

DataForge.ReadStructAtIndexAsXml

**[Line 293](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L293)** · above `NodeId RecordBuilder::readStructAs(NodeId node, std::uint32_t structIndex)`

DataForge.ReadStructAsXml

**[Lines 307–308](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L307-L308)** · above `template <class Consume>`

DataForgeStructDefinition.ReadAsXml, a lazy generator in C#: `consume` sees each child as it is produced and can stop the walk.

**[Line 321](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L321)** · in `RecordBuilder::structChildren`, on `continue;`

skips the node count, as the C# `continue` does

### Values

**[Line 333](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L333)** · above `RecordBuilder::Child RecordBuilder::readValue(NodeId target, std::uint32_t property)`

DataForgeStructDefinition.ReadValueAsXml

**[Line 417](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L417)** · in `RecordBuilder::readValue`, on `scratch_ = std::to_string(*take(1));`

the raw byte, not normalized

### Arrays

**[Line 472](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L472)** · above `void RecordBuilder::readArray(NodeId array, std::uint32_t property)`

DataForgeStructDefinition.ReadArrayAsXml (and the append loop around it)

**[Line 478](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L478)** · in `RecordBuilder::readArray`, above `for (std::uint32_t i = 0; i < count; ++i) {`

The C# loop counter is a UInt16, so the offset passed on wraps like it would.

**[Line 488](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L488)** · above `NodeId RecordBuilder::readArrayValue(std::uint32_t property, std::uint32_t first, std::uint16_t offset)`

DataForgeStructDefinition.ReadArrayValueAsXml

**[Line 492](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L492)** · in `RecordBuilder::readArrayValue`, on `const std::uint32_t index = first + offset;`

UInt32 arithmetic, as in C#

**[Lines 560–561](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.cpp#L560-L561)** · in `RecordBuilder::readArrayValue`, above `if (structIndex >= forge_.mappings().size() ||`

DataMapping.Name: the name of the mapping's struct. A null pointer (0xFFFFFFFF) fails right here in unforge.

## `RecordBuilder.h`

In `struct BuildOptions`:

| Line | Code | Note |
|---|---|---|
| [15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.h#L15) | `int maxPointerDepth = 100;` | unforge's MaxPointerDepth |
| [16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.h#L16) | `int maxReferenceDepth = 1;` | unforge's MaxReferenceDepth: references stay GUID strings |
| [17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.h#L17) | `int maxNodes = 10000;` | children per struct and elements per array |

**[Lines 18–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.h#L18-L21)** · in `struct BuildOptions`, above `bool nullArrayErrors = true;`

The unforge build Smart Citizen bundles throws on null pointers inside arrays and writes the .NET exception text as an element. On (default) reproduces that, so the cache matches it byte for byte. Off skips null entries, as upstream unp4k does since.

**[Lines 25–28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.h#L25-L28)** · above `class RecordBuilder`

Turns one DataForge record into an XML tree the way unforge's ReadRecordByPathAsXml does: property order, pruning of empty nodes, pointer and reference handling, depth limits and error text. Not thread-safe; use one builder per thread over a shared DataForge.

**[Lines 34–36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.h#L34-L36)** · in `class RecordBuilder`, above `xml::XmlTree::NodeId build(std::uint32_t index, xml::XmlTree &tree);`

Builds record `index` into `tree` (cleared first). Returns the root element, or XmlTree::kNone when the record renders empty and unforge would skip it.

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/forge/RecordBuilder.h#L87)** · above `bool writeRecordXml(RecordBuilder &builder, xml::XmlTree &tree, std::uint32_t index, std::string &out);`

The bytes unforge writes for record `index`, or false if it skips it.
