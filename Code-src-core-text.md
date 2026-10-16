# `src/core/text`

Text handling the rest of `core` builds on: reading and writing INI files, and reproducing Python's behaviour wherever ported code depends on it.

Why the Python helpers exist: much of `core` is a port of Smart Citizen's Python code, and its output must match the original byte for byte. Python and Qt disagree on details (what counts as whitespace, how floats print, how `round` breaks ties, how strings compare above U+D7FF). Ported code calls these helpers instead of the Qt equivalents, so the Python behaviour wins. If you're tempted to "simplify" a `py::strip` to `QString::trimmed`, don't: the parity tests will catch the difference.

Source: [`src/core/text`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/text)

Notes: [the comments that used to be in these files](Notes-src-core-text), each linked to the line it described.

## `IniFile.h` / `IniFile.cpp`

The INI model used everywhere strings are handled.

**`IniMap`** is an ordered map of key to value with hashed lookup. It behaves like a Python `dict`, which the merge depends on:

- Iteration is in insertion order.
- Re-assigning an existing key keeps its original position.
- Ties broken by "the first maximal value" follow insertion order.

`insert`, `remove`, `find` (a pointer, null when absent), `value`, `contains` and `entries()` cover the uses.

**Reading and writing**

- `parseIni(text, stripValues)` is Smart Citizen's `parse_ini_file`: one `key=value` per line, split on the first `=`. Blank lines, `;` comments and lines without `=` are skipped. Keys are stripped and lose any `,metadata` suffix (`key,P` becomes `key`). Lines split on `\n` only, never on other Unicode line separators.
- Values are stripped too, except when `stripValues` is false. `user.ini` must round-trip exactly, because a favourite prefix of a single space is meaningful there (issue #100).
- `loadIni(path)` reads a file with encoding detection (see `IniText`) and parses it; an unreadable file gives an empty map.
- `formatIni(map)` and `writeIniFile(path, map)` write `key=value` lines. Files are written as UTF-8 **without** a BOM and with CRLF line ends (`toCrlfUtf8`), which is what Smart Citizen's Windows text-mode writes produced for `user.ini` and the enhancement INIs.

The game's own `global.ini` has stricter needs (a BOM, `base.ini`'s line order); that's `apply/GameFile`.

## `IniText.h` / `IniText.cpp`

Decoding INI bytes whose encoding isn't guaranteed, as Smart Citizen's `read_ini_text` does (issue #251). Files are normally clean UTF-8 (a leading BOM is dropped). When they aren't, there are two very different cases that need opposite fixes:

- **A few corrupt bytes in otherwise valid UTF-8**: decode as UTF-8 and replace only the bad bytes with U+FFFD. Decoding as Windows-1252 instead would turn every legitimate `é` into `Ã©`.
- **A genuinely ANSI (Windows-1252) file**: nearly every high byte is invalid UTF-8, so decode the whole file as Windows-1252.

The rule that picks between them: if the replacement count is at most half the number of high bytes, the file is treated as repaired UTF-8. `IniText` reports which case applied (`IniEncoding`) and how many replacements were made, so callers can log it. `decodeWindows1252` maps undefined bytes to U+FFFD, as Python's `errors="replace"` does.

## `PyText.h` / `PyText.cpp`

Python's string semantics, in namespace `core::py`:

- `isSpace`: Python's whitespace, which includes the C0 separators U+001C to U+001F.
- `strip`, `lstrip`, `rstrip` with Python's definition of whitespace, and `rstrip(s, ch)` for one character.
- `len`: code points, not UTF-16 units.
- `less`: code-point order; UTF-16 order differs for characters above U+D7FF.
- `capitalize`, `title`: Python's casing rules.
- `rePattern(pattern)` and `re(pattern)`: build a `QRegularExpression` that means what the pattern meant in Python's `re`. `\s`, `\d` and `\w` are Unicode-aware there, and `\s` also matches the C0 separators. `kReSpace` is Python's `\s` as a character class.

## `PyFormat.h` / `PyFormat.cpp`

Python's number semantics, which the generated stat text depends on:

- `toFloat` and `toInt`: `float()` and `int()` parsing, including whitespace, `inf`/`nan`, and `_` digit separators.
- `repr(double)`: the shortest digits that round-trip, as Python prints floats: `1.0`, `1e+16`, `1.5e-05`.
- `round`: to the nearest integer, ties to even (`round(2.5) == 2`).
- `fixed(v, decimals, thousands, plus)`: `format(v, ",.1f")`, `"{:+.0f}"` and similar.
- `integer(n, thousands)`, `groupedRepr(v)`, `groupThousands(text)`: `format(n, ",")` for ints and floats.

## `PyJson.h` / `PyJson.cpp`

`jsonString(s, ensureAscii)`: a JSON string literal exactly as Python's `json.dumps` writes it, including `\u00XX` for control characters and, with `ensureAscii`, `\uXXXX` (surrogate pairs above the BMP) for everything outside printable ASCII. Used where Smart Citizen stored or hashed `json.dumps` output: Tag Builder configs in the settings, the owned-blueprints list, blueprint exports. `jsonBool` gives `true`/`false`.
