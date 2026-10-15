# `src/core/pipeline`

Notes moved out of the source files in `src/core/pipeline`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Extraction.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.cpp)

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.cpp#L42-L43)** · `bool renameDir(const QString &from, const QString &to)`

> Renames a folder, retrying for a few seconds: a virus scanner or the
> search indexer briefly holds files that were just written.

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.cpp#L87-L88)** · `QStringLiteral("missiondata/pu_locations"),`

> The mission catalog: the places missions send you, contractor,
> type, faction and reputation track names.

**[Line 94](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.cpp#L94-L95)** · `QStringLiteral("entities/groundvehicles"),`

> The ship loadouts: ground vehicles beside the spaceships, and the
> manufacturers ships and items name.

**[Line 257](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.cpp#L257)** · `const auto dcb = findEntry(archive, [](std::string_view name) { return iendsWith(name, ".dcb"); });`

> The database is Data/Game2.dcb today (Game.dcb in older builds).

**[Line 314](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.cpp#L314)** · `report(QStringLiteral("Replacing the DataForge cache"), 0, 1);`

> Swap the new tree in; the old one is kept until the swap succeeds.

**[Line 351](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.cpp#L351)** · `QDirIterator it(dataForgeRecordsDir(cacheDir), {QStringLiteral("*.xml")}, QDir::Files,`

> A stamp without content (an interrupted first run) is not fresh.

## [`Extraction.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h)

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L17-L21)** · `const QStringList &dataForgeKeepSubpaths();`

> The DataForge subtrees (under libs/foundry/records/) the enhancements
> generator, the mission catalog and the ship loadouts read. Only these go
> into the cache. Smart Citizen's DATAFORGE_KEEP_SUBPATHS, plus the mission
> locations, organizations and types, the reputation factions and scopes,
> the ground vehicles and the manufacturers.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L24-L26)** · `struct P4kStamp`

> Identity of a Data.p4k for freshness checks. Size is what decides: the RSI
> Launcher's verification touches the file's mtime on ordinary launches,
> while a real patch always changes the size of the ~150 GB archive (#209).

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L35)** · `QString key() const; // "size:mtime", stamped next to generated enhancements`

> "size:mtime", stamped next to generated enhancements

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L42)** · `engine::Result<void> extractBaseIni(const engine::p4k::Archive &archive, const QString &baseIniPath);`

> The English global.ini, written to `baseIniPath` and stamped beside it.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L51-L55)** · `engine::Result<DataForgeExtraction> extractDataForge(const engine::p4k::Archive &archive,`

> Rebuilds &lt;cacheDir&gt;/raw/libs/foundry/records from the archive's DataForge
> database: exports the keep subtrees, the tag table and the vehicle
> definitions to a staging folder, swaps it in, applies the patches from
> `patchRoot`, then stamps the cache.
> A failure or cancel leaves the previous cache in place.

**[Line 62](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L62-L64)** · `QString dataForgeTagTablePath(const QString &cacheDir);`

> &lt;cacheDir&gt;/raw/tags.tsv: one "guid&lt;TAB&gt;name&lt;TAB&gt;parent guid" line per tag.
> Tags share the tag database's file, so the record export never writes
> them; caches from before the mission catalog have no table.

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L66)** · `engine::Result<std::size_t> writeTagTable(const engine::forge::DataForge &forge, const QString &path);`

> Writes that table for every Tag record in `forge`; returns the tag count.

**[Line 68](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L68-L71)** · `QString dataForgeVehiclesDir(const QString &cacheDir);`

> &lt;cacheDir&gt;/raw/vehicles: the vehicle implementation XMLs (hardpoints, hull
> parts, variants) as text, file names lower-cased, from
> Data/Scripts/Entities/Vehicles/Implementations/Xml. Caches from before the
> ship loadouts have none.

**[Line 73](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L73)** · `engine::Result<std::size_t> writeVehicleDefinitions(const engine::p4k::Archive &archive, const QString &dir);`

> Writes them to `dir`; returns the file count.

**[Line 76](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L76)** · `bool baseIniIsFresh(const QString &p4kPath, const QString &baseIniPath);`

> True when the file/cache was produced from this exact Data.p4k.

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Extraction.h#L80-L83)** · `engine::Result<QStringList> exportGameData(const engine::p4k::Archive &archive, const QString &outputPath,`

> game_data.json (sc.gamedata's output) from the archive's DataForge
> database. `baseIniPath` resolves display names (empty: prettified ids);
> `overlayPath` backfills vehicle physics from an earlier file; an empty
> `channel` is left out of the JSON. Returns the pass summary lines.

## [`Patcher.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.cpp)

**[Line 151](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.cpp#L151)** · `file = engine::io::RandomAccessFile(); // close before rewriting`

> close before rewriting

## [`Patcher.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.h)

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.h#L11-L25)** · `struct PatchReport`

> Declarative fixes for CIG data bugs, applied to the DataForge cache right
> after extraction (resources/patches/**/*.patch.json):
>
>   { "target": "contracts/.../file.xml",        relative to .../records/
>     "description": "...",
>     "edits": [ { "xpath": ".//Contract[@debugName='X']//Param",
>                  "attribute": "value", "expected": "@old", "set": "@new" } ],
>     "locstring_workarounds": [ { "target": "key", "append_from": "key2",
>                                  "separator": "..." } ] }
>
> An edit only rewrites a value that still equals "expected", so a fix CIG
> ships upstream turns the patch into a no-op instead of being overwritten;
> an edit whose target already holds "set" counts as already applied.
> Patched files are written back in unforge's format. Ports
> dataforge_patcher.py.

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.h#L32)** · `int editsMismatched = 0; // current value was neither "expected" nor "set"`

> current value was neither "expected" nor "set"

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.h#L33)** · `int editsUnmatched = 0;  // the XPath found nothing`

> the XPath found nothing

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.h#L41-L43)** · `struct LocstringWorkaround`

> Appends one loc string's value onto another's, so a contract whose
> Description pointer is wrong in Data.p4k (which the game still reads)
> shows the intended text anyway.

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/pipeline/Patcher.h#L55-L56)** · `int applyLocstringWorkarounds(IniMap &entries, const QList<LocstringWorkaround> &workarounds);`

> Applies the workarounds whose keys are both in `entries`; already-applied
> ones are skipped. Returns how many were applied.
