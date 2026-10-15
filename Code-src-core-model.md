# `src/core/model`

Notes moved out of the source files in `src/core/model`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Enhancements.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h#L10-L11)** · `struct File`

> One generated INI. Order matters: the files are read in this order and a
> key found in two of them takes the later file's value and category.

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h#L14)** · `const char *id;       // "ship_descs"`

> "ship_descs"

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h#L15)** · `const char *fileName; // "ships_desc_enhancements.ini"`

> "ships_desc_enhancements.ini"

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h#L18)** · `struct Category`

> One user-facing toggle on the Enhancements page and the files it controls.

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h#L21)** · `const char *id; // "ship_items"`

> "ship_items"

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h#L22)** · `QString label;  // table category, e.g. "Ship Items"`

> table category, e.g. "Ship Items"

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/Enhancements.h#L29)** · `QString categoryLabelForFile(const QString &fileId);`

> The category label a file's keys are shown under, or empty if unknown.

## [`StringEntry.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.cpp)

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.cpp#L21)** · `constexpr std::array kMissionPrefixes = {`

> Mission-source prefixes, compared against the lower-cased key.

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.cpp#L61)** · `bool hasComponentPrefix(QStringView lower)`

> item_name / item_desc, optionally "_", then a ship component code and "_".

**[Line 90](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.cpp#L90)** · `if (l.endsWith(u"_vehiclename") || l.endsWith(u"_vehicledesc") || l.endsWith(u"_vehiclenameshort"))`

> Wikelo ship mods (TheCollector_ShipMod_*_VehicleName and friends).

**[Line 101](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.cpp#L101-L102)** · `const QStringView after = QStringView(key).sliced(9);`

> The case of what follows item_Name/item_Desc tells the domain:
> uppercase is a ship item (item_NameBEHR_...), lowercase FPS gear.

## [`StringEntry.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h)

**[Line 8](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L8-L10)** · `namespace category {`

> Category names shown in the strings table. kMissions is also a gate: the
> blueprint scan only reads entries carrying exactly this category, so it is
> an internal token and never translated.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L23)** · `Unmodified, // stock base.ini text`

> stock base.ini text

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L24)** · `Modified,   // the user set a custom value`

> the user set a custom value

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L25)** · `Enhanced,   // produced by the enhancements generator`

> produced by the enhancements generator

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L26)** · `New,        // not in the stock base.ini at all`

> not in the stock base.ini at all

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L29)** · `QString statusName(EntryStatus status); // "Unmodified", "Modified", ...`

> "Unmodified", "Modified", ...

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L31-L32)** · `QString extractCategory(const QString &key);`

> Smart Citizen's StringEntry.extract_category: the table category for a
> loc key, from its prefix and shape. Memoized; thread-safe.

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L35-L37)** · `bool hasFpsWeaponWord(QStringView lowerKey);`

> Key-shape tests the category rules share with the blueprint classifier:
> FPS weapon tokens ("_rifle_", ...), armour/gear tokens ("helmet", ...) in
> a lower-cased key, and a ship-weapon size designator (_S2, _XL, _L-2).

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L42-L43)** · `bool isShipNameKey(QStringView key);`

> A ship/vehicle NAME key (as opposed to a description in the same
> category). Only names take the favourite prefix and ASOP sort order (#329).

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L49)** · `QString sourceFile; // the base source that supplied the value ("global", "enhancements", "user")`

> the base source that supplied the value ("global", "enhancements", "user")

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L51)** · `QString originalValue; // merged baseline from the sources, before user edits`

> merged baseline from the sources, before user edits

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L52)** · `QString customValue;   // the user's edit, or empty`

> the user's edit, or empty

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringEntry.h#L57-L59)** · `bool isFavoritableShip() const { return category == category::kShips && isShipNameKey(key); }`

> Favourite prefix and sort order apply only to Ships-category name rows.
> The stored category is the authority: enhancement keys get their
> category from the file they came from, not the key shape.

## [`StringTable.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.cpp)

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.cpp#L55)** · `return customValue; // int() would raise; the editor rejects it`

> int() would raise; the editor rejects it

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.cpp#L57)** · `n < 0 ? QString::number(n) : QStringLiteral("%1").arg(n, 2, 10, QLatin1Char('0')); // {:02d}`

> {:02d}

**[Line 95](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.cpp#L95-L96)** · `auto columnContains = [&](const StringEntry &e, int column, const QString &needle) {`

> Case-insensitive search of the stored text: a refilter runs on the GUI
> thread over ~90k rows, too many to lower-case a copy of each value.

**[Line 178](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.cpp#L178-L179)** · `constexpr auto ci = Qt::CaseInsensitive;`

> Each pattern needs a literal its guard tests first: a grouped sort runs
> this for every row, and most keys match none of them.

**[Line 226](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.cpp#L226-L228)** · `using Key = std::tuple<int, QString, QString, int>;`

> (int, text, text, int) covers every key shape the Python builds. Keys
> are stored by position and a permutation sorted, so each comparison is
> two array reads rather than two hash lookups.

## [`StringTable.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h)

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L16-L20)** · `namespace core::table {`

> The String Editor's table logic, without Qt widgets: columns, the
> favourite/sort-order prefixes on ship names, filtering, grouped sorting
> and the preview pane's HTML. Ports string_table_model.py,
> ship_sort_prefix.py, entry_filter.py and the preview helpers of
> main_window.py.

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L36)** · `QString sortOrder(const QString &customValue, const QString &favoritePrefix);`

> ── favourites and ASOP sort order on ship names ───────────────────────

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L38-L40)** · `QString sortOrder(const QString &customValue, const QString &favoritePrefix);`

> The "NN" sort order after an optional favourite prefix ("*05-Avenger"),
> or "". The "-" is required, so names starting with digits (300i) never
> read as an order.

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L43-L45)** · `QString withSortOrder(const QString &customValue, const QString &originalValue, const QString &favoritePrefix,`

> `customValue` with its order set to `order` ("" clears; "5" pads to "05").
> The favourite prefix stays first. Collapses to "" when the result is just
> the original name.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L51-L54)** · `bool toggleFavorite(StringEntry &entry, const QString &favoritePrefix);`

> Adds or removes the favourite prefix (toggle_favorite). Adding needs a
> ship/vehicle name row; removing works on any row that carries the prefix
> (pre-#329 builds let other Ships rows be starred). Returns false when the
> row can't be toggled.

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L57)** · `void setCustomValue(StringEntry &entry, const QString &value);`

> Sets a user edit the way the table's inline editor does.

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L60)** · `struct FilterCriteria`

> ── filtering ─────────────────────────────────────────────────────────────

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L64)** · `std::array<QString, ColumnCount> columnText; // case-insensitive substrings; empty = no filter`

> case-insensitive substrings; empty = no filter

**[Line 65](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L65)** · `QString searchText; // case-insensitive substring of the key or any value; empty = no filter`

> case-insensitive substring of the key or any value; empty = no filter

**[Line 67](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L67)** · `QString status = QStringLiteral("All"); // statusName() or "All"`

> statusName() or "All"

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L74)** · `std::optional<QString> bpHeader; // the configured "blueprints" mission header`

> the configured "blueprints" mission header

**[Line 77](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L77)** · `QList<int> filterEntryIndices(const QList<StringEntry> &entries, const IniMap &defaults,`

> Indices of `entries` passing every active filter, in entry order.

**[Line 81](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L81)** · `std::pair<QString, int> groupSortKey(const QString &key);`

> ── sorting ───────────────────────────────────────────────────────────────

**[Line 83](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L83-L84)** · `std::pair<QString, int> groupSortKey(const QString &key);`

> Groups an item's name with its description, a mission's title with its
> description, and so on: (group key, 0 for the name/title, 1 for the rest).

**[Line 89](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L89)** · `QSet<QString> blueprintItems; // names appearing in blueprint lists`

> names appearing in blueprint lists

**[Line 94](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L94)** · `QString ownedName(const StringEntry &entry, const IniMap &defaults, const OwnedState &owned);`

> The name an entry is matched against blueprint bullets by.

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L99-L100)** · `void sortIndices(QList<int> &indices, const QList<StringEntry> &entries, const IniMap &defaults,`

> Sorts `indices` by `column` like the Python's sorted(key=...), stable.
> `grouped` (Group Sort) only applies to the key column.

**[Line 105](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L105-L106)** · `QStringList filterCategories(const QList<StringEntry> &entries);`

> The categories offered in the filter: the standard ones plus any in use,
> sorted.

**[Line 109](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L109)** · `QString filteredAsTsv(const QList<StringEntry> &entries, const QList<int> &rows);`

> Tab-separated rows for "Copy Filtered".

**[Line 112](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L112)** · `QString journalStampFor(const StringEntry &entry, const QString &appName, const QString &version);`

> ── preview ───────────────────────────────────────────────────────────────

**[Line 114](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L114)** · `QString journalStampFor(const StringEntry &entry, const QString &appName, const QString &version);`

> The apply-time journal stamp an entry's preview shows, or "".

**[Line 117](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L117-L118)** · `QString previewHtml(const QString &key, const QString &raw, const QString &stamp = {});`

> HTML for the preview pane: literal "\n" as line breaks, EM3 underlined,
> EM4 highlighted, ~mission(...) tokens shown as [Token].

**[Line 121](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/model/StringTable.h#L121)** · `QHash<QString, QString> pendingEdits(const QList<StringEntry> &entries);`

> In-memory edits a reload must keep: key -&gt; custom value.
