# Notes: `src/core/enhancements`

The comments that used to sit in the source files of `src/core/enhancements`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/enhancements`](Code-src-core-enhancements).

## `Categories.cpp`

**[Line 70](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.cpp#L70)** · in `scanEntityDir`, above `if (options.generateNameTags && !loc.isEmpty()) {`

The item\_Name tag (\[MIL-S1-A\], \[IR-S2\], ...), and its \_short.

**[Line 104](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.cpp#L104)** · above `QString graftStats(const QString &base, const QString &value)`

The stats part of `value` grafted onto `base`, or `value` when it has none.

**[Line 111](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.cpp#L111)** · above `QString graftTag(const QString &base, const QString &value)`

"Name \[MIL-S1-A\]" -> "&lt;base> \[MIL-S1-A\]", or `value` without a trailing tag.

**[Line 279](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.cpp#L279)** · in `generateShipWeapons`, above `const auto dispatch = [&ctx](Node root) {`

Mining lasers share the folder with combat weapons.

**[Line 295](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.cpp#L295)** · in `generateFpsWeapons`, above `const auto dispatch = [&ctx](Node root) {`

Handheld salvage tools share the folder with combat weapons.

**[Line 308](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.cpp#L308)** · in `generateShips`, above `std::stable_sort(files.begin(), files.end(), [](const QString &a, const QString &b) {`

sorted(Path(...)): Windows paths compare lower-cased.

**[Line 371](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.cpp#L371)** · in `generateMedicalConsumables`, above `static const std::array<std::pair<const char *, const char *>, 7> effects = {{`

CureLife pens: their descriptions are lore only.

## `Categories.h`

**[Lines 7–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.h#L7-L8)** · above `namespace core::enh {`

The per-category passes over entity records: components, missiles, ship and FPS weapons, ships, medical consumables.

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.h#L15)** · in `struct ScanOptions`, on `std::function<QString(Node)> locKeyFn;`

default: locKey

**[Line 17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.h#L17)** · in `struct ScanOptions`, on `NameTagger nameTagger;`

default: componentNameTag

In `struct ScanOptions`:

| Line | Code | Note |
|---|---|---|
| [20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.h#L20) | `bool captureAll = false;` | keep records without stats (missions) |
| [21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.h#L21) | `const Loc *tagLoc = nullptr;` | English descriptions for the taggers |

**[Line 25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.h#L25)** · above `Loc scanEntityDir(const RecordStore &store, const QString &relDir, const EnhancementFn &fn, const Loc &loc,`

{loc key: augmented value} for every record under records/&lt;relDir>.

**[Lines 29–30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Categories.h#L29-L30)** · above `std::pair<int, int> mirrorScitemSiblings(Loc &out, const Loc &loc);`

Copies enhanced component values onto the other loc-key spellings the game may render. Returns (scitem siblings, legacy siblings).

## `Common.cpp`

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.cpp#L35)** · above `QString localizationKey(Node root, const char *attr)`

The first Localization element whose `attr` holds a usable "@key".

**[Line 103](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.cpp#L103)** · in `fmt`, on `return py::repr(v);`

int(round(nan)) raises; str(value) is what shows

**[Line 116](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.cpp#L116)** · in `fmt`, on `return qs(*value);`

not a number: shown as is, without the unit

**[Lines 196–197](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.cpp#L196-L197)** · in `synthesizeDescription`, above `return parts.isEmpty() ? QString(key).replace(u'_', u' ') : parts.join(u'\n');`

A real newline: discovered entries are the one place the Python joins with "\\n" rather than the literal "\\\\n".

## `Common.h`

**[Lines 12–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L12-L15)** · above `namespace core::enh {`

Shared pieces of the enhancements generator (scripts/generate\_enhancements\_ini.py): the section separators, stat number formatting, loc-key extraction from records. Values use the in-INI literal "\\n" (backslash, n) as their line break.

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L18)** · above `using Loc = IniMap;`

base.ini, and every output dict: insertion-ordered like a Python dict.

**[Line 25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L25)** · on `inline constexpr double kOverheatPlaceholder = 450'000;`

no real overheat stat

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L28)** · above `QString humanizeKey(QStringView key);`

"Eckhart\_Nyx\_DefendShip" -> "Eckhart Nyx DefendShip".

**[Lines 31–32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L31-L32)** · above `QString appendEnhancements(const QString &existing, const QString &block,`

The stats block after (or, with `prepend`, before) the prose, replacing any stats/mission-details block from an earlier run.

**[Lines 36–37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L36-L37)** · above `QString fmt(const std::optional<std::string_view> &value, QStringView unit = {}, int decimals = 0);`

\_fmt: "?" for nothing; float(value) as "1,234" (rounded half to even) or with `decimals` places, then the unit; text that isn't a number as is.

**[Line 45](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L45)** · above `std::optional<double> toFloat(const std::optional<std::string_view> &value);`

float(attribute): nothing when absent or not a number.

**[Line 49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L49)** · above `bool isSentinelLocRef(std::string_view ref);`

CIG's LOC\_UNINITIALIZED &amp; co. ("@"-prefixed or not); an empty ref counts.

**[Line 54](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L54)** · above `QString locKey(Node root);`

The first Localization element's @Description / @Name key ("" if none).

**[Line 57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L57)** · above `QString missionLocKey(Node root);`

The description attribute of a MissionBrokerEntry record.

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L60)** · above `QString synthesizeDescription(Node root, const QString &xmlFile, const QString &key);`

A stand-in description for an entity base.ini doesn't know.

**[Line 63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L63)** · above `QString extractItemSize(QStringView cls);`

"COOL\_AEGS\_S01\_Bracer\_SCItem" -> "S1".

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L66)** · above `std::string_view polyType(Node el);`

\_\_polymorphicType, else the element's tag.

**[Lines 69–70](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L69-L70)** · above `QString recordClassName(Node root, const QString &fallback);`

The root tag's part after the first '.' (tag.split(".", 1)\[1\]), else `fallback`; and after the last '.' (tag.split(".")\[-1\]), else the tag.

**[Line 74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Common.h#L74)** · above `QString fileStem(const QString &path);`

The file name without its extension, as Path.stem.

## `Context.h`

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Context.h#L13)** · above `namespace core::enh {`

Everything the category generators read: main()'s ctx dict.

In `struct Context`:

| Line | Code | Note |
|---|---|---|
| [19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Context.h#L19) | `const Loc *loc = nullptr;` | base.ini of the language being generated |
| [20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Context.h#L20) | `const Loc *tagLoc = nullptr;` | the English base.ini (== loc on an English run) |

**[Line 33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Context.h#L33)** · in `struct Context`, on `QHash<QString, QString> missionHeaders;`

details / blueprints / items / blueprint\_data

In `struct Context`:

| Line | Code | Note |
|---|---|---|
| [35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Context.h#L35) | `QHash<QString, bool> missionDetailFields;` | missing = shown |
| [36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Context.h#L36) | `QHash<QString, bool> missionTitleTags;` | missing = shown |

**[Line 40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Context.h#L40)** · in `struct Context`, above `const tags::TagConfig &config(const QString &category) const;`

The user's config for a category, else the default.

## `Crafting.cpp`

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L22)** · in `collectionItemKeys`, above `static const QSet<QString> keys = {`

Collection-mission objectives (#97).

**[Line 75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L75)** · above `void sortCaseless(QStringList &list)`

sorted(..., key=str.lower), stable.

**[Line 82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L82)** · above `bool pathLess(const QString &a, const QString &b)`

Windows Path ordering: lower-cased components, compared as lists.

**[Line 379](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L379)** · in `commodityTag`, on `constexpr int kMaxCodes = 4;`

longer tags overflow the Fabricator (#208)

**[Line 409](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L409)** · in `generateCommodityJournal`, above `const auto materialUuid = [&](Node el) -> QString {`

Material UUIDs: CraftingCost\_Resource@resource and CraftingCost\_Item@entityClass.

**[Line 432](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L432)** · in `generateCommodityJournal`, above `QHash<QString, QString> uuidNames;`

UUID -> commodity, by finding the UUID in carryable records.

**[Line 459](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L459)** · in `generateCommodityJournal`, above `OrderedMap<std::vector<std::pair<QString, QString>>> commodityItems;`

Commodity -> (category, crafted item) for every blueprint.

**[Line 545](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L545)** · in `generateCommodityJournal`, above `for (const QString &nameKey : collectionItemKeys()) {`

Collection objectives that aren't crafting materials.

**[Line 556](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L556)** · in `generateCommodityJournal`, above `Loc journal;`

The Mining Compendium, restructured per mineral.

**[Line 581](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L581)** · in `generateCommodityJournal`, on `mineralCrafting.insert(k, condensed);`

first writer wins

**[Line 599](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.cpp#L599)** · in `generateCommodityJournal`, above `if (const QString rsTag = formatRsTag({oreKey}); !rsTag.isEmpty()) {`

The flat base value only (MINEABLE\_RS\_VALUES), not the steps.

## `Crafting.h`

**[Lines 12–13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.h#L12-L13)** · above `namespace core::enh {`

Commodities used in crafting (\[CF|QDRV|...\] name tags, BLUEPRINT DATA and Locations sections) and the Mining Compendium journal.

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.h#L18)** · on `QString craftUsageKey(const QString &categoryPath);`

"" to skip

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.h#L21)** · on `QStringList condenseCraftedItems(const std::vector<std::pair<QString, QString>> &items);`

(category, name)

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.h#L22)** · above `QHash<QString, QStringList> parseCompendiumLocations(const QString &content);`

Mining Compendium "Mineral - loc, loc" paragraphs: lower-cased mineral -> sorted locations.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Crafting.h#L29)** · above `std::pair<Loc, Loc> generateCommodityJournal(const Context &ctx);`

(commodity output, journal output).

## `Generator.cpp`

**[Lines 28–29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.cpp#L28-L29)** · above `constexpr std::pair<const char *, const char *> kEarnableShipNames[] = {`

Earnable ships whose loc key doesn't tell them from the pledge version (exec-hangar PYX, Wikelo WIK). Empty entries are placeholders.

**[Line 72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.cpp#L72)** · above `bool writeSorted(const QString &path, const Loc &entries)`

write\_ini: sorted by key, '\\n' written as CRLF, UTF-8 without BOM.

**[Line 223](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.cpp#L223)** · in `generateEnhancements`, above `{`

Wave 1: independent lookups.

**[Line 261](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.cpp#L261)** · in `generateEnhancements`, above `Loc outComponents, outMissiles, outShipWeapons, outFpsWeapons, outShips, outMissions, outCommodities,`

Wave 2: the categories.

**[Line 297](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.cpp#L297)** · in `generateEnhancements`, above `if (!options.patchesDir.isEmpty()) {`

Workarounds for CIG loc-pointer bugs the game reads straight from the p4k.

## `Generator.h`

**[Lines 16–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L16-L19)** · above `namespace core {`

The enhancements generator: the nine \*\_enhancements.ini files Smart Citizen layers over base.ini, built from the DataForge XML cache. Output matches scripts/generate\_enhancements\_ini.py byte for byte. Lookups run in parallel first, then the category passes.

**[Line 26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L26)** · above `inline const QStringList kGeneratorCategories = {`

Category ids, as Smart Citizen names them.

In `struct GeneratorOptions`:

| Line | Code | Note |
|---|---|---|
| [41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L41) | `QString baseIni;` | output goes beside it |
| [42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L42) | `QString englishBaseIni;` | annotation source on a non-English run; empty: baseIni |
| [43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L43) | `QString forgeDir;` | contains raw/libs/foundry/records |
| [44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L44) | `std::optional<QSet<QString>> categories;` | nothing: all |
| [45](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L45) | `QString patchesDir;` | loc-string workarounds; empty: none |

**[Line 47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L47)** · in `struct GeneratorOptions`, on `QMap<QString, tags::TagConfig> tagConfigs;`

missing categories use defaults

**[Line 53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L53)** · in `struct GeneratorOptions`, on `QHash<QString, bool> missionTitleTags;`

"rep\_track" defaults off in the app

**[Line 58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L58)** · in `struct GeneratorOptions`, on `int threads = 0;`

0: one per core

**[Line 63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L63)** · in `struct GeneratorResult`, on `QStringList files;`

written, absolute

**[Line 67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L67)** · above `QString outputFileName(const QString &category);`

The output file for a category id.

**[Lines 70–71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L70-L71)** · above `GeneratorOptions optionsFromSettings(Settings &settings);`

Everything but the paths, as the app's settings have it (what \_run\_enhancements\_generation hands the worker).

**[Lines 74–75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Generator.h#L74-L75)** · above `void applyOptionsJson(GeneratorOptions &options, const QJsonObject &json);`

Overrides from the parity runner's options JSON (keys as in tools/parity/run\_python\_generator.py); missing keys keep their value.

## `Lookups.cpp`

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.cpp#L15)** · above `QSet<QString> relativeParts(const RecordStore &store, const QString &path)`

Path parts below the records root, lower-cased, file name included.

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.cpp#L61)** · in `buildScitemLookups`, above `static const std::array<std::pair<const char *, const char *>, 5> subdirTypes = {{`

Subdir -> component type, in the Python dict's order.

**[Lines 119–120](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.cpp#L119-L120)** · in `buildScitemLookups`, above `const bool miningLaser = inWeapons && findDescendant(root, "SEntityComponentMiningLaserParams");`

Weapons never carry a component tag (#220), except ship-mounted mining lasers (#266).

**[Line 138](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.cpp#L138)** · in `buildScitemLookups`, above `if (!tag.isEmpty() && !typeless.match(tag).hasMatch())`

A typeless "\[S1-A\]" means nothing in a blueprint list (#160).

**[Line 189](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.cpp#L189)** · in `buildReputationLookup`, on `out.insert(qs(uuid), qint64(std::trunc(*v)));`

int(float(...))

## `Lookups.h`

**[Lines 12–14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L12-L14)** · above `namespace core::enh {`

The lookups the generator builds before its category passes: ammo, SCItem, controller and armor lookups, and the reputation / standings tables.

**[Line 17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L17)** · above `RecordLookup buildAmmoLookup(const RecordStore &store, const QString &relDir);`

ammoparams/&lt;kind>: \_\_ref (else file stem) -> record.

In `struct ScitemLookups`:

| Line | Code | Note |
|---|---|---|
| [22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L22) | `MagazineLookup magazines;` | entity class -> (ammo record, capacity) |
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L23) | `QHash<QString, QString> entityNames;` | \_\_ref -> display name |
| [24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L24) | `QHash<QString, QString> entityNamesByFilename;` | lower-cased stem -> display name |
| [25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L25) | `QHash<QString, QString> entityNameTags;` | \_\_ref -> component tag for blueprint lists |

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L30)** · above `RecordLookup buildControllerLookup(const RecordStore &store);`

ships/controller/controller\_flight\_&lt;class>.xml, by lower-cased class.

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L32)** · above `RecordLookup buildArmorLookup(const RecordStore &store);`

ships/armor/\*.xml, by lower-cased class name.

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L35)** · above `QHash<QString, qint64> buildReputationLookup(const RecordStore &store);`

reward \_\_ref -> int(float(reputationAmount)).

In `struct Standings`:

| Line | Code | Note |
|---|---|---|
| [40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L40) | `QHash<QString, QString> ranks;` | standing \_\_ref -> rank display name |
| [41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Lookups.h#L41) | `QHash<QString, QString> tracks;` | standing \_\_ref -> reputation track name |

## `MissionDetails.cpp`

**[Line 53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L53)** · above `qint64 requireInt(std::string_view text)`

Python int() of a count attribute: anything else raises.

**[Line 65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L65)** · in `struct SpawnKeyword`, on `const char *kind;`

"ship", "npc" or nullptr for either

**[Lines 70–72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L70-L72)** · above `constexpr SpawnKeyword kSpawnKeywords[] = {`

Earlier entries win: specific names, factions, civilians, objectives, allies (hostile in mercenary context), NPC roles, generic hostile words, wave/tier rollups, the generic friendly catch-all.

**[Line 105](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L105)** · on `{"civillian", nullptr, Spawn::Friendly, "Civilians"},`

CIG typo

**[Line 131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L131)** · on `{"reinforcments", nullptr, Spawn::Hostile, "Reinforcements"},`

CIG typo

**[Line 154](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L154)** · above `std::optional<std::pair<Spawn, QString>> wrapperHostileFallback(Node group)`

A player-relative MissionProperty wrapper rescues an unclassified group.

**[Line 268](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L268)** · in `expandNestedRouteVars`, above `const auto strict = [](const std::vector<RouteTokens> &per) {`

Strict: a variant without the var means it may not register.

**[Line 387](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L387)** · in `extractSpawnCounts`, above `if (name.contains(u"turret", Qt::CaseInsensitive))`

Turrets are reported on their own line.

**[Line 428](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L428)** · in `formatSpawnLines`, above `QStringList lines;`

Unknown is never shown (#187).

**[Line 464](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L464)** · in `extractTurretInfo`, on `if (getOr(prop, "missionVariableName") != "OverrideTurretHosility_BP")`

CIG's spelling

**[Line 539](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L539)** · in `extractMissionXp`, above `const std::vector<Node> outcomes =`

The success outcome, primary faction only (as SCMDB shows it).

**[Lines 582–583](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L582-L583)** · in `enhancementsMission`, above `const bool ambiguous = spawnAmbiguousKeys && spawnAmbiguousKeys->contains(key);`

\#165: a description shared by missions with different hostiles can't show one count for them.

**[Line 594](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionDetails.cpp#L594)** · in `enhancementsMission`, above `}`

The Python swallows the error and keeps the lines it had.

## `MissionRewards.cpp`

Sections: resource signatures · contract generators

**[Lines 45–46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L45-L46)** · above `const std::vector<std::pair<QSet<QString>, QString>> &poolLabelOverrides()`

Manual labels for pools CIG puts behind one shared description (#360), keyed by the pool's exact item set. English only by construction.

**[Line 74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L74)** · in `poolLabelOverride`, above `for (const auto &[set, label] : poolLabelOverrides()) {`

A near miss means CIG changed a tracked pool: worth a maintainer's look.

**[Line 99](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L99)** · in `stripCigSizePrefix`, on `if (m.hasMatch() && m.capturedView(1).toLongLong() <= 20)`

larger is part of a name ("S71 Rifle")

In `buildBlueprintPoolLookup`:

| Line | Code | Note |
|---|---|---|
| [152](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L152) | `QString stem;` | lower-cased, bp\_ prefix removed |
| [153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L153) | `QString fallback;` | filename-derived name |

**[Lines 192–193](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L192-L193)** · in `buildBlueprintPoolLookup`, above `QString name;`

The entity's own name by UUID, else by file stem, else the file name made readable.

**[Lines 275–276](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L275-L276)** · in `buildBlueprintBodyParts`, above `std::sort(entries.begin(), entries.end(), [](const Entry &a, const Entry &b) {`

By (system/label keys, header, fingerprint): deterministic whatever order the contracts were scanned in.

**[Line 295](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L295)** · in `buildBlueprintBodyParts`, above `QHash<QString, int> headerCounts;`

Colliding headers are told apart by their first item, then a number.

### resource signatures

**[Line 324](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L324)** · above `const OrderedMap<int> &mineableRsValues()`

Curated per-ore base RS values (not in DataForge).

### contract generators

**[Line 474](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L474)** · above `std::vector<Node> allContracts(Node root)`

Concatenated .//CareerContract and .//Contract matches.

In `struct RsTags`:

| Line | Code | Note |
|---|---|---|
| [485](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L485) | `QHash<QString, QString> titleTags;` | title key -> "\[RS ####/...\]" |
| [486](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L486) | `QHash<QString, QStringList> descOres;` | desc key -> ores |

**[Line 531](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L531)** · above `QString variantLabelShort(const QString &debugName)`

The region or distinguishing token of a contract debugName.

**[Line 559](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L559)** · above `struct PoolEntry`

title -> system -> pool identity -> (label, items).

**[Lines 641–642](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L641-L642)** · in `scanContractGenerators`, above `const SpawnBreakdown handlerSpawns = extractSpawnCounts(`

Handler-scope spawns only, not the union of every child contract's roster (#186).

**[Lines 664–665](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L664-L665)** · in `scanContractGenerators`, above `if (isSentinelKey(titleKey))`

Never augment CIG's sentinel keys: their text shows wherever a reference fails to bind.

**[Lines 673–674](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L673-L674)** · in `scanContractGenerators`, above `bool hasBp = false;`

This contract's pools, grouped by rank label; keyed below by its own pool set (#360).

**[Line 679](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L679)** · in `scanContractGenerators`, on `byLabel;`

label -> (uuids, items)

**[Lines 722–723](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L722-L723)** · in `scanContractGenerators`, above `qint64 successXp = 0, failureXp = 0;`

XP: the first positive legacy reward is success, the first negative failure.

**[Line 780](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L780)** · in `scanContractGenerators`, above `for (const Node sub : findAll(contract, ".//subContracts/SubContract")) {`

Sub-contracts override title/desc only.

**[Line 801](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L801)** · in `scanContractGenerators`, above `}`

One malformed contract is skipped, as in the Python.

**[Line 811](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L811)** · in `scanContractGenerators`, above `for (auto &[title, variants] : scan.missions)`

Stanton first, then the rest alphabetically.

**[Line 835](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L835)** · in `generateMissions`, above `const bool overridesOk = ctx.tagLoc == ctx.loc;`

Overrides are keyed on English names: only on an English run.

**[Line 855](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L855)** · in `generateMissions`, above `QSet<QString> spawnAmbiguous;`

\#165: descriptions shared by missions with different hostile rosters.

**[Line 906](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L906)** · in `generateMissions`, above `QHash<QString, QSet<QString>> puTitleToDescs;`

pu\_missions titles -> their descriptions; haul descriptions (#102).

**[Line 927](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L927)** · in `generateMissions`, above `const auto sortedDescs = [](const QSet<QString> &set) {`

Route bodies in a fixed order: the Python iterates a set here.

**[Line 981](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L981)** · in `generateMissions`, above `bool survivingNoBpCargo = false;`

Any PU cargo-delivery description of this title outside the CG ones.

**[Line 1057](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L1057)** · in `generateMissions`, above `QStringList descKeys;`

\#151: a description key equal to the title key gets no body.

**[Line 1153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L1153)** · in `generateMissions`, on `const int pct = int(variantChance * 100);`

truncates, as int() does

**[Line 1219](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L1219)** · in `generateMissions`, on `out.insert(descKey, text);`

a later title has the blueprints

**[Line 1223](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L1223)** · in `generateMissions`, above `for (const auto &[titleKey, variants] : scan.missions) {`

Drop pu-only descriptions under BP titles, except hauls (#31, #102).

**[Lines 1231–1232](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L1231-L1232)** · in `generateMissions`, above `QSet<QString> orphans = puTitleToDescs.value(titleKey);`

A named copy: subtract() returns a reference into its object, and a temporary in a range-for initializer dies before the loop body runs.

**[Line 1240](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/MissionRewards.cpp#L1240)** · in `generateMissions`, above `OrderedMap<std::vector<qint64>> puTitleXps;`

XP for titles only pu\_missions reach.

## `Missions.h`

Sections: engagement and routes · spawns · mission details · blueprints · resource signatures (Battaglia scan/mining contracts) · the category

**[Lines 15–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L15-L18)** · above `namespace core::enh {`

Mission titles and descriptions: the MISSION DETAILS body (engagement, difficulty, spawns, reputation, turrets), haul routes in titles, the POTENTIAL BLUEPRINTS / ITEM REWARDS sections from contract generators, and the Battaglia RS tags.

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L21)** · above `template <class V> class OrderedMap`

An insertion-ordered map with QString keys (a Python dict).

### engagement and routes

| Line | Code | Note |
|---|---|---|
| [55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L55) | `QString classifyMissionEngagement(const QString &locKey);` | "Ship", "FPS", "FPS &amp; Ship" |
| [56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L56) | `QString routeTokenRole(const QString &var);` | "from", "to" or "" |

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L61)** · on `using RouteTokens = OrderedMap<QString>;`

var -> "\~mission(Var|Mod)"

**[Line 65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L65)** · above `QString deriveRouteFragment(const QList<const QString *> &bodies, const tags::TagConfig *config,`

The route core for a haul title ("A > B"), "" when none applies.

**[Line 68](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L68)** · above `Loc sizeAbbreviationOverrides(const Loc &loc, const QSet<QString> &shortenedSizes);`

Cargo-grade words shortened at their loc keys ("Extra Small" -> "XS").

### spawns

**[Line 74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L74)** · above `struct SpawnBreakdown`

Per bucket: label -> count.

### blueprints

In `struct BlueprintPools`:

| Line | Code | Note |
|---|---|---|
| [108](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L108) | `QHash<QString, QStringList> items;` | pool \_\_ref -> sorted item names |
| [109](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L109) | `QHash<QString, QString> names;` | pool \_\_ref -> lower-cased filename stem |

**[Line 117](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L117)** · above `using FingerprintMap = std::vector<std::pair<QStringList, std::vector<std::pair<QString, QString>>>>;`

One fingerprint (item list) -> the (system, label) pairs that produced it.

### resource signatures (Battaglia scan/mining contracts)

**[Line 127](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Missions.h#L127)** · above `QStringList battagliaContractOres(Node contract);`

The ores a Battaglia contract targets, in ResourceType order, deduplicated.

## `RecordStore.cpp`

**[Line 73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.cpp#L73)** · in `RecordStore::scan`, above `while (!dir.isEmpty()) {`

Register the directory chain up to the root.

**[Line 131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.cpp#L131)** · in `RecordStore::indexRglob`, above `std::sort(files.begin(), files.end(),`

The index sorts each directory's path strings.

## `RecordStore.h`

**[Lines 10–16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L10-L16)** · above `namespace core::enh {`

The DataForge XML cache (&lt;forge>/raw/libs/foundry/records), listed once. Lists come back in the order the Python generator saw files, because when two records share a loc key the last one wins: pathlib's rglob order (a directory's own files when its parent is scanned, its subdirectories later from a LIFO stack), with each directory's files sorted by path for the cached index. Directory listings follow NTFS's order (upper-cased UTF-16 compare). Paths are absolute with forward slashes.

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L22)** · in `class RecordStore`, above `static std::shared_ptr<const RecordStore> scan(const QString &recordsDir);`

Lists every \*.xml under `recordsDir`; nothing when it doesn't exist.

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L30)** · in `class RecordStore`, above `QStringList indexRglob(const QString &relDir) const;`

\_index\_rglob(xml\_path\_index, records/&lt;relDir>, records).

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L32)** · in `class RecordStore`, above `QStringList filesIn(const QString &relDir) const;`

The index's own list for exactly records/&lt;relDir>.

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L34)** · in `class RecordStore`, above `QStringList rglob(const QString &relDir) const;`

(records/&lt;relDir>).rglob("\*.xml").

**[Line 36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L36)** · in `class RecordStore`, above `QStringList glob(const QString &relDir, const QString &pattern) const;`

(records/&lt;relDir>).glob(pattern) with a "\*"/"?" wildcard on file names.

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L39)** · in `class RecordStore`, above `static bool ntfsLess(const QString &a, const QString &b);`

NTFS directory order for two names.

In `struct Dir`:

| Line | Code | Note |
|---|---|---|
| [45](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L45) | `QStringList subdirs;` | NTFS order |
| [46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L46) | `QStringList files;` | \*.xml names, NTFS order |

**[Line 49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L49)** · in `class RecordStore`, above `QStringList walkOrder(const QString &rel) const;`

Directories in the order rglob yields their files, starting at `rel`.

In `class RecordStore`:

| Line | Code | Note |
|---|---|---|
| [53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L53) | `QHash<QString, Dir> dirs_;` | "" is the records root; '/'-separated |
| [54](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/RecordStore.h#L54) | `QStringList indexOrder_;` | directories with files, in the index's key order |

## `Stats.cpp`

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L27)** · above `bool setAndNonZero(const std::optional<std::string_view> &v)`

`v not in (None, "0", "0.0")`

**[Line 43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L43)** · above `QString f0(double v)`

f"{v:,.0f}", f"{v:.2f}" and friends.

**[Line 106](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L106)** · above `std::optional<double> damageValue(Node info, const char *attr)`

float(info.get(attr, 0)): a missing attribute is 0; nothing for junk.

**[Line 257](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L257)** · in `ammoDamageBreakdown`, above `const std::vector<Node> infos = iter(ammoRoot, "DamageInfo");`

The first DamageInfo anywhere.

**[Line 330](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L330)** · in `enhancementsMissile`, above `const auto positive = [](const std::optional<std::string_view> &v) -> std::optional<double> {`

Positive float of a truthy, non-"0" attribute value.

**[Line 394](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L394)** · in `enhancementsMissile`, above `const auto optFloat = [](const std::optional<std::string_view> &v) -> std::optional<double> {`

Lock range from targetingParams' lockRangeMin / lockRangeMax.

**[Line 488](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L488)** · in `empty`, above `if (minV && maxV && *maxV > 0)`

Both must parse: one bad number voids the line, as the shared try block does.

**[Lines 563–564](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L563-L564)** · in `enhancementsQuantumDrive`, above `Node params = findByType(root, "SQuantumDriveParams");`

The 4.x rework dropped the \_\_type marker: try the typed form, then the bare &lt;params> child.

**[Line 621](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.cpp#L621)** · above `void energyHeatWear(QStringList &parts, Node fa)`

The beam parts shared by mining lasers and salvage tools.

## `Stats.h`

**[Lines 16–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.h#L16-L19)** · above `namespace core::enh {`

The "--- STATS ---" blocks for components, missiles, weapons and ships, read from DataForge records. Each returns the block (lines joined by the literal "\\n"), "" for no stats; a PyError is the Python raising, which makes the scan skip that record.

**[Lines 22–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.h#L22-L24)** · above `class PyError final : public std::runtime_error`

Raised only through raise(): copying it is private, so it cannot be sliced, yet the throw (which needs that copy constructor) is allowed from inside the class. Handlers catch it by reference.

**[Line 36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.h#L36)** · above `double requireFloat(const std::optional<std::string_view> &value);`

float(text), raising like Python on anything else.

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.h#L39)** · above `std::optional<std::string_view> firstSet(Node el, std::initializer_list<const char *> names);`

The first attribute in `names` with a non-empty value (an `a or b or c`).

**[Line 50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.h#L50)** · in `struct DamageBreakdown`, on `std::vector<std::pair<QString, double>> parts;`

label -> amount, first-seen order

**[Line 64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.h#L64)** · above `using MagazineLookup = QHash<QString, std::pair<QString, QString>>;`

magazine entity class -> (ammoParamsRecord, maxAmmoCount).

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Stats.h#L66)** · above `QString enhancementsWeapon(Node root, const RecordLookup &ammo, const Loc *loc,`

`magazines` is non-null on the FPS path only.

## `Tags.cpp`

**[Lines 13–14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L13-L14)** · above `const QHash<QString, QString> &itemTypeAbbrev()`

Item Type -> abbreviation, the Class: stand-in for lean items. Ship-weapon types map to the strings-tab damage letters (E/B/D/EMP).

**[Line 36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L36)** · in `itemTypeAbbrev`, on `{QStringLiteral("Plasma Canon"), QStringLiteral("E")},`

CIG typo

**[Line 57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L57)** · above `const QRegularExpression &sizeLineRe()`

"Size: 1" or "Size: S0" in description text; the digits only.

**[Line 86](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L86)** · above `QString sizeFromNameAttr(Node root)`

"\_S0\*(\\d+)\_" on the record's Name attribute, as a plain number.

**[Line 125](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L125)** · in `componentNameTag`, above `QString size = sizeFromDesc(desc);`

Size: the description, then the class name, the Name loc key, AttachDef.

**[Lines 180–181](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L180-L181)** · in `componentNameTag`, above `const tags::Mapping &classes = tags::defaultKindMappings().value(QStringLiteral("class"));`

Strict path: the full trio with a known class goes through the Tag Builder, so the user's component config applies.

**[Line 194](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L194)** · in `componentNameTag`, above `return QStringLiteral("[%1-S%2-%3]").arg(classes.value(className)[1], size, grade);`

Every element disabled: the legacy hardcoded shape.

**[Line 198](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L198)** · in `componentNameTag`, above `QString typeAbbrev;`

Fallback: classify by Item Type when Class: is missing or unknown.

**[Line 320](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L320)** · in `shipWeaponNameTagger`, above `QString damage;`

The ammo's largest damage type, by its full mapping name.

**[Lines 336–337](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L336-L337)** · in `shipWeaponNameTagger`, above `if (damage.isEmpty())`

EMP devices and tractor beams have no damage: no tag, except that mining lasers get the component Type+Size shape (#266).

**[Line 367](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.cpp#L367)** · above `QString descKeyFor(const QString &nameKey)`

key\[:-len("\_Name")\] + "\_Desc" for a key ending in "\_name" (any case).

## `Tags.h`

**[Lines 13–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L13-L15)** · above `namespace core::enh {`

Name tags the generator puts on item names ("\[MIL-S1-A\] Bracer", "\[IR-S2\] Arrester", "\[Energy-S3\] ..."), read from the item's description text and record. An empty string stands for Python's None.

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L18)** · above `struct RecordLookup`

Records keyed by \_\_ref (ammo), kept alive with their documents.

**[Line 26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L26)** · above `using NameTagger = std::function<QString(const QString &desc, Node root)>;`

(description, record) -> tag or "".

**[Lines 29–30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L29-L30)** · above `QString componentNameTag(const QString &desc, Node root, const tags::TagConfig *config = nullptr,`

\_component\_name\_tag: the full Size/Grade/Class trio renders through the Tag Builder; leaner items fall back to \[TYPE-Sx(-grade)\] from Item Type.

**[Lines 35–36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L35-L36)** · above `std::optional<tags::TagConfig> miningLaserTagConfig(const tags::TagConfig *componentsConfig);`

Type(+Size) config for mining lasers from the components config; nothing when the Type element is off.

**[Lines 41–42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L41-L42)** · above `NameTagger shipWeaponNameTagger(const RecordLookup &ammo, const tags::TagConfig *config,`

\_ship\_weapon\_name\_tag\_factory: damage type of the weapon's ammo plus size; mining lasers get the component Type+Size shape instead.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L48)** · above `QString bareTypeTagFromDesc(const QString &desc, const tags::TagConfig *componentsConfig);`

Type-only tag for size-less items whose "Item Type:" is Fuel Nozzle.

**[Line 50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L50)** · above `Loc bareTypeTags(const Loc &loc, const tags::TagConfig *componentsConfig);`

Those tags on each \*\_Name whose \*\_Desc qualifies (and its \_short).

**[Line 52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L52)** · above `QHash<QString, QString> bareTypeNameTagLookup(const Loc &loc, const tags::TagConfig *componentsConfig);`

Display name -> bare-type tag, for blueprint lists.

**[Line 55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Tags.h#L55)** · above `const tags::TagConfig &defaultTagConfig(const QString &category);`

The default config for a Tag Builder category (process-wide).

## `Xml.cpp`

In `struct Step`:

| Line | Code | Note |
|---|---|---|
| [12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.cpp#L12) | `bool descendant = false;` | reached through "//" |
| [13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.cpp#L13) | `std::string_view tag;` | "\*" matches any element |
| [14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.cpp#L14) | `std::string_view attr;` | predicate \[@attr\] / \[@attr='value'\] |

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.cpp#L18)** · above `std::vector<Step> compile(std::string_view path)`

".//a/b\[@x='y'\]" -> steps. Only the forms the generator uses.

**[Line 40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.cpp#L40)** · in `compile`, on `std::string_view pred = part.substr(open + 1, part.size() - open - 2);`

@attr='v'

**[Line 78](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.cpp#L78)** · above `template <class Visit> bool select(Node context, const std::vector<Step> &steps, std::size_t i, Visit &visit)`

Runs the steps from `context`; `visit` returns false to stop early.

## `Xml.h`

**[Lines 12–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L12-L15)** · above `namespace core::enh {`

lxml.etree, as the enhancements generator uses it, over pugixml: parse a record, ElementPath find/findall ("tag", "a/b", ".//tag", ".//tag\[@attr='v'\]"), iter() in document order including the element itself, get() that tells a missing attribute from an empty one.

**[Lines 20–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L20-L21)** · above `class XmlDoc`

A parsed DataForge record; null when the file is missing or not XML (lxml's ParseError).

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L27)** · in `class XmlDoc`, on `static XmlDoc parse(std::string_view text);`

tests

**[Line 41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L41)** · above `std::optional<std::string_view> get(Node n, const char *name);`

el.get(name): nothing when the attribute is absent.

**[Line 43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L43)** · above `std::string_view getOr(Node n, const char *name, std::string_view fallback = {});`

el.get(name, default).

**[Line 52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L52)** · above `Node find(Node n, std::string_view path);`

ElementPath.

**[Line 56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L56)** · above `std::vector<Node> iter(Node n, std::string_view tag = {});`

el.iter(tag) / el.iter(): the element and its descendants, document order.

**[Line 58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L58)** · on `template <class Visit> void forEachElement(Node n, Visit &&visit)`

visit(Node) -> bool: false stops

**[Line 78](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L78)** · above `std::vector<Node> children(Node n);`

list(el): element children.

**[Line 81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L81)** · above `Node findDescendant(Node root, std::string_view tagName);`

The generator's helpers.

| Line | Code | Note |
|---|---|---|
| [82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L82) | `Node findDescendant(Node root, std::string_view tagName);` | \_find: ".//tag" |
| [83](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L83) | `Node findByType(Node root, std::string_view typeName);` | \_find\_by\_type |
| [84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/enhancements/Xml.h#L84) | `std::optional<std::string_view> attrOf(Node root, std::string_view tagName, const char *a…` | \_attr |
