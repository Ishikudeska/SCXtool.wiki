# Notes: `src/core/merge`

The comments that used to sit in the source files of `src/core/merge`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/merge`](Code-src-core-merge).

## `Merger.cpp`

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.cpp#L13)** · above `constexpr std::array kComponentCodes = {u"shld", u"powr", u"cool", u"qdrv",`

Order matters: the replacements run in this sequence, as in the Python.

**[Line 41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.cpp#L41)** · in `canonicalItemKey`, above `const QStringList parts = k.split(u'_', Qt::SkipEmptyParts);`

Collapse runs of '\_' and drop leading/trailing ones.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.cpp#L48)** · in `syncKeyVariants`, above `QHash<QString, qsizetype> groupIndex;`

canonical form -> variants, both in first-seen order

**[Line 75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.cpp#L75)** · in `syncKeyVariants`, above `const QString *best = nullptr;`

Python's max(): the first of the longest.

## `Merger.h`

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.h#L13)** · above `using SourceMap = std::map<QString, IniMap>;`

Named sources ("global", "enhancements", "user", ...) keyed by name.

**[Lines 16–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.h#L16-L17)** · above `IniMap mergeSourcesByHierarchy(const SourceMap &sources, const QStringList &hierarchy,`

Merges sources in hierarchy order (later wins), then `userOverrides` on top, then syncs item\_Name\*/item\_Desc\* key variants.

**[Lines 21–25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.h#L21-L25)** · above `void syncKeyVariants(IniMap &merged, const QSet<QString> &userEditedKeys = {});`

Makes variants of the same item key agree, e.g. item\_Name\_QDRV\_RSI\_S02\_Hemera and item\_nameQDRV\_RSI\_S02\_Hemera\_SCItem. Only item\_Name\*/item\_Desc\* keys take part (#255: across the whole table, unrelated keys such as Stanton2 and Stanton\_2 collide). The longest value wins, first in insertion order on ties, except that a user-edited variant always beats unedited ones.

**[Lines 28–29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/Merger.h#L28-L29)** · above `QString canonicalItemKey(const QString &key);`

The form two variant keys share: "\_SCItem" dropped, lower-cased, underscores removed, then '\_' put back before component codes.

## `SourceLoader.cpp`

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L48)** · in `loadSources`, on `loadIni(files.userIni, false);`

`/*stripValues=*/` labelled the argument after it.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L48)** · in `loadSources`, on `loadIni(files.userIni, false);`

a space favourite prefix must survive (#100)

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L60)** · in `statusFromSource`, on `return EntryStatus::New;`

only the user has it

**[Line 62](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L62)** · in `statusFromSource`, on `return EntryStatus::New;`

only the enhancements have it (found in DataForge)

**[Line 69](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L69)** · in `statusFromSource`, on `return EntryStatus::Modified;`

some other higher-priority source

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L87)** · in `buildEntries`, above `const IniMap baseMerged = mergeSourcesByHierarchy(loaded.sources, baseHierarchy, nullptr);`

Merge without the user layer, so originalValue is the pre-edit baseline.

**[Line 90](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L90)** · in `buildEntries`, above `QHash<QString, QString> origin;`

The last base source holding each key.

**[Line 103](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.cpp#L103)** · in `buildEntries`, above `if (key.startsWith(u"vehicle_name", Qt::CaseInsensitive) && key.contains(u"_short"))`

Short ship names (vehicle\_Name\*\_short) are not editable rows.

## `SourceLoader.h`

**[Line 17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L17)** · above `struct SourceFiles`

Where the sources live for the active channel and language.

In `struct SourceFiles`:

| Line | Code | Note |
|---|---|---|
| [20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L20) | `QString baseIni;` | the "global" source (base.ini) |
| [21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L21) | `QString enhancementsDir;` | folder holding the \*\_enhancements.ini files |
| [22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L22) | `QStringList enhancementFileIds;` | enabled files, e.g. "ship\_descs" (see enhancements::files()) |
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L23) | `QString userIni;` | the "user" source; may not exist yet |

In `struct LoadedSources`:

| Line | Code | Note |
|---|---|---|
| [29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L29) | `QStringList hierarchy;` | "global", then "enhancements", then "user" |
| [30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L30) | `QHash<QString, QString> enhancementCategories;` | enhancement key -> table category |
| [31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L31) | `QStringList problems;` | e.g. base.ini missing |

**[Lines 34–36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L34-L36)** · above `LoadedSources loadSources(const SourceFiles &files);`

Reads base.ini, the enabled enhancement INIs (combined into one "enhancements" source, later files winning) and user.ini (values kept verbatim).

**[Lines 39–41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L39-L41)** · above `QList<StringEntry> buildEntries(const LoadedSources &loaded, const IniMap *userOverrides = nullptr);`

The strings table: one entry per key in the merged base sources plus any key only the user has, with status and category. `userOverrides` replaces the "user" source when given and non-empty.

**[Line 44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/merge/SourceLoader.h#L44)** · above `EntryStatus statusFromSource(const QString &source, const QString &baseSource, bool keyInBase,`

Status of a key whose value did not come from a user edit.
