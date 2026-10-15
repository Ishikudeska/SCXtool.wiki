# `src/engine/gamedata`

Notes moved out of the source files in `src/engine/gamedata`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`DotNet.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp)

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L40-L41)** · `char32_t decodeAt(std::string_view s, std::size_t &i)`

> Decodes one UTF-8 code point at `s[i]`, advancing `i`; malformed bytes
> decode as themselves.

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L55)** · `std::u16string toUtf16(std::string_view s)`

> UTF-8 to UTF-16 code units.

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L72)** · `struct Icu`

> icu.dll (Windows 10 1903+), the library .NET's globalization uses.

**[Line 79](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L79)** · `std::mutex mutex; // a UCollator isn't safe for concurrent use`

> a UCollator isn't safe for concurrent use

**[Line 122](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L122)** · `std::size_t i = 0, mantissa = 0;`

> digits [. digits] [e [sign] digits], at least one mantissa digit

**[Line 153](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L153)** · `if (ec == std::errc::result_out_of_range) // .NET Core 3.0+: overflow to infinity, underflow to zero`

> .NET Core 3.0+: overflow to infinity, underflow to zero

**[Line 190](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L190)** · `value = std::nearbyint(value); // the default rounding mode: half to even`

> the default rounding mode: half to even

**[Line 206](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L206)** · `std::size_t start = s.size() - 1;`

> Step back to the start of the last code point.

**[Line 252](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.cpp#L252)** · `const int c = ub.compare(ua); // lower case first, as ICU's tertiary level`

> lower case first, as ICU's tertiary level

## [`DotNet.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L9-L11)** · `namespace engine::gamedata::dotnet {`

> .NET behaviours sc.gamedata's output depends on: number parsing and
> rounding, string trimming, List&lt;T&gt;.Sort's introsort, and culture-aware
> (ICU root) string ordering.

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L14)** · `std::optional<double> parseDouble(std::string_view s);`

> Double.TryParse(s, NumberStyles.Float, InvariantCulture).

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L16)** · `std::optional<std::int32_t> parseInt32(std::string_view s);`

> Int32.TryParse(s, NumberStyles.Integer, InvariantCulture).

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L19)** · `double round(double value, int decimals);`

> Math.Round(value, decimals): half to even, via value * 10^d.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L22)** · `bool isWhiteSpace(char32_t c);`

> Char.IsWhiteSpace for one code point.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L24)** · `std::string_view trim(std::string_view s);`

> String.Trim() / TrimEnd() over UTF-8.

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L28-L29)** · `int compareOrdinal(std::string_view a, std::string_view b);`

> String.Compare(a, b, StringComparison.Ordinal) over UTF-8 (UTF-16 code
> unit order).

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L32-L34)** · `int compareCulture(std::string_view a, std::string_view b);`

> String.Compare(a, b) under the invariant culture: ICU root collation at
> tertiary strength, as .NET 5+ uses on Windows (icu.dll). Falls back to a
> case-insensitive-then-ordinal order where ICU is unavailable.

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L37-L38)** · `template <class T, class Cmp> void introSort(std::vector<T> &items, Cmp cmp);`

> List&lt;T&gt;.Sort(Comparison&lt;T&gt;): ArraySortHelper's introspective sort, whose
> order for equal elements the output depends on.

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L41)** · `std::string utcNowRoundTrip();`

> DateTime.UtcNow.ToString("o").

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/DotNet.h#L44)** · `namespace detail {`

> ── implementation of introSort ──────────────────────────────────────────

## [`GameData.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp)

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L30)** · `std::string utf8(std::string_view latin1)`

> ── strings ───────────────────────────────────────────────────────────────

**[Line 114](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L114)** · `struct Record`

> ── navigating a record (System.Xml semantics) ───────────────────────────

**[Line 127](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L127-L128)** · `template <class Visit> void forDescendants(const XmlTree &t, NodeId n, std::string_view name, Visit &&visit)`

> XmlElement.GetElementsByTagName(name): descendants, document order.
> visit(NodeId) -&gt; bool: false stops.

**[Line 239](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L239)** · `std::optional<std::string> attachLocKey(const XmlTree &t, NodeId attach)`

> The Localization child of the item's AttachDef, which names it.

**[Line 247](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L247)** · `struct Damage`

> ── models (Models.cs) ────────────────────────────────────────────────────

**[Line 382](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L382)** · `bool isAllUpperAlpha(std::string_view s)`

> ── NameResolver (XmlHelpers.cs) ──────────────────────────────────────────

**[Line 473](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L473)** · `class Extraction`

> ── the passes ────────────────────────────────────────────────────────────

**[Line 484](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L484-L485)** · `template <class Visit> void forEach(std::string_view prefix, Visit &&visit)`

> Every record whose path starts with `prefix` (ignoring case), in
> PathToRecordMap order.

**[Line 501](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L501)** · `std::unordered_map<std::string, AmmoEntry> result; // keys lower-cased: OrdinalIgnoreCase`

> keys lower-cased: OrdinalIgnoreCase

**[Line 818](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L818)** · `shots = f >= 2147483647.0    ? std::numeric_limits<std::int32_t>::max()`

> (Int32) of a double: saturating on .NET 9+, and nothing real gets near it.

**[Line 918](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L918)** · `const std::regex &nonPlayerIdRe()`

> ── vehicles (VehicleExtractor.cs, PhysicsAggregator.cs) ─────────────────

**[Line 1297](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1297)** · `std::optional<double> asDouble(const json::Value &v)`

> ── overlay (OverlayApplier.cs) ───────────────────────────────────────────

**[Line 1306](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1306-L1307)** · `template <class T, std::size_t N>`

> JsonSerializer.Deserialize&lt;T&gt; of a physics shape: missing members stay 0,
> a non-number member makes the whole value null.

**[Line 1423](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1423)** · `void writeDamage(json::Writer &w, const char *name, const Damage &d)`

> ── output ────────────────────────────────────────────────────────────────

**[Line 1608](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1608)** · `Loc loadLocalization(const std::string &path, const LogSink &log)`

> File.ReadAllLines(path, UTF8) into the key=value map.

**[Line 1696](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1696)** · `Extraction::Indexes ix;`

> ToDictionary throws on a duplicate key; the first wins here instead.

**[Line 1731](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1731)** · `{`

> Reconcile each missile bay's parent against the racks catalog.

**[Line 1734](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1734)** · `std::unordered_map<std::string, std::string> rackByGuid; // lower-cased guid -> first id`

> lower-cased guid -&gt; first id

**[Line 1775](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.cpp#L1775)** · `std::stable_sort(weapons.begin(), weapons.end(), [](const Weapon &a, const Weapon &b) {`

> LINQ OrderBy/ThenBy: stable, culture-aware names.

## [`GameData.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L12-L17)** · `namespace engine::gamedata {`

> game_data.json: weapons, ship armor, vehicles (hardpoints, armor and
> physics) and missile racks, in the shape battlestations reads. Ports
> sc.gamedata from Osiris-DevWorks/odw-fast-unp4k (Program.cs and the
> extractors): same passes over the same in-memory record DOMs, same
> numbers, same key order and .NET formatting, so the file matches the C#
> tool's output.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L22)** · `std::optional<std::string> channel; // --channel; omitted from the JSON when unset`

> --channel; omitted from the JSON when unset

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L23)** · `std::string baseIniPath;            // --base-ini; empty: names fall back to prettified ids`

> --base-ini; empty: names fall back to prettified ids

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L24)** · `std::string overlayPath;            // --overlay: backfill vehicle physics from an earlier file`

> --overlay: backfill vehicle physics from an earlier file

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L25)** · `std::string generatedAt;            // empty: now, as DateTime.UtcNow.ToString("o")`

> empty: now, as DateTime.UtcNow.ToString("o")

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L28)** · `using LogSink = std::function<void(const std::string &line)>;`

> The console lines sc.gamedata prints (counts per pass), one per call.

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L31)** · `Result<std::string> buildGameDataJson(const forge::DataForge &forge, const Options &options,`

> The JSON text (CRLF line ends, trailing newline, no BOM).

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/GameData.h#L35-L37)** · `struct RecordSource`

> The records as DataForge.PathToRecordMap lists them, for tests: `paths`
> in map order (UTF-8), `build` renders one into `tree` and returns its
> root (XmlTree::kNone to skip), as ReadRecordByPathAsXml would.

## [`Json.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.cpp)

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.cpp#L21-L24)** · `void appendEscaped(std::string &out, std::string_view s)`

> JavaScriptEncoder.UnsafeRelaxedJsonEscaping: everything but controls,
> quote, backslash, line/paragraph separators, private use, lone
> surrogates and non-BMP characters (always escaped as a surrogate pair)
> is written as is.

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.cpp#L64)** · `appendHexEscape(out, 0xFFFD); // malformed`

> malformed

## [`Json.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h#L14-L17)** · `class Writer`

> System.Text.Json's Utf8JsonWriter with WriteIndented, UnsafeRelaxedJsonEscaping
> and Environment.NewLine (CRLF): two-space indent, "key": value, numbers
> as .NET formats them. Callers write keys in the order the C# properties
> are declared and skip the ones that are null.

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h#L33)** · `template <class T> void field(std::string_view name, const T &v)`

> Shorthands for "key": value.

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h#L54)** · `std::vector<bool> hasItems_; // per open container`

> per open container

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h#L60)** · `struct Value`

> A parsed JSON value, enough for reading an overlay game_data.json.

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h#L66)** · `std::string numberText; // as written, for Int32 checks`

> as written, for Int32 checks

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h#L69-L71)** · `std::vector<Member> object;`

> In document order. A forward-declared Member, not std::pair&lt;string,
> Value&gt;: a pair of the still-incomplete Value is undefined behaviour
> (GCC accepts it; clang, and so clangd and clang-tidy, reject it).

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/gamedata/Json.h#L74)** · `const Value *find(std::string_view name) const; // the last property with that name`

> the last property with that name
