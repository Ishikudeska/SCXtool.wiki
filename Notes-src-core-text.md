# Notes: `src/core/text`

The comments that used to sit in the source files of `src/core/text`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/text`](Code-src-core-text).

## `IniFile.h`

**[Lines 11–13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniFile.h#L11-L13)** · above `class IniMap`

Key/value pairs in insertion order with hashed lookup: Python dict semantics, which the merge depends on (re-assigning a key keeps its position; "first maximal" tie-breaks follow insertion order).

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniFile.h#L31)** · in `class IniMap`, above `const QList<Entry> &entries() const { return entries_; }`

Insertion order.

**[Lines 41–46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniFile.h#L41-L46)** · above `IniMap parseIni(const QString &text, bool stripValues = true);`

Smart Citizen's parse\_ini\_file over already-decoded text: one key=value per line, split on the first '='; blank lines, ';' comments and lines without '=' are skipped. Keys are stripped and lose any ",metadata" suffix ("key,P" -> "key"). Values are stripped too, unless `stripValues` is false: user.ini must round-trip verbatim because a single-space favourite prefix is meaningful there (#100). Lines split on '\\n' only (not U+2028 etc.).

**[Lines 49–50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniFile.h#L49-L50)** · above `IniMap loadIni(const QString &path, bool stripValues = true);`

Reads `path` (encoding-tolerant, see IniText) and parses it. A missing or unreadable file yields an empty map.

**[Line 53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniFile.h#L53)** · above `QString formatIni(const IniMap &map);`

The "key=value" text for `map`, one line each, '\\n' line ends.

**[Lines 56–57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniFile.h#L56-L57)** · above `bool writeIniFile(const QString &path, const IniMap &map);`

Writes UTF-8 without BOM and CRLF line ends, which is what Smart Citizen's Windows text-mode writes produce for user.ini and the enhancement INIs.

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniFile.h#L60)** · above `QByteArray toCrlfUtf8(const QString &text);`

Encodes text for a Windows text-mode write: '\\n' becomes "\\r\\n".

## `IniText.cpp`

**[Line 10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.cpp#L10)** · above `constexpr char16_t kCp1252High[32] = {`

Windows-1252 0x80..0x9F. 0x81, 0x8D, 0x8F, 0x90 and 0x9D are undefined.

## `IniText.h`

In `enum class IniEncoding`:

| Line | Code | Note |
|---|---|---|
| [11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.h#L11) | `Utf8,` | clean UTF-8 (a leading BOM is dropped) |
| [12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.h#L12) | `Utf8Repaired,` | UTF-8 with a few corrupt bytes, each replaced by U+FFFD |
| [13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.h#L13) | `Windows1252,` | not UTF-8 at all; decoded as ANSI |

**[Line 20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.h#L20)** · in `struct IniText`, on `int replaced = 0;`

U+FFFD characters introduced by a repair

**[Lines 23–32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.h#L23-L32)** · above `IniText decodeIniText(const QByteArray &bytes);`

Decodes INI bytes the way Smart Citizen's read\_ini\_text does (#251). Clean UTF-8 is the norm. A file that isn't must be one of two things, and they need opposite fallbacks, so the choice is made by measuring:

- a few corrupt bytes in otherwise valid UTF-8: decode as UTF-8 with replacement, so only the bad bytes degrade (a cp1252 decode would turn every legitimate "é" into "Ã©");
- a genuinely ANSI (Windows-1252) file: nearly every high byte is invalid UTF-8, so decode it as cp1252 instead.

Rule: if the replacement count is at most half the number of high bytes, it is repaired UTF-8.

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.h#L35)** · above `std::optional<IniText> readIniText(const QString &path);`

Reads and decodes a file; nothing if it can't be read.

**[Lines 38–39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/IniText.h#L38-L39)** · above `QString decodeWindows1252(QByteArrayView bytes);`

Windows-1252 to Unicode (undefined bytes become U+FFFD, as Python's errors="replace" does).

## `PyFormat.cpp`

**[Lines 18–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.cpp#L18-L19)** · above `bool digitPart(QStringView s, qsizetype &i, std::string &out)`

digitpart: digit (\["\_"\] digit)\*. Appends the digits to `out` and advances `i`; false when there is no digit at `i`.

**[Line 91](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.cpp#L91)** · in `toFloat`, on `if (ec == std::errc::result_out_of_range)`

Python rounds to inf / 0

**[Line 119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.cpp#L119)** · in `repr`, above `char buf[64];`

Shortest digits in scientific form: "-d.ddde+XX".

**[Line 130](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.cpp#L130)** · in `repr`, on `const int decpt = exponent + 1;`

value = 0.DIGITS x 10^decpt

**[Line 163](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.cpp#L163)** · in `round`, on `return std::fmod(floor, 2.0) == 0 ? floor : floor + 1;`

ties to even

## `PyFormat.h`

**[Lines 8–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L8-L10)** · above `namespace core::py {`

Python number semantics the enhancements generator's text depends on: float()/int() parsing, repr() of floats, round(), and the format specs the generator uses ("{:,}", "{:,.1f}", "{:+.0f}", ...).

**[Lines 13–14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L13-L14)** · above `std::optional<double> toFloat(QStringView s);`

float(s): surrounding whitespace allowed, "inf"/"nan" accepted, digit groups may use single underscores. Nothing for anything else.

**[Line 16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L16)** · above `std::optional<qint64> toInt(QStringView s);`

int(s) for a base-10 string.

**[Line 19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L19)** · above `QString repr(double v);`

repr(float): shortest round-trip digits, "1.0", "1e+16", "1.5e-05".

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L22)** · above `double round(double v);`

round(v): to the nearest integer, ties to even.

**[Line 25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L25)** · above `QString fixed(double v, int decimals, bool thousands = false, bool plus = false);`

format(v, ".{decimals}f") with optional "," grouping and "+" sign.

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L27)** · above `QString integer(qint64 n, bool thousands = false);`

format(n, ",") / str(n) for an int.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L29)** · above `QString groupedRepr(double v);`

format(v, ",") for a float: repr() with the integer digits grouped.

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyFormat.h#L32)** · above `QString groupThousands(const QString &number);`

"1234567" -> "1,234,567": digits before any '.', after any sign.

## `PyJson.h`

**[Lines 8–11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyJson.h#L8-L11)** · above `QString jsonString(QStringView s, bool ensureAscii);`

A JSON string literal exactly as Python's json.dumps writes it: \\" \\\\ \\n \\r \\t \\b \\f, other control characters as \\u00XX, and with `ensureAscii` every character outside ' '..'\~' as \\uXXXX (surrogate pairs for astral characters). Used where Smart Citizen hashes or stores json.dumps output.

## `PyText.cpp`

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.cpp#L66)** · in `less`, above `const auto rank = [](QChar c) { return c.isSurrogate() ? 0x10000 + c.unicode() : c.unicode() + 0; };`

Surrogates encode code points above every other BMP character.

**[Line 111](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.cpp#L111)** · in `rePattern`, above `if (i + 1 < pattern.size() && pattern[i + 1] == u'^')`

A leading '\]' (or "^\]") is a literal member.

## `PyText.h`

**[Lines 7–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L7-L9)** · above `namespace core::py {`

Python string semantics the Smart Citizen output depends on. Where Python and Qt disagree (what counts as whitespace, how strip() works), the Python behaviour wins so ported code produces the same text.

**[Lines 12–13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L12-L13)** · above `bool isSpace(QChar c);`

str.isspace() for one character: Unicode whitespace plus the C0 separators U+001C..U+001F that Python also counts.

**[Line 16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L16)** · above `QString strip(QStringView s);`

str.strip() / lstrip() / rstrip() with no argument.

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L21)** · above `QStringView rstrip(QStringView s, QChar c);`

str.rstrip(chars) for a single character.

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L24)** · above `qsizetype len(QStringView s);`

len(): code points, not UTF-16 units.

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L27)** · above `bool less(QStringView a, QStringView b);`

str &lt; str: code point order (UTF-16 order differs above U+D7FF).

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L30)** · above `QString capitalize(QStringView s);`

str.capitalize() and str.title().

**[Lines 34–35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L34-L35)** · above `inline const QString kReSpace = QStringLiteral(R"([\s\x{1c}-\x{1f}\x{85}])");`

What Python's re module means by \\s in a str pattern, for use inside a QRegularExpression with UseUnicodePropertiesOption.

**[Lines 38–40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/text/PyText.h#L38-L40)** · above `QString rePattern(const QString &pattern);`

`pattern` as Python's re reads it: \\s, \\d and \\w over Unicode (\\s also takes the C0 separators Python counts as space), inside or outside a character class.
