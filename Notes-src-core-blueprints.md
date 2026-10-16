# Notes: `src/core/blueprints`

The comments that used to sit in the source files of `src/core/blueprints`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/blueprints`](Code-src-core-blueprints).

## `BlueprintExport.cpp`

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L22)** · above `QStringList sortedCaseInsensitive(const QSet<QString> &names)`

sorted(owned, key=str.lower)

**[Line 40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L40)** · above `QString csvField(const QString &s)`

csv.writer's QUOTE\_MINIMAL field.

**[Lines 50–51](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L50-L51)** · above `QList<QStringList> parseCsv(QStringView text)`

csv.reader with the excel dialect: records end at CR, LF or CRLF outside quotes; a blank line is an empty record.

**[Line 68](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L68)** · in `parseCsv`, on `++i;`

CRLF is one terminator

**[Line 118](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L118)** · in `parseCsv`, on `field += c;`

not strict: text after the closing quote is kept

**[Line 132](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L132)** · above `QString pyStr(const QJsonValue &v)`

str(value) for a JSON scalar, the way the Python reads a "name".

**[Line 149](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L149)** · in `pyStr`, above `return QString();`

Never seen in an export; the name would not normalize to an item.

**[Line 162](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L162)** · in `parseJsonNames`, above `if (bytes.startsWith("\xEF\xBB\xBF"))`

json.load rejects a BOM; Qt would skip it.

**[Lines 190–191](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L190-L191)** · in `parseCsvNames`, above `QStringDecoder decoder(QStringDecoder::Utf8, QStringDecoder::Flag::Stateless);`

Skips one leading BOM, like utf-8-sig; stateless so a truncated final sequence counts as an error.

**[Line 206](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L206)** · in `parseCsvNames`, on `continue;`

DictReader skips blank lines

**[Lines 207–208](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L207-L208)** · in `parseCsvNames`, above `QString value;`

dict(zip(fieldnames, row)): the last "name" column wins, and one past the end of a short row is None.

**[Line 269](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.cpp#L269)** · in `matchImportNames`, above `QStringList knownSorted(known.cbegin(), known.cend());`

Normalize the known side too, so the comparison stays symmetric.

## `BlueprintExport.h`

**[Lines 13–16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.h#L13-L16)** · above `namespace core::blueprints {`

Owned blueprints as JSON or CSV, and reading them back. The JSON has the shape of SCMDB's export (version / exportedAt / missions / blueprints\[\]) without SCMDB's own "tag" / "url" ids; "missions" stays empty since only ownership is tracked.

**[Lines 19–20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.h#L19-L20)** · above `QString exportOwnedBlueprintsJson(const QSet<QString> &owned, const QMap<QString, BlueprintItem> &meta,`

Items sorted case-insensitively, each under its tagged display name when `meta` knows it. JSON is json.dumps(indent=2) with LF line ends.

**[Lines 25–27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.h#L25-L27)** · above `std::expected<QSet<QString>, QString> parseImportNames(const QString &path,`

The normalized names in a .json (ours or SCMDB's) or .csv (a "name" column) file; an error message for anything else, malformed content or a CSV that is not UTF-8.

In `struct ImportMatch`:

| Line | Code | Note |
|---|---|---|
| [33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.h#L33) | `QSet<QString> matched;` | `known`'s own spelling, ready for the owned set |
| [34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.h#L34) | `QSet<QString> unmatched;` | imported names with no tracker item |

**[Lines 36–37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintExport.h#L36-L37)** · above `ImportMatch matchImportNames(const QSet<QString> &imported, const QSet<QString> &known,`

Splits `imported` (already normalized) against the tracker's names; with a `catalogue`, foreign-editor names are recovered first (#372).

## `BlueprintMeta.cpp`

**[Lines 23–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L23-L24)** · above `constexpr std::array kArmorExtraWords = {u"backpack", u"undersuit", u"flightsuit", u"torso", u"_legs",`

Armour pieces keyed without an "armor" token (#195). "\_core" not "core", which "score" contains; Carnifex's jacket/pants only under "gys\_".

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L28)** · above `constexpr std::array kAmmoKeySuffixes = {u"_mag", u"_mag_empty", u"_mag_filled"};`

Ammo keys end in "\_mag" (#249), anchored so "\_Mag\_Cover" posters miss.

**[Lines 31–32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L31-L32)** · above `constexpr std::array kExtraNameKeyPrefixes = {u"item_fuelnozzle_", u"nozzle_fuelgiver_",`

Name keys outside item\_Name / vehicle\_Name (#266): fuel nozzles under two conventions, and mining lasers whose bare key is the name entry.

**[Line 45](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L45)** · in `typeLabels`, on `{QStringLiteral("QRDV"), QStringLiteral("Quantum Drive")},`

CIG's typo in live data

**[Line 56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L56)** · above `{"Chiron Arms Purgatory Camo", "Armor"},`

XenoThreat "Purgatory Camo" armour

**[Line 72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L72)** · above `{"Demeco \"Purgatory Camo\" LMG", "FPS Weapon"},`

... FPS weapons

**[Line 76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L76)** · above `{"QuadraCell", "Power Plant"},`

... ship components

**[Line 111](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L111)** · above `QString sizeToken(QStringView digits)`

"S" plus the digits without zero padding (Python's str(int(...))).

**[Lines 120–121](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L120-L121)** · above `QString keySlug(const QString &key)`

A loc key as CIG sometimes prints it in a bullet instead of the name: Nozzle\_FuelGiver\_GRIN\_NozzleVeryFast\_Name -> "Nozzle Fuelgiver Grin Nozzleveryfast".

**[Lines 132–133](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L132-L133)** · above `QString rawBlueprintFilenameSlug(const QString &rawName)`

A raw blueprint filename in a bullet ("bp\_craft\_nozzle\_fuelgiver\_grin\_nozzleverysecure") as the title-cased words the alias table knows.

**[Line 151](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L151)** · above `const ParsePatterns &parsePatterns(const Enclosings &enclosings)`

One capture group per enclosing: whichever matched holds the tag text.

**[Line 240](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L240)** · in `parseComponentTag`, above `if (!stock.isEmpty())`

An empty diff is a confirmed untagged value: no guessing after it.

**[Line 252](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L252)** · in `parseComponentTag`, above `if (!inner && enclosings.contains(kNoneStyleEnclosing)) {`

Gated like normalizeItemName: ungated it reads "C-788 Cannon" as S788/C.

**[Lines 301–302](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L301-L302)** · in `blueprintTypeFromKey`, above `if (kl.contains(u"mining_head"))`

Ship-mounted mining lasers share the Mining\_Head key shape, whose "\_S00" and capital M pass the ship-weapon test by coincidence.

**[Lines 305–306](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L305-L306)** · in `blueprintTypeFromKey`, above `if (kl.startsWith(u"item_name")) {`

An uppercase-manufacturer ship item with a weapon size and no subsystem code is a ship weapon (#212).

**[Lines 349–350](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L349-L350)** · in `buildBlueprintMetadata`, above `QHash<QString, QString> nameToKey;`

Pass 1: names -> key, value and facets; mission titles; the blueprint-bearing descriptions.

**[Line 352](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L352)** · in `buildBlueprintMetadata`, on `QHash<QString, QString> nameToValue;`

the item's own value, tag intact

In `buildBlueprintMetadata`:

| Line | Code | Note |
|---|---|---|
| [354](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L354) | `QHash<QString, QString> titles;` | pairKey -> mission name |
| [355](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L355) | `QList<std::pair<QString, QString>> bpDescs;` | (pairKey or null, value) |

**[Lines 367–368](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L367-L368)** · in `buildBlueprintMetadata`, above `const QString trimmed = py::strip(val);`

The longest value wins when keys share a display name: an untagged duplicate must not hide the tagged entity.

**[Lines 374–375](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L374-L375)** · in `buildBlueprintMetadata`, above `if (e.category == category::kShipItems && !componentTypeFromKey(key).isEmpty()) {`

Facets only for typed components; ship weapons' tags have another shape.

**[Lines 393–394](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L393-L394)** · in `buildBlueprintMetadata`, above `if (e.category == category::kMissions && hasBpSection(val, bpHeader)) {`

Only mission descriptions: a commodity's renamed "Blueprint Data" header can collide with the blueprints header (#354).

**[Lines 401–402](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L401-L402)** · in `buildBlueprintMetadata`, above `QHash<QString, QSet<QString>> missionsByName;`

Pass 2: each item's missions. A bullet that names no real item goes through the aliases, the key-slug and the raw-filename fallbacks.

**[Line 438](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.cpp#L438)** · in `buildBlueprintMetadata`, above `for (const auto &[rawName, manualType] : kManualItems) {`

Pass 3: the manual items (#267), never replacing a mission's item.

## `BlueprintMeta.h`

**[Lines 15–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L15-L19)** · above `namespace core::blueprints {`

Per-item metadata for the Blueprint Tracker's filters (#157): the missions an item drops from, and its type / class / size / grade. Bullet names are joined to the items' own item\_Name entries by normalized name; each blueprint-bearing ...\_Desc\_NNN pairs with its ...\_Title\_NNN for the mission name. Empty strings stand for Python's None.

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L24)** · in `struct BlueprintItem`, on `QString name;`

the normalized, tag-free identity

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L28)** · in `struct BlueprintItem`, on `QString size;`

bare number ("3")

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L30)** · in `struct BlueprintItem`, on `QString taggedName;`

the item's own value, tag and all; `name` when unresolved

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L35)** · above `std::span<const std::pair<const char *, const char *>> manualBlueprintItems();`

Blueprints announced outside any mission text (#267): (name, type).

**[Lines 39–40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L39-L40)** · above `QString expandClassFullWord(const QString &cls);`

The full class word for any Tag Builder length ("MIL"/"M" -> "Military"); other tokens unchanged.

**[Line 42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L42)** · on `QString stripSizePrefix(const QString &size);`

"S3" -> "3"

**[Line 44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L44)** · above `std::pair<QString, bool> stripRawBlueprintFilenamePrefix(const QString &stem);`

bp\_craft\_ / bp\_rewards\_ / bp\_, case-insensitively: (rest, matched).

In `struct ComponentTag`:

| Line | Code | Note |
|---|---|---|
| [49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L49) | `QString cls;` | upper-cased token, e.g. "MIL" |
| [50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L50) | `QString size;` | "S3" |
| [51](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L51) | `QString grade;` | "B" |

**[Lines 54–55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L54-L55)** · above `ComponentTag parseComponentTag(const QString &value, const Enclosings &enclosings = defaultEnclosings(),`

Best-effort class/size/grade from a component tag at either end of `value`, whatever its separator and element order.

| Line | Code | Note |
|---|---|---|
| [59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L59) | `QString sizeFromKey(const QString &key);` | "...\_S01\_..." -> "S1" |
| [60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L60) | `QString componentTypeFromKey(const QString &key);` | "Quantum Drive", ... |
| [61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L61) | `QString blueprintTypeFromKey(const QString &key);` | component type, Ammo, FPS Weapon, Armor, Ship Weapon |
| [62](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L62) | `QString cleanMissionTitle(const QString &value);` | first line, reward tags removed |

**[Lines 64–65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L64-L65)** · above `QSet<QString> knownItemNames(const QList<StringEntry> &entries,`

Every item/vehicle name in `entries`, normalized: the catalogue that foreign-name recovery (#372) anchors on.

**[Lines 70–72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/BlueprintMeta.h#L70-L72)** · above `QMap<QString, BlueprintItem> buildBlueprintMetadata(const QList<StringEntry> &entries,`

name -> item for every name a loaded mission lists as a blueprint reward, plus the manual items. `defaultValues` (key -> stock English value) lets tags be recovered by diffing; `bpHeader` is the configured header.

## `LogScanner.cpp`

**[Lines 21–22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.cpp#L21-L22)** · above `const QRegularExpression &eventRe()`

The name is captured lazily up to the trailing `: "`, so names with their own quotes (Demeco "Purgatory Camo" LMG) survive.

**[Lines 32–33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.cpp#L32-L33)** · above `QDateTime timestampOf(const QRegularExpressionMatch &m)`

datetime.fromisoformat: an impossible date or time is no timestamp. Fractions beyond milliseconds are truncated (the log writes three digits).

**[Line 117](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.cpp#L117)** · in `scanFiles`, on `continue;`

a locked or vanished log is skipped, not fatal

**[Line 120](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.cpp#L120)** · in `scanFiles`, above `if (!line.contains(kCheapMarker))`

Cheap reject before decoding: most lines never mention one.

**[Line 123](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.cpp#L123)** · in `scanFiles`, above `for (const auto parts = line.split('\r'); const QByteArray &part : parts) {`

Python's text mode also splits on a lone CR.

**[Line 152](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.cpp#L152)** · in `channelsToScan`, on `static const QStringList linked = {QStringLiteral("HOTFIX"), QStringLiteral("LIVE")};`

sorted

## `LogScanner.h`

**[Lines 12–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L12-L21)** · above `namespace core::blueprints {`

"Received Blueprint" events in Star Citizen's logs (#222). The game writes every blueprint the player receives as a notification line in the channel's Game.log; rotated copies pile up in &lt;channel>\\logbackups:

```
<2026-03-26T17:15:41.684Z> [Notice] <SHUDEvent_OnNotification> Added
notification "Received Blueprint: Defiance Helmet Tactical: " [23] ...
```

Only that SHUDEvent\_OnNotification line counts; the UpdateNotificationItem lines quoting the same text are UI echoes. Names come back raw, for the owned-items normalizer to fold. No settings access.

**[Lines 24–25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L24-L25)** · above `QDateTime blueprintEpoch();`

Blueprints did not exist before March 2026: older events and older log files are ignored outright.

In `struct BlueprintEvent`:

| Line | Code | Note |
|---|---|---|
| [30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L30) | `QDateTime timestamp;` | UTC |
| [31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L31) | `QString name;` | as logged, trimmed |

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L34)** · above `QList<BlueprintEvent> parseEvents(QStringView text);`

Every event in `text`, unfiltered, in order.

**[Lines 37–38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L37-L38)** · above `QStringList findLogFiles(const QString &channelDir, const QDateTime &since = {});`

logbackups\\\*.log plus the live Game.log, oldest first, minus files last written before `since` (or the epoch when `since` is invalid).

In `struct ScanResult`:

| Line | Code | Note |
|---|---|---|
| [43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L43) | `QSet<QString> names;` | raw names of events after the epoch and strictly after `since` |
| [44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L44) | `QDateTime latestTimestamp;` | newest event at/after the epoch, ignoring `since`; invalid when none |

**[Line 49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L49)** · above `using ScanProgress = std::function<void(int, int, const QString &)>;`

(files done, files total, current file name); a final (total, total, "").

**[Line 52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L52)** · above `ScanResult scanFiles(const QStringList &paths, const QDateTime &since = {},`

Reads the files line by line; an unreadable file is skipped, not fatal.

**[Lines 58–60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/LogScanner.h#L58-L60)** · above `QStringList channelsToScan(const QString &activeChannel, bool includeLinked, const QStringList &installed);`

LIVE and HOTFIX share one account's progression, so a scan of either also covers the other when it is installed and `includeLinked` is on. The active channel always comes first.

## `OwnedItems.cpp`

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L15)** · on `constexpr QLatin1StringView kNl("\\n");`

the literal two-character separator

**[Lines 23–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L23-L24)** · above `QString pyPattern(const QString &pattern)`

A pattern written with Python's \\s. Substitute before inserting escaped text, which may itself hold a backslash followed by an "s".

**[Line 37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L37)** · above `const QRegularExpression &bulletRe()`

"\\n- &lt;name>": a bullet runs to the next backslash.

**[Lines 56–58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L56-L58)** · above `const QRegularExpression &trailingCategoryRe()`

CIG's bullets annotate some items with a category the item's own name lacks ("Bendix (Fuel Nozzle)"). An allow-list, since some names end in a real parenthetical ("Artimex Arms (Modified)").

**[Lines 66–67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L66-L67)** · above `const QRegularExpression &sectionHeaderRe()`

Any &lt;EM3>/&lt;EM4> label: a section header unless it is a region label ("\[Nyx\]"), a reputation tier ("Awarded from ... variants") or a pool.

**[Lines 103–104](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L103-L104)** · above `const TagPatterns &tagPatterns(const Enclosings &enclosings)`

Leading and trailing tag patterns for the delimited enclosings; none for a list without one (empty, or only the None style).

**[Line 145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L145)** · in `bpHeaderRe`, above `const QRegularExpression re(pyPattern(QStringLiteral(R"(<EM([34])>\s*(?:%1)(?:\s*\([^)]*\))?\s*</EM\1>)"))`

A trailing "(Repeat Only)"-style qualifier is part of the header.

**[Lines 152–153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L152-L153)** · above `std::optional<std::pair<qsizetype, qsizetype>> bpSectionSpan(const QString &value, const QString &bpHeader)`

\[start, end) of the blueprint section's bullets: from its header to the next real section header.

**[Line 224](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L224)** · in `bulletNameAliases`, above `{QStringLiteral("Nozzle Fuelgiver Grin Nozzlefast"), QStringLiteral("Norfield")},`

Fuel nozzles the key-slug fallback does not reach (#266).

**[Lines 307–308](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L307-L308)** · in `normalizeItemName`, above `if (hasNoneStyle(enclosings))`

Only for users who configured the None style: real names can look like a None-style tag word ("F-4 Blaster").

**[Line 317](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.cpp#L317)** · in `resolveAgainstCatalogue`, above `static const QString boundary = QStringLiteral(" ]/-_)}>.:");`

Characters that may separate a foreign tag from the real name.

## `OwnedItems.h`

**[Lines 15–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L15-L21)** · above `namespace core::blueprints {`

Owned-blueprint tagging (#157). The user marks blueprint items they own, keyed by display name, and an " &lt;EM4>\[Owned\]&lt;/EM4>" tag is woven onto those items wherever a mission lists them under POTENTIAL BLUEPRINTS. The transform is idempotent (old tags are stripped first). Values use the in-INI literal "\\n" (backslash, n) line separator. No settings access: callers pass the Tag Builder enclosings and the configured blueprints header.

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L24)** · above `using EnclosingPair = std::pair<QString, QString>;`

(open, close) Tag Builder delimiters, e.g. ("\[", "\]").

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L28)** · above `const Enclosings &defaultEnclosings();`

Square only: what every caller unaware of the Tag Builder style gets.

**[Lines 30–31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L30-L31)** · above `inline const EnclosingPair kNoneStyleEnclosing = {QString(), QString()};`

The "None (space only)" style. Its presence in an Enclosings list enables the space-only tag heuristic, which is otherwise off.

**[Lines 37–38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L37-L38)** · above `const QHash<QString, QString> &bulletNameAliases();`

Bullet text -> the item's real display name, for the known one-off mismatches (#346). Applied by normalizeItemName, so both sides fold.

**[Lines 41–43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L41-L43)** · above `std::optional<QString> stripViaStockDiff(const QString &tagged, const QString &stock);`

The tag text left after removing `stock` (the item's pre-Tag-Builder value) from the front or back of `tagged`: "" when they are equal, nothing when `stock` is empty or neither a prefix nor a suffix (#352).

**[Lines 46–47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L46-L47)** · above `std::optional<std::pair<QString, QString>> findNoneStyleTagWord(const QString &s);`

A leading or trailing word shaped like a "None"-style tag ("Mil-S1-A"): (tag word, remainder), or nothing.

**[Lines 51–52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L51-L52)** · above `Enclosings enclosingsFromTagConfigs(const QMap<QString, tags::TagConfig> &configs,`

The distinct enclosings configured for the categories that tag item names, always including square; sorted.

**[Lines 58–60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L58-L60)** · above `bool hasBpSection(const QString &value, const QString &bpHeader = {});`

True when `value` has a blueprint section header: POTENTIAL BLUEPRINTS, MULTIPLE BLUEPRINT POOLS or the user's renamed header, inside an &lt;EM3>/&lt;EM4> wrapper, optionally with a "(... Only)" qualifier.

**[Lines 63–67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L63-L67)** · above `QString normalizeItemName(const QString &name, const Enclosings &enclosings = defaultEnclosings(),`

The matching identity of an item name: NFKC-folded, \[Owned\] removed, Tag Builder tags removed (by diffing against `stock` when given, else by `enclosings`, else the None-style heuristic when configured), trailing "(Fuel Nozzle)"-style bullet annotations removed, whitespace collapsed, then a bulletNameAliases() lookup.

**[Lines 71–72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L71-L72)** · above `std::optional<QString> resolveAgainstCatalogue(const QString &name, const QSet<QString> &catalogue);`

The catalogue item that a foreign-editor name ("Ind/1/B Colossus") ends with on a word boundary, longest first; nothing when none does (#372).

**[Lines 78–79](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L78-L79)** · in `struct OwnedRepair`, above `QMap<QString, std::optional<QString>> renamed;`

Each changed owned name -> its recovered name, or nothing when it was dropped as a duplicate of an item already owned. Empty: no change.

**[Line 82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L82)** · above `OwnedRepair repairForeignOwnedNames(const QSet<QString> &owned, const QSet<QString> &catalogue);`

`catalogue` must be every known item name, not just tracker-eligible ones.

**[Line 85](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L85)** · above `QSet<QString> extractBpItemNames(const QString &value, const Enclosings &enclosings = defaultEnclosings(),`

The normalized names listed in `value`'s blueprint section.

**[Line 89](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/blueprints/OwnedItems.h#L89)** · above `QString applyOwnedToValue(const QString &value, const QSet<QString> &owned,`

`value` with \[Owned\] on exactly the blueprint-section bullets in `owned`.
