# `src/core/blueprints`

Notes moved out of the source files in `src/core/blueprints`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`BlueprintExport.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp)

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L22)** · `QStringList sortedCaseInsensitive(const QSet<QString> &names)`

> sorted(owned, key=str.lower)

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L40)** · `QString csvField(const QString &s)`

> csv.writer's QUOTE_MINIMAL field.

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L50-L51)** · `QList<QStringList> parseCsv(QStringView text)`

> csv.reader with the excel dialect: records end at CR, LF or CRLF outside
> quotes; a blank line is an empty record.

**[Line 68](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L68)** · `++i; // CRLF is one terminator`

> CRLF is one terminator

**[Line 118](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L118)** · `field += c; // not strict: text after the closing quote is kept`

> not strict: text after the closing quote is kept

**[Line 132](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L132)** · `QString pyStr(const QJsonValue &v)`

> str(value) for a JSON scalar, the way the Python reads a "name".

**[Line 149](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L149)** · `return QString();`

> Never seen in an export; the name would not normalize to an item.

**[Line 162](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L162)** · `if (bytes.startsWith("\xEF\xBB\xBF"))`

> json.load rejects a BOM; Qt would skip it.

**[Line 190](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L190-L191)** · `QStringDecoder decoder(QStringDecoder::Utf8, QStringDecoder::Flag::Stateless);`

> Skips one leading BOM, like utf-8-sig; stateless so a truncated final
> sequence counts as an error.

**[Line 206](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L206)** · `continue; // DictReader skips blank lines`

> DictReader skips blank lines

**[Line 207](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L207-L208)** · `QString value;`

> dict(zip(fieldnames, row)): the last "name" column wins, and one
> past the end of a short row is None.

**[Line 269](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.cpp#L269)** · `QStringList knownSorted(known.cbegin(), known.cend());`

> Normalize the known side too, so the comparison stays symmetric.

## [`BlueprintExport.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.h#L13-L16)** · `namespace core::blueprints {`

> Owned blueprints as JSON or CSV, and reading them back. The JSON has the
> shape of SCMDB's export (version / exportedAt / missions / blueprints[])
> without SCMDB's own "tag" / "url" ids; "missions" stays empty since only
> ownership is tracked. Ports blueprint_export.py.

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.h#L19-L20)** · `QString exportOwnedBlueprintsJson(const QSet<QString> &owned, const QMap<QString, BlueprintItem> &meta,`

> Items sorted case-insensitively, each under its tagged display name when
> `meta` knows it. JSON is json.dumps(indent=2) with LF line ends.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.h#L25-L27)** · `std::expected<QSet<QString>, QString> parseImportNames(const QString &path,`

> The normalized names in a .json (ours or SCMDB's) or .csv (a "name"
> column) file; an error message for anything else, malformed content or a
> CSV that is not UTF-8.

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.h#L33)** · `QSet<QString> matched;   // 'known''s own spelling, ready for the owned set`

> `known`'s own spelling, ready for the owned set

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.h#L34)** · `QSet<QString> unmatched; // imported names with no tracker item`

> imported names with no tracker item

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintExport.h#L36-L37)** · `ImportMatch matchImportNames(const QSet<QString> &imported, const QSet<QString> &known,`

> Splits `imported` (already normalized) against the tracker's names;
> with a `catalogue`, foreign-editor names are recovered first (#372).

## [`BlueprintMeta.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp)

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L23-L24)** · `constexpr std::array kArmorExtraWords = {u"backpack", u"undersuit", u"flightsuit", u"torso",    u"_legs",`

> Armour pieces keyed without an "armor" token (#195). "_core" not "core",
> which "score" contains; Carnifex's jacket/pants only under "gys_".

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L28)** · `constexpr std::array kAmmoKeySuffixes = {u"_mag", u"_mag_empty", u"_mag_filled"};`

> Ammo keys end in "_mag" (#249), anchored so "_Mag_Cover" posters miss.

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L31-L32)** · `constexpr std::array kExtraNameKeyPrefixes = {u"item_fuelnozzle_", u"nozzle_fuelgiver_",`

> Name keys outside item_Name / vehicle_Name (#266): fuel nozzles under
> two conventions, and mining lasers whose bare key is the name entry.

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L45)** · `{QStringLiteral("QRDV"), QStringLiteral("Quantum Drive")}, // CIG's typo in live data`

> CIG's typo in live data

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L56)** · `{"Chiron Arms Purgatory Camo", "Armor"},`

> XenoThreat "Purgatory Camo" armour

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L72)** · `{"Demeco \"Purgatory Camo\" LMG", "FPS Weapon"},`

> ... FPS weapons

**[Line 76](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L76)** · `{"QuadraCell", "Power Plant"},`

> ... ship components

**[Line 111](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L111)** · `QString sizeToken(QStringView digits)`

> "S" plus the digits without zero padding (Python's str(int(...))).

**[Line 120](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L120-L121)** · `QString keySlug(const QString &key)`

> A loc key as CIG sometimes prints it in a bullet instead of the name:
> Nozzle_FuelGiver_GRIN_NozzleVeryFast_Name -&gt; "Nozzle Fuelgiver Grin Nozzleveryfast".

**[Line 132](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L132-L133)** · `QString rawBlueprintFilenameSlug(const QString &rawName)`

> A raw blueprint filename in a bullet ("bp_craft_nozzle_fuelgiver_grin_
> nozzleverysecure") as the title-cased words the alias table knows.

**[Line 151](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L151)** · `const ParsePatterns &parsePatterns(const Enclosings &enclosings)`

> One capture group per enclosing: whichever matched holds the tag text.

**[Line 240](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L240)** · `if (!stock.isEmpty())`

> An empty diff is a confirmed untagged value: no guessing after it.

**[Line 252](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L252)** · `if (!inner && enclosings.contains(kNoneStyleEnclosing)) {`

> Gated like normalizeItemName: ungated it reads "C-788 Cannon" as S788/C.

**[Line 301](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L301-L302)** · `if (kl.contains(u"mining_head"))`

> Ship-mounted mining lasers share the Mining_Head key shape, whose
> "_S00" and capital M pass the ship-weapon test by coincidence.

**[Line 305](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L305-L306)** · `if (kl.startsWith(u"item_name")) {`

> An uppercase-manufacturer ship item with a weapon size and no
> subsystem code is a ship weapon (#212).

**[Line 349](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L349-L350)** · `QHash<QString, QString> nameToKey;`

> Pass 1: names -&gt; key, value and facets; mission titles; the
> blueprint-bearing descriptions.

**[Line 352](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L352)** · `QHash<QString, QString> nameToValue; // the item's own value, tag intact`

> the item's own value, tag intact

**[Line 354](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L354)** · `QHash<QString, QString> titles;             // pairKey -> mission name`

> pairKey -&gt; mission name

**[Line 355](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L355)** · `QList<std::pair<QString, QString>> bpDescs; // (pairKey or null, value)`

> (pairKey or null, value)

**[Line 367](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L367-L368)** · `const QString trimmed = py::strip(val);`

> The longest value wins when keys share a display name: an
> untagged duplicate must not hide the tagged entity.

**[Line 374](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L374-L375)** · `if (e.category == category::kShipItems && !componentTypeFromKey(key).isEmpty()) {`

> Facets only for typed components; ship weapons' tags
> have another shape.

**[Line 393](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L393-L394)** · `if (e.category == category::kMissions && hasBpSection(val, bpHeader)) {`

> Only mission descriptions: a commodity's renamed "Blueprint Data"
> header can collide with the blueprints header (#354).

**[Line 401](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L401-L402)** · `QHash<QString, QSet<QString>> missionsByName;`

> Pass 2: each item's missions. A bullet that names no real item goes
> through the aliases, the key-slug and the raw-filename fallbacks.

**[Line 438](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.cpp#L438)** · `for (const auto &[rawName, manualType] : kManualItems) {`

> Pass 3: the manual items (#267), never replacing a mission's item.

## [`BlueprintMeta.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L15-L20)** · `namespace core::blueprints {`

> Per-item metadata for the Blueprint Tracker's filters (#157): the
> missions an item drops from, and its type / class / size / grade. Bullet
> names are joined to the items' own item_Name entries by normalized name;
> each blueprint-bearing ..._Desc_NNN pairs with its ..._Title_NNN for the
> mission name. Empty strings stand for Python's None. Ports
> blueprint_meta.py.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L25)** · `QString name; // the normalized, tag-free identity`

> the normalized, tag-free identity

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L29)** · `QString size; // bare number ("3")`

> bare number ("3")

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L31)** · `QString taggedName; // the item's own value, tag and all; 'name' when unresolved`

> the item's own value, tag and all; `name` when unresolved

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L36)** · `std::span<const std::pair<const char *, const char *>> manualBlueprintItems();`

> Blueprints announced outside any mission text (#267): (name, type).

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L40-L41)** · `QString expandClassFullWord(const QString &cls);`

> The full class word for any Tag Builder length ("MIL"/"M" -&gt; "Military");
> other tokens unchanged.

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L43)** · `QString stripSizePrefix(const QString &size); // "S3" -> "3"`

> "S3" -&gt; "3"

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L45)** · `std::pair<QString, bool> stripRawBlueprintFilenamePrefix(const QString &stem);`

> bp_craft_ / bp_rewards_ / bp_, case-insensitively: (rest, matched).

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L50)** · `QString cls;   // upper-cased token, e.g. "MIL"`

> upper-cased token, e.g. "MIL"

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L51)** · `QString size;  // "S3"`

> "S3"

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L52)** · `QString grade; // "B"`

> "B"

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L55-L56)** · `ComponentTag parseComponentTag(const QString &value, const Enclosings &enclosings = defaultEnclosings(),`

> Best-effort class/size/grade from a component tag at either end of
> `value`, whatever its separator and element order.

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L60)** · `QString sizeFromKey(const QString &key);          // "..._S01_..." -> "S1"`

> "..._S01_..." -&gt; "S1"

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L61)** · `QString componentTypeFromKey(const QString &key); // "Quantum Drive", ...`

> "Quantum Drive", ...

**[Line 62](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L62)** · `QString blueprintTypeFromKey(const QString &key); // component type, Ammo, FPS Weapon, Armor, Ship Weapon`

> component type, Ammo, FPS Weapon, Armor, Ship Weapon

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L63)** · `QString cleanMissionTitle(const QString &value);  // first line, reward tags removed`

> first line, reward tags removed

**[Line 65](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L65-L66)** · `QSet<QString> knownItemNames(const QList<StringEntry> &entries,`

> Every item/vehicle name in `entries`, normalized: the catalogue that
> foreign-name recovery (#372) anchors on.

**[Line 71](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/BlueprintMeta.h#L71-L73)** · `QMap<QString, BlueprintItem> buildBlueprintMetadata(const QList<StringEntry> &entries,`

> name -&gt; item for every name a loaded mission lists as a blueprint reward,
> plus the manual items. `defaultValues` (key -&gt; stock English value) lets
> tags be recovered by diffing; `bpHeader` is the configured header.

## [`LogScanner.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.cpp)

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.cpp#L21-L22)** · `const QRegularExpression &eventRe()`

> The name is captured lazily up to the trailing `: "`, so names with their
> own quotes (Demeco "Purgatory Camo" LMG) survive.

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.cpp#L32-L33)** · `QDateTime timestampOf(const QRegularExpressionMatch &m)`

> datetime.fromisoformat: an impossible date or time is no timestamp.
> Fractions beyond milliseconds are truncated (the log writes three digits).

**[Line 117](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.cpp#L117)** · `continue; // a locked or vanished log is skipped, not fatal`

> a locked or vanished log is skipped, not fatal

**[Line 120](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.cpp#L120)** · `if (!line.contains(kCheapMarker))`

> Cheap reject before decoding: most lines never mention one.

**[Line 123](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.cpp#L123)** · `for (const auto parts = line.split('\r'); const QByteArray &part : parts) {`

> Python's text mode also splits on a lone CR.

**[Line 152](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.cpp#L152)** · `static const QStringList linked = {QStringLiteral("HOTFIX"), QStringLiteral("LIVE")}; // sorted`

> sorted

## [`LogScanner.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L12-L22)** · `namespace core::blueprints {`

> "Received Blueprint" events in Star Citizen's logs (#222). The game writes
> every blueprint the player receives as a notification line in the
> channel's Game.log; rotated copies pile up in &lt;channel&gt;\logbackups:
>
>   &lt;2026-03-26T17:15:41.684Z&gt; [Notice] &lt;SHUDEvent_OnNotification&gt; Added
>   notification "Received Blueprint: Defiance Helmet Tactical: " [23] ...
>
> Only that SHUDEvent_OnNotification line counts; the UpdateNotificationItem
> lines quoting the same text are UI echoes. Names come back raw, for the
> owned-items normalizer to fold. No settings access. Ports
> blueprint_log_scanner.py.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L25-L26)** · `QDateTime blueprintEpoch();`

> Blueprints did not exist before March 2026: older events and older log
> files are ignored outright.

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L31)** · `QDateTime timestamp; // UTC`

> UTC

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L32)** · `QString name;        // as logged, trimmed`

> as logged, trimmed

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L35)** · `QList<BlueprintEvent> parseEvents(QStringView text);`

> Every event in `text`, unfiltered, in order.

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L38-L39)** · `QStringList findLogFiles(const QString &channelDir, const QDateTime &since = {});`

> logbackups\*.log plus the live Game.log, oldest first, minus files last
> written before `since` (or the epoch when `since` is invalid).

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L44)** · `QSet<QString> names;       // raw names of events after the epoch and strictly after 'since'`

> raw names of events after the epoch and strictly after `since`

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L45)** · `QDateTime latestTimestamp; // newest event at/after the epoch, ignoring 'since'; invalid when none`

> newest event at/after the epoch, ignoring `since`; invalid when none

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L50)** · `using ScanProgress = std::function<void(int, int, const QString &)>;`

> (files done, files total, current file name); a final (total, total, "").

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L53)** · `ScanResult scanFiles(const QStringList &paths, const QDateTime &since = {},`

> Reads the files line by line; an unreadable file is skipped, not fatal.

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/LogScanner.h#L59-L61)** · `QStringList channelsToScan(const QString &activeChannel, bool includeLinked, const QStringList &installed);`

> LIVE and HOTFIX share one account's progression, so a scan of either
> also covers the other when it is installed and `includeLinked` is on.
> The active channel always comes first.

## [`OwnedItems.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L15)** · `constexpr QLatin1StringView kNl("\\n"); // the literal two-character separator`

> the literal two-character separator

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L23-L24)** · `QString pyPattern(const QString &pattern)`

> A pattern written with Python's \s. Substitute before inserting escaped
> text, which may itself hold a backslash followed by an "s".

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L37)** · `const QRegularExpression &bulletRe()`

> "\n- &lt;name&gt;": a bullet runs to the next backslash.

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L56-L58)** · `const QRegularExpression &trailingCategoryRe()`

> CIG's bullets annotate some items with a category the item's own name
> lacks ("Bendix (Fuel Nozzle)"). An allow-list, since some names end in a
> real parenthetical ("Artimex Arms (Modified)").

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L66-L67)** · `const QRegularExpression &sectionHeaderRe()`

> Any &lt;EM3&gt;/&lt;EM4&gt; label: a section header unless it is a region label
> ("[Nyx]"), a reputation tier ("Awarded from ... variants") or a pool.

**[Line 103](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L103-L104)** · `const TagPatterns &tagPatterns(const Enclosings &enclosings)`

> Leading and trailing tag patterns for the delimited enclosings; none for
> a list without one (empty, or only the None style).

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L145)** · `const QRegularExpression re(pyPattern(QStringLiteral(R"(<EM([34])>\s*(?:%1)(?:\s*\([^)]*\))?\s*</EM\1>)"))`

> A trailing "(Repeat Only)"-style qualifier is part of the header.

**[Line 152](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L152-L153)** · `std::optional<std::pair<qsizetype, qsizetype>> bpSectionSpan(const QString &value, const QString &bpHeader)`

> [start, end) of the blueprint section's bullets: from its header to the
> next real section header.

**[Line 224](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L224)** · `{QStringLiteral("Nozzle Fuelgiver Grin Nozzlefast"), QStringLiteral("Norfield")},`

> Fuel nozzles the key-slug fallback does not reach (#266).

**[Line 307](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L307-L308)** · `if (hasNoneStyle(enclosings))`

> Only for users who configured the None style: real names can look
> like a None-style tag word ("F-4 Blaster").

**[Line 317](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.cpp#L317)** · `static const QString boundary = QStringLiteral(" ]/-_)}>.:");`

> Characters that may separate a foreign tag from the real name.

## [`OwnedItems.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L15-L21)** · `namespace core::blueprints {`

> Owned-blueprint tagging (#157). The user marks blueprint items they own,
> keyed by display name, and an " &lt;EM4&gt;[Owned]&lt;/EM4&gt;" tag is woven onto
> those items wherever a mission lists them under POTENTIAL BLUEPRINTS.
> The transform is idempotent (old tags are stripped first). Values use the
> in-INI literal "\n" (backslash, n) line separator. No settings access:
> callers pass the Tag Builder enclosings and the configured blueprints
> header. Ports owned_items.py.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L24)** · `using EnclosingPair = std::pair<QString, QString>;`

> (open, close) Tag Builder delimiters, e.g. ("[", "]").

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L28)** · `const Enclosings &defaultEnclosings();`

> Square only: what every caller unaware of the Tag Builder style gets.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L30-L31)** · `inline const EnclosingPair kNoneStyleEnclosing = {QString(), QString()};`

> The "None (space only)" style. Its presence in an Enclosings list enables
> the space-only tag heuristic, which is otherwise off.

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L37-L38)** · `const QHash<QString, QString> &bulletNameAliases();`

> Bullet text -&gt; the item's real display name, for the known one-off
> mismatches (#346). Applied by normalizeItemName, so both sides fold.

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L41-L43)** · `std::optional<QString> stripViaStockDiff(const QString &tagged, const QString &stock);`

> The tag text left after removing `stock` (the item's pre-Tag-Builder
> value) from the front or back of `tagged`: "" when they are equal,
> nothing when `stock` is empty or neither a prefix nor a suffix (#352).

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L46-L47)** · `std::optional<std::pair<QString, QString>> findNoneStyleTagWord(const QString &s);`

> A leading or trailing word shaped like a "None"-style tag ("Mil-S1-A"):
> (tag word, remainder), or nothing.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L51-L52)** · `Enclosings enclosingsFromTagConfigs(const QMap<QString, tags::TagConfig> &configs,`

> The distinct enclosings configured for the categories that tag item
> names, always including square; sorted.

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L58-L60)** · `bool hasBpSection(const QString &value, const QString &bpHeader = {});`

> True when `value` has a blueprint section header: POTENTIAL BLUEPRINTS,
> MULTIPLE BLUEPRINT POOLS or the user's renamed header, inside an
> &lt;EM3&gt;/&lt;EM4&gt; wrapper, optionally with a "(... Only)" qualifier.

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L63-L67)** · `QString normalizeItemName(const QString &name, const Enclosings &enclosings = defaultEnclosings(),`

> The matching identity of an item name: NFKC-folded, [Owned] removed, Tag
> Builder tags removed (by diffing against `stock` when given, else by
> `enclosings`, else the None-style heuristic when configured), trailing
> "(Fuel Nozzle)"-style bullet annotations removed, whitespace collapsed,
> then a bulletNameAliases() lookup.

**[Line 71](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L71-L72)** · `std::optional<QString> resolveAgainstCatalogue(const QString &name, const QSet<QString> &catalogue);`

> The catalogue item that a foreign-editor name ("Ind/1/B Colossus") ends
> with on a word boundary, longest first; nothing when none does (#372).

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L78-L79)** · `QMap<QString, std::optional<QString>> renamed;`

> Each changed owned name -&gt; its recovered name, or nothing when it was
> dropped as a duplicate of an item already owned. Empty: no change.

**[Line 82](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L82)** · `OwnedRepair repairForeignOwnedNames(const QSet<QString> &owned, const QSet<QString> &catalogue);`

> `catalogue` must be every known item name, not just tracker-eligible ones.

**[Line 85](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L85)** · `QSet<QString> extractBpItemNames(const QString &value, const Enclosings &enclosings = defaultEnclosings(),`

> The normalized names listed in `value`'s blueprint section.

**[Line 89](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/blueprints/OwnedItems.h#L89)** · `QString applyOwnedToValue(const QString &value, const QSet<QString> &owned,`

> `value` with [Owned] on exactly the blueprint-section bullets in `owned`.
