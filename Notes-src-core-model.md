# Notes: `src/core/model`

The comments that used to sit in the source files of `src/core/model`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/model`](Code-src-core-model).

## `Enhancements.h`

**[Lines 10–11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/Enhancements.h#L10-L11)** · above `struct File`

One generated INI. Order matters: the files are read in this order and a key found in two of them takes the later file's value and category.

In `struct File`:

| Line | Code | Note |
|---|---|---|
| [14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/Enhancements.h#L14) | `const char *id;` | "ship\_descs" |
| [15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/Enhancements.h#L15) | `const char *fileName;` | "ships\_desc\_enhancements.ini" |

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/Enhancements.h#L18)** · above `struct Category`

One user-facing toggle on the Enhancements page and the files it controls.

In `struct Category`:

| Line | Code | Note |
|---|---|---|
| [21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/Enhancements.h#L21) | `const char *id;` | "ship\_items" |
| [22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/Enhancements.h#L22) | `QString label;` | table category, e.g. "Ship Items" |

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/Enhancements.h#L29)** · above `QString categoryLabelForFile(const QString &fileId);`

The category label a file's keys are shown under, or empty if unknown.

## `StringEntry.cpp`

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.cpp#L21)** · above `constexpr std::array kMissionPrefixes = {`

Mission-source prefixes, compared against the lower-cased key.

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.cpp#L61)** · above `bool hasComponentPrefix(QStringView lower)`

item\_name / item\_desc, optionally "\_", then a ship component code and "\_".

**[Line 90](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.cpp#L90)** · in `computeCategory`, above `if (l.endsWith(u"_vehiclename") || l.endsWith(u"_vehicledesc") || l.endsWith(u"_vehiclenameshort"))`

Wikelo ship mods (TheCollector\_ShipMod\_\*\_VehicleName and friends).

**[Lines 101–102](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.cpp#L101-L102)** · in `computeCategory`, above `const QStringView after = QStringView(key).sliced(9);`

The case of what follows item\_Name/item\_Desc tells the domain: uppercase is a ship item (item\_NameBEHR\_...), lowercase FPS gear.

## `StringEntry.h`

**[Lines 8–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L8-L10)** · above `namespace category {`

Category names shown in the strings table. kMissions is also a gate: the blueprint scan only reads entries carrying exactly this category, so it is an internal token and never translated.

In `enum class EntryStatus`:

| Line | Code | Note |
|---|---|---|
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L23) | `Unmodified,` | stock base.ini text |
| [24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L24) | `Modified,` | the user set a custom value |
| [25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L25) | `Enhanced,` | produced by the enhancements generator |
| [26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L26) | `New,` | not in the stock base.ini at all |

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L29)** · on `QString statusName(EntryStatus status);`

"Unmodified", "Modified", ...

**[Lines 31–32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L31-L32)** · above `QString extractCategory(const QString &key);`

Smart Citizen's StringEntry.extract\_category: the table category for a loc key, from its prefix and shape. Memoized; thread-safe.

**[Lines 35–37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L35-L37)** · above `bool hasFpsWeaponWord(QStringView lowerKey);`

Key-shape tests the category rules share with the blueprint classifier: FPS weapon tokens ("\_rifle\_", ...), armour/gear tokens ("helmet", ...) in a lower-cased key, and a ship-weapon size designator (\_S2, \_XL, \_L-2).

**[Lines 42–43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L42-L43)** · above `bool isShipNameKey(QStringView key);`

A ship/vehicle NAME key (as opposed to a description in the same category). Only names take the favourite prefix and ASOP sort order (#329).

**[Line 49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L49)** · in `struct StringEntry`, on `QString sourceFile;`

the base source that supplied the value ("global", "enhancements", "user")

In `struct StringEntry`:

| Line | Code | Note |
|---|---|---|
| [51](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L51) | `QString originalValue;` | merged baseline from the sources, before user edits |
| [52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L52) | `QString customValue;` | the user's edit, or empty |

**[Lines 57–59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringEntry.h#L57-L59)** · in `struct StringEntry`, above `bool isFavoritableShip() const { return category == category::kShips && isShipNameKey(key); }`

Favourite prefix and sort order apply only to Ships-category name rows. The stored category is the authority: enhancement keys get their category from the file they came from, not the key shape.

## `StringTable.cpp`

**[Line 55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.cpp#L55)** · in `withSortOrder`, on `return customValue;`

int() would raise; the editor rejects it

**[Line 57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.cpp#L57)** · in `withSortOrder`, on `n < 0 ? QString::number(n) : QStringLiteral("%1").arg(n, 2, 10, QLatin1Char('0'));`

{:02d}

**[Lines 95–96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.cpp#L95-L96)** · in `filterEntryIndices`, above `auto columnContains = [&](const StringEntry &e, int column, const QString &needle) {`

Case-insensitive search of the stored text: a refilter runs on the GUI thread over \~90k rows, too many to lower-case a copy of each value.

**[Lines 178–179](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.cpp#L178-L179)** · in `groupSortKey`, above `constexpr auto ci = Qt::CaseInsensitive;`

Each pattern needs a literal its guard tests first: a grouped sort runs this for every row, and most keys match none of them.

**[Lines 226–228](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.cpp#L226-L228)** · in `sortIndices`, above `using Key = std::tuple<int, QString, QString, int>;`

(int, text, text, int) covers every key shape the Python builds. Keys are stored by position and a permutation sorted, so each comparison is two array reads rather than two hash lookups.

## `StringTable.h`

Sections: favourites and ASOP sort order on ship names · filtering · sorting · preview

**[Lines 16–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L16-L18)** · above `namespace core::table {`

The String Editor's table logic, without Qt widgets: columns, the favourite/sort-order prefixes on ship names, filtering, grouped sorting and the preview pane's HTML.

### favourites and ASOP sort order on ship names

**[Lines 36–38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L36-L38)** · above `QString sortOrder(const QString &customValue, const QString &favoritePrefix);`

The "NN" sort order after an optional favourite prefix ("\*05-Avenger"), or "". The "-" is required, so names starting with digits (300i) never read as an order.

**[Lines 41–43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L41-L43)** · above `QString withSortOrder(const QString &customValue, const QString &originalValue, const QString &favoritePrefix,`

`customValue` with its order set to `order` ("" clears; "5" pads to "05"). The favourite prefix stays first. Collapses to "" when the result is just the original name.

**[Lines 49–52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L49-L52)** · above `bool toggleFavorite(StringEntry &entry, const QString &favoritePrefix);`

Adds or removes the favourite prefix (toggle\_favorite). Adding needs a ship/vehicle name row; removing works on any row that carries the prefix (pre-#329 builds let other Ships rows be starred). Returns false when the row can't be toggled.

**[Line 55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L55)** · above `void setCustomValue(StringEntry &entry, const QString &value);`

Sets a user edit the way the table's inline editor does.

### filtering

In `struct FilterCriteria`:

| Line | Code | Note |
|---|---|---|
| [62](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L62) | `std::array<QString, ColumnCount> columnText;` | case-insensitive substrings; empty = no filter |
| [63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L63) | `QString searchText;` | case-insensitive substring of the key or any value; empty = no filter |

**[Line 65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L65)** · in `struct FilterCriteria`, on `QString status = QStringLiteral("All");`

statusName() or "All"

**[Line 72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L72)** · in `struct FilterCriteria`, on `std::optional<QString> bpHeader;`

the configured "blueprints" mission header

**[Line 75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L75)** · above `QList<int> filterEntryIndices(const QList<StringEntry> &entries, const IniMap &defaults,`

Indices of `entries` passing every active filter, in entry order.

### sorting

**[Lines 81–82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L81-L82)** · above `std::pair<QString, int> groupSortKey(const QString &key);`

Groups an item's name with its description, a mission's title with its description, and so on: (group key, 0 for the name/title, 1 for the rest).

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L87)** · in `struct OwnedState`, on `QSet<QString> blueprintItems;`

names appearing in blueprint lists

**[Line 92](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L92)** · above `QString ownedName(const StringEntry &entry, const IniMap &defaults, const OwnedState &owned);`

The name an entry is matched against blueprint bullets by.

**[Lines 97–98](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L97-L98)** · above `void sortIndices(QList<int> &indices, const QList<StringEntry> &entries, const IniMap &defaults,`

Sorts `indices` by `column` like the Python's sorted(key=...), stable. `grouped` (Group Sort) only applies to the key column.

**[Lines 103–104](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L103-L104)** · above `QStringList filterCategories(const QList<StringEntry> &entries);`

The categories offered in the filter: the standard ones plus any in use, sorted.

**[Line 107](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L107)** · above `QString filteredAsTsv(const QList<StringEntry> &entries, const QList<int> &rows);`

Tab-separated rows for "Copy Filtered".

### preview

**[Line 112](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L112)** · above `QString journalStampFor(const StringEntry &entry, const QString &appName, const QString &version);`

The apply-time journal stamp an entry's preview shows, or "".

**[Lines 115–116](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L115-L116)** · above `QString previewHtml(const QString &key, const QString &raw, const QString &stamp = {});`

HTML for the preview pane: literal "\\n" as line breaks, EM3 underlined, EM4 highlighted, \~mission(...) tokens shown as \[Token\].

**[Line 119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/model/StringTable.h#L119)** · above `QHash<QString, QString> pendingEdits(const QList<StringEntry> &entries);`

In-memory edits a reload must keep: key -> custom value.
