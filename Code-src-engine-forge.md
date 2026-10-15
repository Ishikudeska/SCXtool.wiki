# `src/engine/forge`

Notes moved out of the source files in `src/engine/forge`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`DataForge.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L14)** · `constexpr std::uint64_t kPoolEntrySize[] = {`

> Entry sizes of the value pools, in Pool order.

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L16)** · `1,  // Int8`

> Int8

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L17)** · `2,  // Int16`

> Int16

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L18)** · `4,  // Int32`

> Int32

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L19)** · `8,  // Int64`

> Int64

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L20)** · `1,  // UInt8`

> UInt8

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L21)** · `2,  // UInt16`

> UInt16

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L22)** · `4,  // UInt32`

> UInt32

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L23)** · `8,  // UInt64`

> UInt64

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L24)** · `1,  // Boolean`

> Boolean

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L25)** · `4,  // Single`

> Single

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L26)** · `8,  // Double`

> Double

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L27)** · `16, // Guid`

> Guid

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L28)** · `4,  // String`

> String

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L29)** · `4,  // Locale`

> Locale

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L30)** · `4,  // Enum`

> Enum

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L31)** · `8,  // StrongPointer`

> StrongPointer

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L32)** · `8,  // WeakPointer`

> WeakPointer

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L33)** · `20, // Reference`

> Reference

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L34)** · `4,  // EnumOption`

> EnumOption

**[Line 141](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L141)** · `std::int64_t counts[24];`

> Header: u16, u16, i32 version, 4 x u16, then 24 i32 counts.

**[Line 183](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L183)** · `pos += std::uint64_t(counts[cEnum]) * 8; // enum definitions: not needed for export`

> enum definitions: not needed for export

**[Line 189](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L189)** · `const int poolCountIndex[] = {cI8,        cI16,    cI32,    cI64,       cU8,        cU16,    cU32,`

> Pools are stored in a different order from the header's counts.

**[Line 239](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L239-L241)** · `if (df.mappings_.size() > df.structs_.size())`

> Instance data: struct i's instances follow those of every earlier
> mapping. unforge keys this by the mapping's struct index but takes the
> record size from the struct at the mapping's own position.

**[Line 255](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L255)** · `df.structNames_.resize(df.structs_.size());`

> Names.

**[Line 271](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L271)** · `df.structProperties_.resize(df.structs_.size());`

> Flattened property lists: the root ancestor's properties first.

**[Line 295](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.cpp#L295)** · `df.byPath_.reserve(df.records_.size());`

> Path and GUID maps, last record wins.

## [`DataForge.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h)

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L38)** · `std::string dataTypeName(std::uint16_t type);`

> unforge's EDataType name ("varStrongPointer"), or the number if unknown.

**[Line 62](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L62)** · `std::uint16_t index = 0; // struct index for Class properties`

> struct index for Class properties

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L78)** · `std::uint32_t teamOffset = 0; // version 8+`

> version 8+

**[Line 85](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L85)** · `enum class Pool : std::uint8_t {`

> Value pools, in file order.

**[Line 114](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L114-L116)** · `class DataForge`

> A DataForge database (Game2.dcb), held in memory and read in place.
> Ports unforge's DataForge: non-legacy files, version 5 and later (LIVE is
> version 8). Immutable after load, so it can be shared across threads.

**[Line 130](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L130-L131)** · `std::optional<std::string_view> text(std::uint64_t offset) const;`

> Latin-1 C-strings from the text and blob tables. Empty optional when
> the offset is past the table, where unforge throws.

**[Line 136](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L136-L137)** · `const std::string &structName(std::uint32_t index) const { return structNames_[index]; }`

> Struct and property names, converted to UTF-8 at load, and whether
> System.Xml accepts them as element/attribute names.

**[Line 143](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L143)** · `std::string_view recordName(std::uint32_t index) const;     // Latin-1`

> Latin-1

**[Line 144](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L144)** · `std::string_view recordFileName(std::uint32_t index) const; // Latin-1, e.g. libs/foundry/records/...`

> Latin-1, e.g. libs/foundry/records/...

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L145)** · `std::string_view recordTeam(std::uint32_t index) const;     // Latin-1`

> Latin-1

**[Line 147](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L147)** · `const std::vector<std::uint32_t> &structProperties(std::uint32_t structIndex) const`

> Properties of a struct including inherited ones, root ancestor first.

**[Line 153](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L153-L154)** · `std::optional<std::uint64_t> instanceOffset(std::uint32_t structIndex, std::uint32_t variant) const;`

> Offset into bytes() of instance `variant` of a struct, or nothing if
> the struct has no data mapping.

**[Line 158](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L158)** · `const std::uint8_t *poolEntry(Pool pool, std::uint64_t index) const;`

> Pointer to entry `index` of a value pool, or nullptr if out of range.

**[Line 161](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L161)** · `std::optional<std::uint32_t> recordByPath(std::string_view path) const;`

> unforge's maps: the last record with a given path or GUID wins.

**[Line 165](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L165-L166)** · `const std::vector<std::uint32_t> &fileRecords() const { return fileRecords_; }`

> The record unforge writes for each distinct file path, in order of the
> path's first appearance.

**[Line 186](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DataForge.h#L186)** · `std::vector<std::int64_t> structDataOffsets_; // relative to dataOffset_, -1 if unmapped`

> relative to dataOffset_, -1 if unmapped

## [`DotNetFormat.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.cpp)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.cpp#L13-L14)** · `void layoutGeneral(std::string &out, const char *scientific, std::size_t length, bool negative,`

> Lays out shortest round-trip digits the way .NET's FormatGeneral does.
> `scientific` is std::to_chars output such as "1.093429e+09" or "5e-01".

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.cpp#L29)** · `++p; // 'e'`

> 'e'

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.cpp#L38)** · `const int scale = exponent + 1;`

> .NET's Number.Scale: value = 0.d1d2d3... x 10^scale.

**[Line 127](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.cpp#L127)** · `hex(b[7]);`

> a = int32 at [4..7], b = int16 at [2..3], c = int16 at [0..1], all little-endian.

## [`DotNetFormat.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.h)

**[Line 8](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.h#L8-L15)** · `void appendSingle(std::string &out, float value);`

> Text that .NET Core 3.0+ produces for `$"{value}"` under the invariant
> culture. unforge formats every number this way, and the DataForge cache has
> to match it byte for byte.
>
> Floating point uses the shortest round-trip digits, laid out by
> Number.FormatGeneral: plain decimal unless the decimal exponent exceeds
> max(digits, 9 for float / 17 for double) or the value is below 1e-4, in
> which case it is d.dddE+XX. So 161410900, 1.093429E+09, 1E-05, -0.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/DotNetFormat.h#L22-L23)** · `void appendGuid(std::string &out, const std::uint8_t *bytes);`

> System.Guid in "D" format, lowercase, from DataForge's on-disk byte order:
> bytes [0..1] are c, [2..3] b, [4..7] a, [8..15] k..d (reversed).

## [`Exporter.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.cpp)

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.cpp#L38)** · `std::mutex mutex; // guards stats.failures and createdDirs`

> guards stats.failures and createdDirs

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.cpp#L58)** · `return io::writeFile(path, xml, /*atomic=*/false);`

> atomic=

## [`Exporter.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h)

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h#L20-L21)** · `std::function<bool(std::string_view path)> include;`

> Which record paths to write (e.g. "libs/foundry/records/entities/...");
> all when empty.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h#L23)** · `unsigned threads = 0; // 0 = hardware concurrency`

> 0 = hardware concurrency

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h#L24)** · `std::function<void(std::size_t done, std::size_t total)> progress;`

> Called on the calling thread, roughly ten times a second.

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h#L32)** · `std::size_t skipped = 0; // rendered empty; unforge writes nothing for these`

> rendered empty; unforge writes nothing for these

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h#L37-L38)** · `std::vector<std::uint32_t> selectRecords(const DataForge &forge,`

> The records unforge's Save() writes (one per distinct path, last record
> wins), filtered by `include`.

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h#L42-L44)** · `Result<ExportStats> exportRecords(const DataForge &forge, const std::filesystem::path &outRoot,`

> Writes each selected record to &lt;outRoot&gt;/&lt;record path&gt; in parallel, in
> unforge's exact format. Files are written in place: point outRoot at a
> staging folder and swap it in afterwards.

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/Exporter.h#L48)** · `std::filesystem::path recordOutputPath(const std::filesystem::path &outRoot, std::string_view recordPath);`

> "libs/foundry/records/a/b.xml" -&gt; outRoot/libs/foundry/records/a/b.xml

## [`RecordBuilder.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp)

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L17-L18)** · `struct DotNetException`

> A .NET exception in flight. unforge catches these at three levels and
> writes either ToString() (type, message, stack) or just the message.

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L36-L40)** · `constexpr const char *kArrayFrame = "   at unforge.DataForgeStructDefinition.ReadArrayValueAsXml(XmlNode "`

> The stack .NET reports for a bad index inside ReadArrayValueAsXml. It is
> the only exception the LIVE data raises (a null pointer inside an array),
> so this text is what lands in the cache. In 69 of ~27k cases the JIT had
> not yet inlined ReadDataMappingAtIndex and an extra frame appears; that is
> nondeterministic, so the single-frame form is the one reproduced.

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L87)** · `std::string pointerText(const std::string &structName, std::uint16_t variant)`

> "{StructName}[{variant:X4}]", what unforge writes for weak pointers.

**[Line 120](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L120)** · `const std::uint8_t *RecordBuilder::take(std::size_t n)`

> --- Primitive reads -------------------------------------------------------

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L145)** · `throwIndexOutOfRange(`

> ReadTextAtOffset's own message; its stack can't be reproduced.

**[Line 154](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L154)** · `NodeId RecordBuilder::newPropertyElement(std::uint32_t property)`

> --- Node creation (XmlDocument validates names) ---------------------------

**[Line 179](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L179-L180)** · `NodeId RecordBuilder::withValue(NodeId element, std::string_view value)`

> Extensions.CreateElementWithValue: adds value="..." and returns null when
> the value is empty.

**[Line 187](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L187-L189)** · `RecordBuilder::Child RecordBuilder::appendPropertyAttribute(NodeId target, std::uint32_t property,`

> Extensions.CreateAttributeWithValue, appended straight to its parent: the
> .NET code appends each attribute as soon as it is produced, so this is the
> same order.

**[Line 201](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L201)** · `NodeId RecordBuilder::readRecordAtIndex(std::uint32_t index)`

> --- Records --------------------------------------------------------------

**[Line 203](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L203)** · `NodeId RecordBuilder::readRecordAtIndex(std::uint32_t index)`

> DataForge.ReadRecordAtIndexAsXml

**[Line 223](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L223)** · `NodeId RecordBuilder::recordAsXml(std::uint32_t index)`

> DataForgeRecordDefinition.ReadAsXml

**[Line 257](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L257)** · `NodeId RecordBuilder::readStructAtIndex(NodeId node, std::uint32_t structIndex, std::uint32_t variant)`

> --- Structs --------------------------------------------------------------

**[Line 259](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L259)** · `NodeId RecordBuilder::readStructAtIndex(NodeId node, std::uint32_t structIndex, std::uint32_t variant)`

> DataForge.ReadStructAtIndexAsXml

**[Line 292](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L292)** · `NodeId RecordBuilder::readStructAs(NodeId node, std::uint32_t structIndex)`

> DataForge.ReadStructAsXml

**[Line 306](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L306-L307)** · `template <class Consume>`

> DataForgeStructDefinition.ReadAsXml, a lazy generator in C#: `consume`
> sees each child as it is produced and can stop the walk.

**[Line 320](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L320)** · `continue; // skips the node count, as the C# 'continue' does`

> skips the node count, as the C# `continue` does

**[Line 330](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L330)** · `RecordBuilder::Child RecordBuilder::readValue(NodeId target, std::uint32_t property)`

> --- Values ---------------------------------------------------------------

**[Line 332](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L332)** · `RecordBuilder::Child RecordBuilder::readValue(NodeId target, std::uint32_t property)`

> DataForgeStructDefinition.ReadValueAsXml

**[Line 416](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L416)** · `scratch_ = std::to_string(*take(1)); // the raw byte, not normalized`

> the raw byte, not normalized

**[Line 469](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L469)** · `void RecordBuilder::readArray(NodeId array, std::uint32_t property)`

> --- Arrays ---------------------------------------------------------------

**[Line 471](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L471)** · `void RecordBuilder::readArray(NodeId array, std::uint32_t property)`

> DataForgeStructDefinition.ReadArrayAsXml (and the append loop around it)

**[Line 477](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L477)** · `for (std::uint16_t i = 0; i < count; ++i) {`

> The C# loop counter is a UInt16; MaxNodes stops it long before it wraps.

**[Line 487](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L487)** · `NodeId RecordBuilder::readArrayValue(std::uint32_t property, std::uint32_t first, std::uint16_t offset)`

> DataForgeStructDefinition.ReadArrayValueAsXml

**[Line 491](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L491)** · `const std::uint32_t index = first + offset; // UInt32 arithmetic, as in C#`

> UInt32 arithmetic, as in C#

**[Line 559](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.cpp#L559-L560)** · `if (structIndex >= forge_.mappings().size() ||`

> DataMapping.Name: the name of the mapping's struct. A null
> pointer (0xFFFFFFFF) fails right here in unforge.

## [`RecordBuilder.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h#L15)** · `int maxPointerDepth = 100; // unforge's MaxPointerDepth`

> unforge's MaxPointerDepth

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h#L16)** · `int maxReferenceDepth = 1; // unforge's MaxReferenceDepth: references stay GUID strings`

> unforge's MaxReferenceDepth: references stay GUID strings

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h#L17)** · `int maxNodes = 10000;      // children per struct and elements per array`

> children per struct and elements per array

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h#L18-L21)** · `bool nullArrayErrors = true;`

> The unforge build Smart Citizen bundles throws on null pointers inside
> arrays and writes the .NET exception text as an element. On (default)
> reproduces that, so the cache matches it byte for byte. Off skips null
> entries, as upstream unp4k does since.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h#L25-L28)** · `class RecordBuilder`

> Turns one DataForge record into an XML tree the way unforge's
> ReadRecordByPathAsXml does: property order, pruning of empty nodes, pointer
> and reference handling, depth limits and error text. Not thread-safe; use
> one builder per thread over a shared DataForge.

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h#L34-L36)** · `xml::XmlTree::NodeId build(std::uint32_t index, xml::XmlTree &tree);`

> Builds record `index` into `tree` (cleared first). Returns the root
> element, or XmlTree::kNone when the record renders empty and unforge
> would skip it.

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/forge/RecordBuilder.h#L87)** · `bool writeRecordXml(RecordBuilder &builder, xml::XmlTree &tree, std::uint32_t index, std::string &out);`

> The bytes unforge writes for record `index`, or false if it skips it.
