# `src/core/merge`

Notes moved out of the source files in `src/core/merge`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Merger.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.cpp)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.cpp#L13)** · `constexpr std::array kComponentCodes = {u"shld", u"powr", u"cool",  u"qdrv",`

> Order matters: the replacements run in this sequence, as in the Python.

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.cpp#L41)** · `const QStringList parts = k.split(u'_', Qt::SkipEmptyParts);`

> Collapse runs of '_' and drop leading/trailing ones.

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.cpp#L48)** · `QHash<QString, qsizetype> groupIndex;`

> canonical form -&gt; variants, both in first-seen order

**[Line 75](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.cpp#L75)** · `const QString *best = nullptr;`

> Python's max(): the first of the longest.

## [`Merger.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.h#L13)** · `using SourceMap = std::map<QString, IniMap>;`

> Named sources ("global", "enhancements", "user", ...) keyed by name.

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.h#L16-L18)** · `IniMap mergeSourcesByHierarchy(const SourceMap &sources, const QStringList &hierarchy,`

> Merges sources in hierarchy order (later wins), then `userOverrides` on
> top, then syncs item_Name*/item_Desc* key variants. Ports
> merge_sources_by_hierarchy.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.h#L22-L26)** · `void syncKeyVariants(IniMap &merged, const QSet<QString> &userEditedKeys = {});`

> Makes variants of the same item key agree, e.g. item_Name_QDRV_RSI_S02_Hemera
> and item_nameQDRV_RSI_S02_Hemera_SCItem. Only item_Name*/item_Desc* keys
> take part (#255: across the whole table, unrelated keys such as Stanton2
> and Stanton_2 collide). The longest value wins, first in insertion order on
> ties, except that a user-edited variant always beats unedited ones.

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/Merger.h#L29-L30)** · `QString canonicalItemKey(const QString &key);`

> The form two variant keys share: "_SCItem" dropped, lower-cased,
> underscores removed, then '_' put back before component codes.

## [`SourceLoader.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp)

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L48)** · `loadIni(files.userIni, /*stripValues=*/false); // a space favourite prefix must survive (#100)`

> stripValues=

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L48)** · `loadIni(files.userIni, /*stripValues=*/false); // a space favourite prefix must survive (#100)`

> a space favourite prefix must survive (#100)

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L60)** · `return EntryStatus::New; // only the user has it`

> only the user has it

**[Line 62](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L62)** · `return EntryStatus::New; // only the enhancements have it (found in DataForge)`

> only the enhancements have it (found in DataForge)

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L69)** · `return EntryStatus::Modified; // some other higher-priority source`

> some other higher-priority source

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L87)** · `const IniMap baseMerged = mergeSourcesByHierarchy(loaded.sources, baseHierarchy, nullptr);`

> Merge without the user layer, so originalValue is the pre-edit baseline.

**[Line 90](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L90)** · `QHash<QString, QString> origin;`

> The last base source holding each key.

**[Line 103](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.cpp#L103)** · `if (key.startsWith(u"vehicle_name", Qt::CaseInsensitive) && key.contains(u"_short"))`

> Short ship names (vehicle_Name*_short) are not editable rows.

## [`SourceLoader.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h)

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L17)** · `struct SourceFiles`

> Where the sources live for the active channel and language.

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L20)** · `QString baseIni;                // the "global" source (base.ini)`

> the "global" source (base.ini)

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L21)** · `QString enhancementsDir;        // folder holding the *_enhancements.ini files`

> folder holding the *_enhancements.ini files

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L22)** · `QStringList enhancementFileIds; // enabled files, e.g. "ship_descs" (see enhancements::files())`

> enabled files, e.g. "ship_descs" (see enhancements::files())

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L23)** · `QString userIni;                // the "user" source; may not exist yet`

> the "user" source; may not exist yet

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L29)** · `QStringList hierarchy;                         // "global", then "enhancements", then "user"`

> "global", then "enhancements", then "user"

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L30)** · `QHash<QString, QString> enhancementCategories; // enhancement key -> table category`

> enhancement key -&gt; table category

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L31)** · `QStringList problems;                          // e.g. base.ini missing`

> e.g. base.ini missing

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L34-L37)** · `LoadedSources loadSources(const SourceFiles &files);`

> Reads base.ini, the enabled enhancement INIs (combined into one
> "enhancements" source, later files winning) and user.ini (values kept
> verbatim). Ports load_sources_from_settings without the retired URL
> sources and language-overlay files.

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L40-L42)** · `QList<StringEntry> buildEntries(const LoadedSources &loaded, const IniMap *userOverrides = nullptr);`

> The strings table: one entry per key in the merged base sources plus any
> key only the user has, with status and category. Ports load_source_files.
> `userOverrides` replaces the "user" source when given and non-empty.

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/merge/SourceLoader.h#L45)** · `EntryStatus statusFromSource(const QString &source, const QString &baseSource, bool keyInBase,`

> Status of a key whose value did not come from a user edit.
