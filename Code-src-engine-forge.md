# `src/engine/forge`

DataForge is the game's database: one binary file (`Game2.dcb` inside `Data.p4k`) holding every ship, item, mission, commodity and blueprint record. This folder reads it and converts records to XML exactly as unforge does, producing the **DataForge cache** that the enhancements generator, the mission catalog and the loadout catalog all read.

Source: [`src/engine/forge`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/forge)

Notes: [the comments that used to be in these files](Notes-src-engine-forge), each linked to the line it described.

## `DataForge.h` / `DataForge.cpp`

`DataForge::load(bytes)` parses a `.dcb` held in memory and keeps it there, reading values in place. A port of unforge's `DataForge` for non-legacy files, version 5 and later (LIVE is version 8). Once loaded it's immutable, so many threads can read it at once.

What's in the file, and the types that describe it:

- **Struct definitions** (`StructDef`): named record types with a parent (inheritance), a property list and a record size. `structProperties(i)` returns all properties of a struct **including inherited ones, root ancestor first**, which is the order unforge writes them.
- **Property definitions** (`PropertyDef`): name, `DataType` (booleans, integers, floats, strings, locale keys, GUIDs, enums, nested classes, strong and weak pointers, references) and `Conversion` (a single attribute, or one of three kinds of array).
- **Data mappings**: where each struct's instances live in the data section (`instanceOffset(struct, variant)`).
- **Records** (`RecordDef`): the named, file-backed entries such as `libs/foundry/records/entities/scitem/ships/...xml`, each an instance of a struct with a GUID.
- **Value pools** (`Pool`): arrays of every value type, which array properties index into (`poolEntry(pool, index)`).
- **Text and blob tables**: Latin-1 C-strings (`text(offset)`, `blob(offset)`).

Lookups mirror unforge's maps: `recordByPath` and `recordByGuid` (when several records share a path or GUID, the **last** one wins), and `fileRecords()`, the one record unforge writes per distinct file path, in order of first appearance.

Struct and property names are converted to UTF-8 at load time, along with whether .NET's `XmlDocument` would accept each as an element or attribute name (`structNameValid`, `propertyNameValid`). unforge failed on invalid names, and that failure text ends up in the cache.

## `RecordBuilder.h` / `RecordBuilder.cpp`

`RecordBuilder::build(index, tree)` turns one record into an `xml::XmlTree` the way unforge's `ReadRecordByPathAsXml` does: the same property order, pruning of empty nodes, pointer and reference handling, depth limits and error text. It returns `XmlTree::kNone` when the record renders empty, which unforge skips.

`BuildOptions` holds unforge's limits:

| Option | Default | Meaning |
|---|---|---|
| `maxPointerDepth` | 100 | How deep strong pointers are followed into other records |
| `maxReferenceDepth` | 1 | References beyond this stay as GUID strings rather than being inlined |
| `maxNodes` | 10,000 | Children per struct and elements per array |
| `nullArrayErrors` | on | Reproduce a bug in the unforge build Smart Citizen bundled |

About `nullArrayErrors`: that unforge build threw on a null pointer inside an array and wrote the .NET exception text, stack trace included, into the XML as an element. To keep the cache byte-identical, `RecordBuilder` writes the same text (the `kArrayFrame` / `kValueFrame` / `kStructFrame` strings in the `.cpp`). Turning it off skips null entries, as upstream unp4k does now.

A builder isn't thread-safe; use one per thread over a shared `DataForge`. `writeRecordXml(builder, tree, index, out)` builds a record and serializes it with `xml::writeDotNet`.

## `Exporter.h` / `Exporter.cpp`

Writes many records to disk as XML files, in parallel.

- `selectRecords(forge, include)` picks the records unforge's `Save()` would write (one per distinct path, last record wins), filtered by `include`. The app's filter is `core/pipeline`'s list of kept subtrees, so only what the app reads is written.
- `exportRecords(forge, outRoot, options)` writes each to `<outRoot>/<record path>` using one `RecordBuilder` per thread (`engine::parallelFor`), reporting progress and honouring cancellation. Records that render empty are counted as skipped; failures are collected rather than aborting the run.
- Files are written in place, so callers point `outRoot` at a staging folder and swap it in when the export succeeds. `core/pipeline/Extraction` does this, so a cancelled extraction never leaves a half-built cache.

## `DotNetFormat.h` / `DotNetFormat.cpp`

Formats numbers and GUIDs exactly as .NET Core 3.0+ does for `$"{value}"` under the invariant culture, because unforge formatted every value that way.

- `formatSingle` / `formatDouble` use the shortest digits that round-trip, laid out like .NET's `Number.FormatGeneral`: plain decimal, unless the exponent exceeds the digit count (or 9 for float, 17 for double) or the value is below 1e-4, in which case scientific notation `d.dddE+XX`. Examples: `161410900`, `1.093429E+09`, `1E-05`, `-0`.
- `formatGuid` writes `System.Guid`'s "D" format in lower case from DataForge's on-disk byte order, where the first three groups are stored little-endian and the last eight bytes reversed.

Also used by `gamedata`'s JSON writer and the extraction code. Tested in `tests/engine/tst_dotnetformat.cpp` against values captured from .NET.
