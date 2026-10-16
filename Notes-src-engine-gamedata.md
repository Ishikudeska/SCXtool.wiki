# Notes: `src/engine/gamedata`

The comments that used to sit in the source files of `src/engine/gamedata`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/gamedata`](Code-src-engine-gamedata).

## `DotNet.cpp`

**[Lines 40–41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L40-L41)** · above `char32_t decodeAt(std::string_view s, std::size_t &i)`

Decodes one UTF-8 code point at `s[i]`, advancing `i`; malformed bytes decode as themselves.

**[Line 55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L55)** · above `std::u16string toUtf16(std::string_view s)`

UTF-8 to UTF-16 code units.

**[Line 72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L72)** · above `struct Icu`

icu.dll (Windows 10 1903+), the library .NET's globalization uses.

**[Line 79](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L79)** · in `struct Icu`, on `std::mutex mutex;`

a UCollator isn't safe for concurrent use

**[Line 122](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L122)** · in `parseDouble`, above `std::size_t i = 0, mantissa = 0;`

digits \[. digits\] \[e \[sign\] digits\], at least one mantissa digit

**[Line 153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L153)** · in `parseDouble`, on `if (ec == std::errc::result_out_of_range)`

**.NET Core 3.0+: overflow to infinity, underflow to zero**

**[Line 190](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L190)** · in `round`, on `value = std::nearbyint(value);`

the default rounding mode: half to even

**[Line 206](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L206)** · in `trimEnd`, above `std::size_t start = s.size() - 1;`

Step back to the start of the last code point.

**[Line 252](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.cpp#L252)** · in `compareCulture`, on `const int c = ub.compare(ua);`

lower case first, as ICU's tertiary level

## `DotNet.h`

Sections: implementation of introSort

**[Lines 9–11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L9-L11)** · above `namespace engine::gamedata::dotnet {`

**.NET behaviours sc.gamedata's output depends on: number parsing and**

rounding, string trimming, List&lt;T>.Sort's introsort, and culture-aware (ICU root) string ordering.

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L14)** · above `std::optional<double> parseDouble(std::string_view s);`

Double.TryParse(s, NumberStyles.Float, InvariantCulture).

**[Line 16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L16)** · above `std::optional<std::int32_t> parseInt32(std::string_view s);`

Int32.TryParse(s, NumberStyles.Integer, InvariantCulture).

**[Line 19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L19)** · above `double round(double value, int decimals);`

Math.Round(value, decimals): half to even, via value \* 10^d.

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L22)** · above `bool isWhiteSpace(char32_t c);`

Char.IsWhiteSpace for one code point.

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L24)** · above `std::string_view trim(std::string_view s);`

String.Trim() / TrimEnd() over UTF-8.

**[Lines 28–29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L28-L29)** · above `int compareOrdinal(std::string_view a, std::string_view b);`

String.Compare(a, b, StringComparison.Ordinal) over UTF-8 (UTF-16 code unit order).

**[Lines 32–34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L32-L34)** · above `int compareCulture(std::string_view a, std::string_view b);`

String.Compare(a, b) under the invariant culture: ICU root collation at tertiary strength, as .NET 5+ uses on Windows (icu.dll). Falls back to a case-insensitive-then-ordinal order where ICU is unavailable.

**[Lines 37–38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L37-L38)** · above `template <class T, class Cmp> void introSort(std::vector<T> &items, Cmp cmp);`

List&lt;T>.Sort(Comparison&lt;T>): ArraySortHelper's introspective sort, whose order for equal elements the output depends on.

**[Line 41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/DotNet.h#L41)** · above `std::string utcNowRoundTrip();`

DateTime.UtcNow.ToString("o").

## `GameData.cpp`

Sections: strings · navigating a record (System.Xml semantics) · models (Models.cs) · NameResolver (XmlHelpers.cs) · the passes · vehicles (VehicleExtractor.cs, PhysicsAggregator.cs) · overlay (OverlayApplier.cs) · output

### navigating a record (System.Xml semantics)

**[Lines 127–128](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L127-L128)** · above `template <class Visit> void forDescendants(const XmlTree &t, NodeId n, std::string_view name, Visit &&visit)`

XmlElement.GetElementsByTagName(name): descendants, document order. visit(NodeId) -> bool: false stops.

**[Line 239](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L239)** · above `std::optional<std::string> attachLocKey(const XmlTree &t, NodeId attach)`

The Localization child of the item's AttachDef, which names it.

### the passes

**[Lines 484–485](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L484-L485)** · in `class Extraction`, above `template <class Visit> void forEach(std::string_view prefix, Visit &&visit)`

Every record whose path starts with `prefix` (ignoring case), in PathToRecordMap order.

**[Line 501](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L501)** · in `Extraction::ammo`, on `std::unordered_map<std::string, AmmoEntry> result;`

keys lower-cased: OrdinalIgnoreCase

**[Line 818](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L818)** · in `Extraction::parseGun`, above `shots = f >= 2147483647.0 ? std::numeric_limits<std::int32_t>::max()`

(Int32) of a double: saturating on .NET 9+, and nothing real gets near it.

### overlay (OverlayApplier.cs)

**[Lines 1306–1307](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L1306-L1307)** · above `template <class T, std::size_t N>`

JsonSerializer.Deserialize&lt;T> of a physics shape: missing members stay 0, a non-number member makes the whole value null.

### output

**[Line 1608](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L1608)** · above `Loc loadLocalization(const std::string &path, const LogSink &log)`

File.ReadAllLines(path, UTF8) into the key=value map.

**[Line 1696](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L1696)** · in `buildGameDataJson`, above `Extraction::Indexes ix;`

ToDictionary throws on a duplicate key; the first wins here instead.

**[Line 1731](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L1731)** · in `buildGameDataJson`, above `{`

Reconcile each missile bay's parent against the racks catalog.

**[Line 1734](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L1734)** · in `buildGameDataJson`, on `std::unordered_map<std::string, std::string> rackByGuid;`

lower-cased guid -> first id

**[Line 1775](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.cpp#L1775)** · in `buildGameDataJson`, above `std::stable_sort(weapons.begin(), weapons.end(), [](const Weapon &a, const Weapon &b) {`

LINQ OrderBy/ThenBy: stable, culture-aware names.

## `GameData.h`

**[Lines 12–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L12-L17)** · above `namespace engine::gamedata {`

game\_data.json: weapons, ship armor, vehicles (hardpoints, armor and physics) and missile racks, in the shape battlestations reads. Ports sc.gamedata from Osiris-DevWorks/odw-fast-unp4k (Program.cs and the extractors): same passes over the same in-memory record DOMs, same numbers, same key order and .NET formatting, so the file matches the C# tool's output.

In `struct Options`:

| Line | Code | Note |
|---|---|---|
| [22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L22) | `std::optional<std::string> channel;` | --channel; omitted from the JSON when unset |
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L23) | `std::string baseIniPath;` | --base-ini; empty: names fall back to prettified ids |
| [24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L24) | `std::string overlayPath;` | --overlay: backfill vehicle physics from an earlier file |
| [25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L25) | `std::string generatedAt;` | empty: now, as DateTime.UtcNow.ToString("o") |

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L28)** · above `using LogSink = std::function<void(const std::string &line)>;`

The console lines sc.gamedata prints (counts per pass), one per call.

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L31)** · above `Result<std::string> buildGameDataJson(const forge::DataForge &forge, const Options &options,`

The JSON text (CRLF line ends, trailing newline, no BOM).

**[Lines 35–37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/GameData.h#L35-L37)** · above `struct RecordSource`

The records as DataForge.PathToRecordMap lists them, for tests: `paths` in map order (UTF-8), `build` renders one into `tree` and returns its root (XmlTree::kNone to skip), as ReadRecordByPathAsXml would.

## `Json.cpp`

**[Lines 21–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.cpp#L21-L24)** · above `void appendEscaped(std::string &out, std::string_view s)`

JavaScriptEncoder.UnsafeRelaxedJsonEscaping: everything but controls, quote, backslash, line/paragraph separators, private use, lone surrogates and non-BMP characters (always escaped as a surrogate pair) is written as is.

**[Line 64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.cpp#L64)** · in `appendEscaped`, on `appendHexEscape(out, 0xFFFD);`

malformed

## `Json.h`

**[Lines 14–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.h#L14-L17)** · above `class Writer`

System.Text.Json's Utf8JsonWriter with WriteIndented, UnsafeRelaxedJsonEscaping and Environment.NewLine (CRLF): two-space indent, "key": value, numbers as .NET formats them. Callers write keys in the order the C# properties are declared and skip the ones that are null.

**[Line 33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.h#L33)** · in `class Writer`, above `template <class T> void field(std::string_view name, const T &v)`

Shorthands for "key": value.

**[Line 54](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.h#L54)** · in `class Writer`, on `std::vector<bool> hasItems_;`

per open container

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.h#L60)** · above `struct Value`

A parsed JSON value, enough for reading an overlay game\_data.json.

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.h#L66)** · in `struct Value`, on `std::string numberText;`

as written, for Int32 checks

**[Lines 69–71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.h#L69-L71)** · in `struct Value`, above `std::vector<Member> object;`

In document order. A forward-declared Member, not std::pair&lt;string, Value>: a pair of the still-incomplete Value is undefined behaviour (GCC accepts it; clang, and so clangd and clang-tidy, reject it).

**[Line 74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/gamedata/Json.h#L74)** · in `struct Value`, on `const Value *find(std::string_view name) const;`

the last property with that name
