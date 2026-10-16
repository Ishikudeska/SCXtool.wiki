# Notes: `tests/engine`

The comments that used to sit in the source files of `tests/engine`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tests/engine`](Code-tests-engine).

## `CMakeLists.txt`

**[Line 25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/CMakeLists.txt#L25)** · above `sc_add_test(tst_engine_p4k`

These build their own fixtures, so they compress with zstd/zlib directly.

## `DcbBuilder.h`

**[Line 3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L3)** · above `#include "engine/forge/DataForge.h"`

Builds small DataForge (.dcb, version 8) files for tests.

**[Line 20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L20)** · above `struct Inst`

Bytes of one struct instance, appended in property order.

**[Line 85](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L85)** · in `class DcbBuilder`, above `std::uint16_t addInstance(std::uint32_t structIndex, const Inst &inst)`

Returns the instance's variant index.

**[Line 100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L100)** · in `class DcbBuilder`, above `std::uint32_t addPool(Pool pool, const std::vector<Inst> &entries)`

Appends pool entries and returns the index of the first.

**[Line 118](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L118)** · in `DcbBuilder::build`, above `struct Prop`

Properties laid out struct by struct.

**[Lines 143–144](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L143-L144)** · in `DcbBuilder::build`, above `struct Rec`

Record names, paths and teams go into the string tables first so the header can carry their final lengths.

**[Line 158](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L158)** · in `DcbBuilder::build`, above `put16(0);`

Header.

**[Line 194](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/DcbBuilder.h#L194)** · in `DcbBuilder::build`, above `for (std::size_t i = 0; i < structs_.size(); ++i) {`

Struct definitions, with record sizes from their flattened properties.

## `P4kBuilder.h`

**[Lines 3–6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L3-L6)** · above `#include "engine/crypto/Aes128.h"`

Builds small P4K archives the way CIG lays out Data.p4k: ZIP64 everywhere, the fixed 206-byte central-directory extra field (lengths include their headers), AES-encrypted ZSTD entries, a "CIG" comment followed by zero padding, and a ZIP64 directory size that is 1,024 bytes too large.

**[Line 23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L23)** · in `struct P4kEntry`, on `std::string name;`

written with backslashes, as CIG does

**[Line 99](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L99)** · in `P4kBuilder::build`, above `put16(out, 0x0001);`

0x0001: ZIP64 sizes + offset + disk (length 0x20 includes the header)

**[Line 106](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L106)** · in `P4kBuilder::build`, above `put16(out, 0x5000);`

0x5000: 128 opaque bytes

**[Line 110](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L110)** · in `P4kBuilder::build`, above `put16(out, 0x5002);`

0x5002: encryption flag

**[Line 114](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L114)** · in `P4kBuilder::build`, above `put16(out, 0x5003);`

0x5003: SHA-256 of the stored bytes

**[Line 131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L131)** · in `P4kBuilder::build`, on `put64(out, cdSize + 1024);`

wrong on purpose, like Data.p4k

**[Line 153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/P4kBuilder.h#L153)** · in `class P4kBuilder`, above `static std::vector<std::uint8_t> encode(const P4kEntry &e)`

What the archive stores for an entry: compressed, then encrypted.

## `tst_crypto.cpp`

**[Line 45](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_crypto.cpp#L45)** · in `class TestCrypto`, above `void aesBlockVector()`

FIPS-197 appendix C.1.

**[Line 59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_crypto.cpp#L59)** · in `class TestCrypto`, above `void aesCbcVector()`

NIST SP 800-38A F.2.1/F.2.2, decrypted in two chunks to exercise IV chaining.

**[Line 82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_crypto.cpp#L82)** · in `class TestCrypto`, above `void sha256Vectors()`

FIPS 180-4 examples.

## `tst_cryxml.cpp`

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_cryxml.cpp#L14)** · above `struct Node`

Builds a CryXmlB file. Nodes are (name, content, parent, attributes).

**[Line 26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_cryxml.cpp#L26)** · in `buildCryXml`, on `std::string strings(1, '\0');`

offset 0 = empty string

**[Line 101](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_cryxml.cpp#L101)** · on `{"Part", " \r\n ", 0, {{"name", "tail"}}},`

blank content is dropped

## `tst_dataforge.cpp`

**[Line 76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dataforge.cpp#L76)** · in `buildFixture`, on `b.addProperty(dup, "baseFlag", DataType::UInt8);`

same name as the inherited Bool

**[Line 191](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dataforge.cpp#L191)** · in `TestDataForge::loadsTables`, above `QCOMPARE(df.propertyName(df.structProperties(1).front()), std::string("baseFlag"));`

Inherited properties come first.

**[Lines 233–234](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dataforge.cpp#L233-L234)** · in `class TestDataForge`, above `void cyclesRenderEmpty()`

A pointer cycle prunes every element on the loop, so the record renders empty and unforge writes no file for it.

**[Lines 250–251](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dataforge.cpp#L250-L251)** · in `class TestDataForge`, above `void duplicateAttributeNames()`

A derived property with an inherited name replaces the earlier attribute and moves to the end (XmlAttributeCollection.Append).

**[Line 269](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dataforge.cpp#L269)** · in `TestDataForge::exportsFiles`, on `QCOMPARE(stats->skipped, std::size_t(1));`

the cycle

**[Line 277](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dataforge.cpp#L277)** · in `TestDataForge::exportsFiles`, above `QTemporaryDir only;`

Filtered export.

## `tst_dotnetformat.cpp`

**[Line 19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dotnetformat.cpp#L19)** · in `TestDotNetFormat::singles_data`, above `QTest::newRow("plain") << 1.67f << "1.67";`

Samples from unforge's real output first.

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_dotnetformat.cpp#L66)** · in `class TestDotNetFormat`, above `void guidByteOrder()`

System.Guid(a, b, c, d..k) from DataForge's byte order.

## `tst_gamedata.cpp`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L1-L3)** · above `#include "engine/gamedata/DotNet.h"`

game\_data.json export (port of sc.gamedata): the .NET behaviours it leans on, the JSON writer's exact layout, and the passes end to end over a small set of synthetic records.

**[Lines 24–25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L24-L25)** · above `RecordSource records(std::vector<std::pair<std::string, std::string>> items)`

Records as (path, XML) pairs; built through pugixml into the XmlTree the extractor walks.

In `TestGameData::ordersLikeTheInvariantCulture`:

| Line | Code | Note |
|---|---|---|
| [93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L93) | `QVERIFY(dotnet::compareCulture("apple", "Banana") < 0);` | case-insensitive first |
| [94](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L94) | `QVERIFY(dotnet::compareCulture("a", "A") < 0);` | then lower case first |

**[Lines 99–100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L99-L100)** · in `TestGameData::ordersLikeTheInvariantCulture`, above `QVERIFY(dotnet::compareCulture("_a", "-a") < 0);`

CLDR root puts '\_' before '-' (ASCII has them the other way round): proof the system ICU is in use, as it is for .NET.

**[Line 107](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L107)** · in `TestGameData::introSortMatchesInsertionSortWhenSmall`, above `std::vector<std::pair<int, int>> items = {{2, 0}, {1, 1}, {2, 2}, {1, 3}, {0, 4}, {2, 5}};`

Up to 16 items List.Sort is an insertion sort, so stable.

**[Line 270](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L270)** · in `TestGameData::extractsEndToEnd`, on `QCOMPARE(gun[u"base_penetration_distance"].toDouble(), 0.18);`

0.175 \* 100 is exactly 17.5: to even

**[Line 288](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L288)** · in `TestGameData::extractsEndToEnd`, on `QCOMPARE(vehicles.size(), 1);`

the \_PU\_Pirate variant is dropped

**[Line 290](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L290)** · in `TestGameData::extractsEndToEnd`, on `QCOMPARE(ship[u"name"].toString(), QStringLiteral("Test Ship"));`

"Testco" isn't in the id

**[Line 305](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L305)** · in `TestGameData::extractsEndToEnd`, on `const QJsonObject rack = slotList[0].toObject();`

size 2 sorts first

**[Line 308](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L308)** · in `TestGameData::extractsEndToEnd`, on `QCOMPARE(rack[u"stock_rack_id"].toString(), QStringLiteral("MRCK_S02_TEST_Dual"));`

resolved by guid

**[Line 319](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_gamedata.cpp#L319)** · in `TestGameData::extractsEndToEnd`, above `const QString overlay = dir.filePath(QStringLiteral("overlay.json"));`

An overlay only fills what extraction left null.

## `tst_p4k.cpp`

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L30)** · in `pattern`, on `b = static_cast<std::uint8_t>((x >> 24) % 26 + 'a');`

compressible but not trivial

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L96)** · in `TestP4k::opensCigArchive`, on `QCOMPARE(std::string((*archive)->name(i)), entries_[i].name);`

backslashes become '/'

**[Line 139](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L139)** · in `TestP4k::zstdMethodWithoutMagicPassesThrough`, above `QTemporaryDir dir;`

unp4k returns method-100 data as-is when it is not a zstd frame.

**[Line 145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L145)** · in `TestP4k::zstdMethodWithoutMagicPassesThrough`, above `bytes[8] = 100;`

Relabel the entry as ZSTD in both headers (method field at +8 / +10).

**[Lines 158–159](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L158-L159)** · in `TestP4k::reportsCorruptData`, above `const std::string name = "Data/x.bin";`

Entry data starts after the 30-byte local header, the name and a 20-byte ZIP64 extra field.

**[Line 166](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L166)** · in `TestP4k::reportsCorruptData`, above `{`

A broken frame header fails to decode.

**[Line 170](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L170)** · in `TestP4k::reportsCorruptData`, on `bytes[dataAt + 4] = 0xFF;`

frame descriptor with the reserved bit set

**[Lines 176–178](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L176-L178)** · in `TestP4k::reportsCorruptData`, above `{`

zstd frames here carry no checksum (and CIG's CRC field is not a content CRC), so damaged payload bytes may still decode. The stored SHA-256 is what catches them.

**[Line 208](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L208)** · in `class TestP4k`, above `void lockedArchiveReportsLocked()`

The RSI Launcher holds Data.p4k open for writing while it patches.

**[Line 284](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L284)** · in `TestP4k::extractsInParallel`, above `QDirIterator it(out.path(), QStringList{"*.part"}, QDir::Files, QDirIterator::Subdirectories);`

Nothing half-written is left behind.

**[Line 288](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L288)** · in `TestP4k::extractsInParallel`, above `options.skipExisting = true;`

A second run skips what is already there.

**[Line 327](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_p4k.cpp#L327)** · in `TestP4k::zipWriterRoundTrip`, on `QVERIFY(!QFile::exists(dir.filePath("pack.zip")));`

only appears on finish()

## `tst_treeindex.cpp`

**[Line 38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_treeindex.cpp#L38)** · in `TestTreeIndex::buildsSortedTree`, above `QCOMPARE(childNames(*t, *data), (QStringList{"C", "Libs", "Objects", "a.TXT", "b.txt"}));`

Folders first ("Libs" and "libs" merge into the first spelling), then files.

**[Line 44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_treeindex.cpp#L44)** · in `TestTreeIndex::buildsSortedTree`, above `for (std::uint32_t r = 0; r < t->node(*data).childCount; ++r) {`

Rows and parents line up.

**[Line 51](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_treeindex.cpp#L51)** · in `TestTreeIndex::buildsSortedTree`, above `QCOMPARE(t->node(t->root()).files, 6u);`

Totals roll up; the folder entry adds nothing.

## `tst_xml.cpp`

**[Lines 68–69](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_xml.cpp#L68-L69)** · in `class TestXml`, above `void attributeAppendSemantics()`

XmlAttributeCollection.Append moves a re-added name to the end; SetAttribute replaces in place.

**[Line 84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/engine/tst_xml.cpp#L84)** · in `class TestXml`, above `void mixedContent()`

After CDATA the rest of the element is written without indentation.
