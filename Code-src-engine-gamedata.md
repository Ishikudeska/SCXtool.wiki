# `src/engine/gamedata`

Builds `game_data.json`: weapons, ship armor, vehicles (hardpoints, armor and physics) and missile racks, in the shape the battlestations tool reads. This is a port of `sc.gamedata` from Osiris DevWorks' odw-fast-unp4k (its `Program.cs` and extractor classes). It makes the same passes over the same records and writes the same numbers, key order and .NET formatting, so the file matches the C# tool's output.

The P4K Explorer's "Export game data" and `scxtool gamedata` use it.

Source: [`src/engine/gamedata`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/gamedata)

Notes: [the comments that used to be in these files](Notes-src-engine-gamedata), each linked to the line it described.

## `GameData.h` / `GameData.cpp`

`buildGameDataJson(forge, options, log)` returns the JSON text (CRLF line ends, a trailing newline, no BOM).

`Options` mirrors the C# tool's command line:

| Field | C# flag | Effect |
|---|---|---|
| `channel` | `--channel` | Written into the JSON; left out when unset |
| `baseIniPath` | `--base-ini` | Localization for display names. Without it, names fall back to prettified record ids |
| `overlayPath` | `--overlay` | An earlier `game_data.json` to backfill vehicle physics from |
| `generatedAt` | | Timestamp; empty means now, in .NET's round-trip format |

`log` receives the same per-pass count lines the C# tool prints.

Inside the `.cpp`, sections follow the C# source files they port:

- **Models** (`Models.cs`): damage, resistances, weapons, armor, hardpoint slots, vehicles, racks.
- **Name resolution** (`XmlHelpers.cs`): finding an item's localization key and prettifying entity ids when there is no name.
- **The passes**: weapons (including pellet counts and missiles), ship armor, missile racks.
- **Vehicles** (`VehicleExtractor.cs`, `PhysicsAggregator.cs`): walking each ship's default loadout into slots with sizes and labels, and collapsing missile racks into a single slot.
- **Overlay** (`OverlayApplier.cs`): copying physics from an earlier file into vehicles that lack it.
- **Output**: writing each model with `json::Writer` in the C# property order.

A second overload takes a `RecordSource` (a path list plus a function to build a record) instead of a `DataForge`, so tests can feed hand-built records.

## `Json.h` / `Json.cpp`

- `json::Writer` reproduces `System.Text.Json`'s `Utf8JsonWriter` with indented output and relaxed escaping: two-space indent, `"key": value`, CRLF, numbers formatted as .NET does. Callers write keys in the order the C# properties are declared; `field(name, optional)` skips unset values the way the C# serializer skips nulls.
- `json::parse` and `json::Value` are a small reader, just enough to read an overlay file. Objects keep their members in document order, and `find` returns the **last** member with a name, as .NET does.

## `DotNet.h` / `DotNet.cpp`

The .NET behaviours the output depends on:

- `parseDouble`, `parseInt32`: `TryParse` with the invariant culture.
- `round(value, decimals)`: `Math.Round`, half to even.
- `trim`, `trimEnd`, `isWhiteSpace`: .NET's definition of whitespace, over UTF-8.
- `compareOrdinal`: UTF-16 code-unit order.
- `compareCulture`: `String.Compare` under the invariant culture, which is ICU root collation at tertiary strength.
- `introSort`: `List<T>.Sort`'s exact algorithm. Equal elements end up in an order specific to that algorithm, and the output depends on it, so `std::sort` won't do.
- `utcNowRoundTrip`: `DateTime.UtcNow.ToString("o")`.

**Platform note.** `compareCulture` loads Windows' own `icu.dll` (Windows 10 1903 and later), the library .NET uses. Where it isn't available, including on Linux, it falls back to a case-insensitive-then-ordinal order. That's close but not identical, so `game_data.json` built on Linux can list some names in a slightly different order than the C# tool does.
