# `tests/engine`

Notes moved out of the source files in `tests/engine`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/CMakeLists.txt)

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/CMakeLists.txt#L25)** · `sc_add_test(tst_engine_p4k`

> These build their own fixtures, so they compress with zstd/zlib directly.

## [`DcbBuilder.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h)

**[Line 3](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L3)** · `#include "engine/forge/DataForge.h"`

> Builds small DataForge (.dcb, version 8) files for tests.

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L20)** · `struct Inst`

> Bytes of one struct instance, appended in property order.

**[Line 85](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L85)** · `std::uint16_t addInstance(std::uint32_t structIndex, const Inst &inst)`

> Returns the instance's variant index.

**[Line 100](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L100)** · `std::uint32_t addPool(Pool pool, const std::vector<Inst> &entries)`

> Appends pool entries and returns the index of the first.

**[Line 118](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L118)** · `struct Prop`

> Properties laid out struct by struct.

**[Line 143](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L143-L144)** · `struct Rec`

> Record names, paths and teams go into the string tables first so the
> header can carry their final lengths.

**[Line 158](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L158)** · `put16(0);`

> Header.

**[Line 194](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/DcbBuilder.h#L194)** · `for (std::size_t i = 0; i < structs_.size(); ++i) {`

> Struct definitions, with record sizes from their flattened properties.

## [`P4kBuilder.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h)

**[Line 3](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L3-L6)** · `#include "engine/crypto/Aes128.h"`

> Builds small P4K archives the way CIG lays out Data.p4k: ZIP64 everywhere,
> the fixed 206-byte central-directory extra field (lengths include their
> headers), AES-encrypted ZSTD entries, a "CIG" comment followed by zero
> padding, and a ZIP64 directory size that is 1,024 bytes too large.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L23)** · `std::string name; // written with backslashes, as CIG does`

> written with backslashes, as CIG does

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L99)** · `put16(out, 0x0001);`

> 0x0001: ZIP64 sizes + offset + disk (length 0x20 includes the header)

**[Line 106](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L106)** · `put16(out, 0x5000);`

> 0x5000: 128 opaque bytes

**[Line 110](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L110)** · `put16(out, 0x5002);`

> 0x5002: encryption flag

**[Line 114](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L114)** · `put16(out, 0x5003);`

> 0x5003: SHA-256 of the stored bytes

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L131)** · `put64(out, cdSize + 1024); // wrong on purpose, like Data.p4k`

> wrong on purpose, like Data.p4k

**[Line 153](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/P4kBuilder.h#L153)** · `static std::vector<std::uint8_t> encode(const P4kEntry &e)`

> What the archive stores for an entry: compressed, then encrypted.

## [`tst_crypto.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_crypto.cpp)

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_crypto.cpp#L45)** · `void aesBlockVector()`

> FIPS-197 appendix C.1.

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_crypto.cpp#L59)** · `void aesCbcVector()`

> NIST SP 800-38A F.2.1/F.2.2, decrypted in two chunks to exercise IV chaining.

**[Line 82](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_crypto.cpp#L82)** · `void sha256Vectors()`

> FIPS 180-4 examples.

## [`tst_cryxml.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_cryxml.cpp)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_cryxml.cpp#L14)** · `struct Node`

> Builds a CryXmlB file. Nodes are (name, content, parent, attributes).

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_cryxml.cpp#L26)** · `std::string strings(1, '\0'); // offset 0 = empty string`

> offset 0 = empty string

**[Line 101](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_cryxml.cpp#L101)** · `{"Part", "  \r\n ", 0, {{"name", "tail"}}}, // blank content is dropped`

> blank content is dropped

## [`tst_dataforge.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dataforge.cpp)

**[Line 76](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dataforge.cpp#L76)** · `b.addProperty(dup, "baseFlag", DataType::UInt8); // same name as the inherited Bool`

> same name as the inherited Bool

**[Line 191](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dataforge.cpp#L191)** · `QCOMPARE(df.propertyName(df.structProperties(1).front()), std::string("baseFlag"));`

> Inherited properties come first.

**[Line 233](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dataforge.cpp#L233-L234)** · `void cyclesRenderEmpty()`

> A pointer cycle prunes every element on the loop, so the record renders
> empty and unforge writes no file for it.

**[Line 250](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dataforge.cpp#L250-L251)** · `void duplicateAttributeNames()`

> A derived property with an inherited name replaces the earlier
> attribute and moves to the end (XmlAttributeCollection.Append).

**[Line 269](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dataforge.cpp#L269)** · `QCOMPARE(stats->skipped, std::size_t(1)); // the cycle`

> the cycle

**[Line 277](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dataforge.cpp#L277)** · `QTemporaryDir only;`

> Filtered export.

## [`tst_dotnetformat.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dotnetformat.cpp)

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dotnetformat.cpp#L19)** · `QTest::newRow("plain") << 1.67f << "1.67";`

> Samples from unforge's real output first.

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_dotnetformat.cpp#L66)** · `void guidByteOrder()`

> System.Guid(a, b, c, d..k) from DataForge's byte order.

## [`tst_gamedata.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L1-L3)** · `#include "engine/gamedata/DotNet.h"`

> game_data.json export (port of sc.gamedata): the .NET behaviours it leans
> on, the JSON writer's exact layout, and the passes end to end over a small
> set of synthetic records.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L24-L25)** · `RecordSource records(std::vector<std::pair<std::string, std::string>> items)`

> Records as (path, XML) pairs; built through pugixml into the XmlTree the
> extractor walks.

**[Line 93](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L93)** · `QVERIFY(dotnet::compareCulture("apple", "Banana") < 0); // case-insensitive first`

> case-insensitive first

**[Line 94](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L94)** · `QVERIFY(dotnet::compareCulture("a", "A") < 0);          // then lower case first`

> then lower case first

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L99-L100)** · `QVERIFY(dotnet::compareCulture("_a", "-a") < 0);`

> CLDR root puts '_' before '-' (ASCII has them the other way round):
> proof the system ICU is in use, as it is for .NET.

**[Line 107](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L107)** · `std::vector<std::pair<int, int>> items = {{2, 0}, {1, 1}, {2, 2}, {1, 3}, {0, 4}, {2, 5}};`

> Up to 16 items List.Sort is an insertion sort, so stable.

**[Line 270](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L270)** · `QCOMPARE(gun[u"base_penetration_distance"].toDouble(), 0.18); // 0.175 * 100 is exactly 17.5: to even`

> 0.175 * 100 is exactly 17.5: to even

**[Line 288](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L288)** · `QCOMPARE(vehicles.size(), 1); // the _PU_Pirate variant is dropped`

> the _PU_Pirate variant is dropped

**[Line 290](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L290)** · `QCOMPARE(ship[u"name"].toString(), QStringLiteral("Test Ship")); // "Testco" isn't in the id`

> "Testco" isn't in the id

**[Line 305](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L305)** · `const QJsonObject rack = slotList[0].toObject(); // size 2 sorts first`

> size 2 sorts first

**[Line 308](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L308)** · `QCOMPARE(rack[u"stock_rack_id"].toString(), QStringLiteral("MRCK_S02_TEST_Dual")); // resolved by guid`

> resolved by guid

**[Line 319](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_gamedata.cpp#L319)** · `const QString overlay = dir.filePath(QStringLiteral("overlay.json"));`

> An overlay only fills what extraction left null.

## [`tst_p4k.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp)

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L30)** · `b = static_cast<std::uint8_t>((x >> 24) % 26 + 'a'); // compressible but not trivial`

> compressible but not trivial

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L96)** · `QCOMPARE(std::string((*archive)->name(i)), entries_[i].name); // backslashes become '/'`

> backslashes become '/'

**[Line 139](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L139)** · `QTemporaryDir dir;`

> unp4k returns method-100 data as-is when it is not a zstd frame.

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L145)** · `bytes[8] = 100;`

> Relabel the entry as ZSTD in both headers (method field at +8 / +10).

**[Line 158](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L158-L159)** · `const std::string name = "Data/x.bin";`

> Entry data starts after the 30-byte local header, the name and a
> 20-byte ZIP64 extra field.

**[Line 166](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L166)** · `{`

> A broken frame header fails to decode.

**[Line 170](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L170)** · `bytes[dataAt + 4] = 0xFF; // frame descriptor with the reserved bit set`

> frame descriptor with the reserved bit set

**[Line 176](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L176-L178)** · `{`

> zstd frames here carry no checksum (and CIG's CRC field is not a
> content CRC), so damaged payload bytes may still decode. The stored
> SHA-256 is what catches them.

**[Line 208](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L208)** · `void lockedArchiveReportsLocked()`

> The RSI Launcher holds Data.p4k open for writing while it patches.

**[Line 284](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L284)** · `QDirIterator it(out.path(), QStringList{"*.part"}, QDir::Files, QDirIterator::Subdirectories);`

> Nothing half-written is left behind.

**[Line 288](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L288)** · `options.skipExisting = true;`

> A second run skips what is already there.

**[Line 327](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_p4k.cpp#L327)** · `QVERIFY(!QFile::exists(dir.filePath("pack.zip"))); // only appears on finish()`

> only appears on finish()

## [`tst_treeindex.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_treeindex.cpp)

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_treeindex.cpp#L38)** · `QCOMPARE(childNames(*t, *data), (QStringList{"C", "Libs", "Objects", "a.TXT", "b.txt"}));`

> Folders first ("Libs" and "libs" merge into the first spelling), then files.

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_treeindex.cpp#L44)** · `for (std::uint32_t r = 0; r < t->node(*data).childCount; ++r) {`

> Rows and parents line up.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_treeindex.cpp#L51)** · `QCOMPARE(t->node(t->root()).files, 6u);`

> Totals roll up; the folder entry adds nothing.

## [`tst_xml.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_xml.cpp)

**[Line 68](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_xml.cpp#L68-L69)** · `void attributeAppendSemantics()`

> XmlAttributeCollection.Append moves a re-added name to the end;
> SetAttribute replaces in place.

**[Line 84](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/engine/tst_xml.cpp#L84)** · `void mixedContent()`

> After CDATA the rest of the element is written without indentation.
