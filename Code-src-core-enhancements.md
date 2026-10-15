# `src/core/enhancements`

Notes moved out of the source files in `src/core/enhancements`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Categories.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp)

**[Line 70](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp#L70)** · `if (options.generateNameTags && !loc.isEmpty()) {`

> The item_Name tag ([MIL-S1-A], [IR-S2], ...), and its _short.

**[Line 104](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp#L104)** · `QString graftStats(const QString &base, const QString &value)`

> The stats part of `value` grafted onto `base`, or `value` when it has none.

**[Line 111](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp#L111)** · `QString graftTag(const QString &base, const QString &value)`

> "Name [MIL-S1-A]" -&gt; "&lt;base&gt; [MIL-S1-A]", or `value` without a trailing tag.

**[Line 279](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp#L279)** · `const auto dispatch = [&ctx](Node root) {`

> Mining lasers share the folder with combat weapons.

**[Line 295](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp#L295)** · `const auto dispatch = [&ctx](Node root) {`

> Handheld salvage tools share the folder with combat weapons.

**[Line 308](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp#L308)** · `std::stable_sort(files.begin(), files.end(), [](const QString &a, const QString &b) {`

> sorted(Path(...)): Windows paths compare lower-cased.

**[Line 371](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.cpp#L371)** · `static const std::array<std::pair<const char *, const char *>, 7> effects = {{`

> CureLife pens: their descriptions are lore only.

## [`Categories.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h)

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h#L7-L9)** · `namespace core::enh {`

> The per-category passes over entity records: components, missiles, ship
> and FPS weapons, ships, medical consumables. Ports scan_entity_dir,
> scan_spaceships, _mirror_scitem_siblings and the _run_gen_* functions.

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h#L16)** · `std::function<QString(Node)> locKeyFn; // default: locKey`

> default: locKey

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h#L18)** · `NameTagger nameTagger; // default: componentNameTag`

> default: componentNameTag

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h#L21)** · `bool captureAll = false;     // keep records without stats (missions)`

> keep records without stats (missions)

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h#L22)** · `const Loc *tagLoc = nullptr; // English descriptions for the taggers`

> English descriptions for the taggers

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h#L26)** · `Loc scanEntityDir(const RecordStore &store, const QString &relDir, const EnhancementFn &fn, const Loc &loc,`

> {loc key: augmented value} for every record under records/&lt;relDir&gt;.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Categories.h#L30-L31)** · `std::pair<int, int> mirrorScitemSiblings(Loc &out, const Loc &loc);`

> Copies enhanced component values onto the other loc-key spellings the
> game may render. Returns (scitem siblings, legacy siblings).

## [`Common.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.cpp)

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.cpp#L35)** · `QString localizationKey(Node root, const char *attr)`

> The first Localization element whose `attr` holds a usable "@key".

**[Line 103](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.cpp#L103)** · `return py::repr(v); // int(round(nan)) raises; str(value) is what shows`

> int(round(nan)) raises; str(value) is what shows

**[Line 116](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.cpp#L116)** · `return qs(*value); // not a number: shown as is, without the unit`

> not a number: shown as is, without the unit

**[Line 196](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.cpp#L196-L197)** · `return parts.isEmpty() ? QString(key).replace(u'_', u' ') : parts.join(u'\n');`

> A real newline: discovered entries are the one place the Python joins
> with "\n" rather than the literal "\\n".

## [`Common.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L12-L15)** · `namespace core::enh {`

> Shared pieces of the enhancements generator (scripts/
> generate_enhancements_ini.py): the section separators, stat number
> formatting, loc-key extraction from records. Values use the in-INI
> literal "\n" (backslash, n) as their line break.

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L18)** · `using Loc = IniMap;`

> base.ini, and every output dict: insertion-ordered like a Python dict.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L25)** · `inline constexpr double kOverheatPlaceholder = 450'000; // no real overheat stat`

> no real overheat stat

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L28)** · `QString humanizeKey(QStringView key);`

> "Eckhart_Nyx_DefendShip" -&gt; "Eckhart Nyx DefendShip".

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L31-L32)** · `QString appendEnhancements(const QString &existing, const QString &block,`

> The stats block after (or, with `prepend`, before) the prose, replacing
> any stats/mission-details block from an earlier run.

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L36-L37)** · `QString fmt(const std::optional<std::string_view> &value, QStringView unit = {}, int decimals = 0);`

> _fmt: "?" for nothing; float(value) as "1,234" (rounded half to even) or
> with `decimals` places, then the unit; text that isn't a number as is.

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L45)** · `std::optional<double> toFloat(const std::optional<std::string_view> &value);`

> float(attribute): nothing when absent or not a number.

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L49)** · `bool isSentinelLocRef(std::string_view ref);`

> CIG's LOC_UNINITIALIZED &amp; co. ("@"-prefixed or not); an empty ref counts.

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L54)** · `QString locKey(Node root);`

> The first Localization element's @Description / @Name key ("" if none).

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L57)** · `QString missionLocKey(Node root);`

> The description attribute of a MissionBrokerEntry record.

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L60)** · `QString synthesizeDescription(Node root, const QString &xmlFile, const QString &key);`

> A stand-in description for an entity base.ini doesn't know.

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L63)** · `QString extractItemSize(QStringView cls);`

> "COOL_AEGS_S01_Bracer_SCItem" -&gt; "S1".

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L66)** · `std::string_view polyType(Node el);`

> __polymorphicType, else the element's tag.

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L69-L70)** · `QString recordClassName(Node root, const QString &fallback);`

> The root tag's part after the first '.' (tag.split(".", 1)[1]), else
> `fallback`; and after the last '.' (tag.split(".")[-1]), else the tag.

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Common.h#L74)** · `QString fileStem(const QString &path);`

> The file name without its extension, as Path.stem.

## [`Context.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h#L13)** · `namespace core::enh {`

> Everything the category generators read: main()'s ctx dict.

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h#L19)** · `const Loc *loc = nullptr;    // base.ini of the language being generated`

> base.ini of the language being generated

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h#L20)** · `const Loc *tagLoc = nullptr; // the English base.ini (== loc on an English run)`

> the English base.ini (== loc on an English run)

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h#L33)** · `QHash<QString, QString> missionHeaders; // details / blueprints / items / blueprint_data`

> details / blueprints / items / blueprint_data

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h#L35)** · `QHash<QString, bool> missionDetailFields; // missing = shown`

> missing = shown

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h#L36)** · `QHash<QString, bool> missionTitleTags;    // missing = shown`

> missing = shown

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Context.h#L40)** · `const tags::TagConfig &config(const QString &category) const;`

> The user's config for a category, else the default.

## [`Crafting.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp)

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L22)** · `static const QSet<QString> keys = {`

> Collection-mission objectives (#97).

**[Line 75](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L75)** · `void sortCaseless(QStringList &list)`

> sorted(..., key=str.lower), stable.

**[Line 82](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L82)** · `bool pathLess(const QString &a, const QString &b)`

> Windows Path ordering: lower-cased components, compared as lists.

**[Line 379](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L379)** · `constexpr int kMaxCodes = 4; // longer tags overflow the Fabricator (#208)`

> longer tags overflow the Fabricator (#208)

**[Line 409](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L409)** · `const auto materialUuid = [&](Node el) -> QString {`

> Material UUIDs: CraftingCost_Resource@resource and CraftingCost_Item@entityClass.

**[Line 432](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L432)** · `QHash<QString, QString> uuidNames;`

> UUID -&gt; commodity, by finding the UUID in carryable records.

**[Line 459](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L459)** · `OrderedMap<std::vector<std::pair<QString, QString>>> commodityItems;`

> Commodity -&gt; (category, crafted item) for every blueprint.

**[Line 545](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L545)** · `for (const QString &nameKey : collectionItemKeys()) {`

> Collection objectives that aren't crafting materials.

**[Line 556](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L556)** · `Loc journal;`

> The Mining Compendium, restructured per mineral.

**[Line 581](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L581)** · `mineralCrafting.insert(k, condensed); // first writer wins`

> first writer wins

**[Line 599](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.cpp#L599)** · `if (const QString rsTag = formatRsTag({oreKey}); !rsTag.isEmpty()) {`

> The flat base value only (MINEABLE_RS_VALUES), not the steps.

## [`Crafting.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.h#L12-L14)** · `namespace core::enh {`

> Commodities used in crafting ([CF|QDRV|...] name tags, BLUEPRINT DATA
> and Locations sections) and the Mining Compendium journal. Ports
> scan_crafting_blueprints and its helpers.

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.h#L19)** · `QString craftUsageKey(const QString &categoryPath); // "" to skip`

> "" to skip

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.h#L22)** · `QStringList condenseCraftedItems(const std::vector<std::pair<QString, QString>> &items); // (category, name)`

> (category, name)

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.h#L23)** · `QHash<QString, QStringList> parseCompendiumLocations(const QString &content);`

> Mining Compendium "Mineral - loc, loc" paragraphs: lower-cased mineral -&gt; sorted locations.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Crafting.h#L30)** · `std::pair<Loc, Loc> generateCommodityJournal(const Context &ctx);`

> (commodity output, journal output).

## [`Generator.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.cpp)

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.cpp#L28-L29)** · `constexpr std::pair<const char *, const char *> kEarnableShipNames[] = {`

> Earnable ships whose loc key doesn't tell them from the pledge version
> (exec-hangar PYX, Wikelo WIK). Empty entries are placeholders.

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.cpp#L72)** · `bool writeSorted(const QString &path, const Loc &entries)`

> write_ini: sorted by key, '\n' written as CRLF, UTF-8 without BOM.

**[Line 223](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.cpp#L223)** · `{`

> Wave 1: independent lookups.

**[Line 261](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.cpp#L261)** · `Loc outComponents, outMissiles, outShipWeapons, outFpsWeapons, outShips, outMissions, outCommodities,`

> Wave 2: the categories.

**[Line 297](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.cpp#L297)** · `if (!options.patchesDir.isEmpty()) {`

> Workarounds for CIG loc-pointer bugs the game reads straight from the p4k.

## [`Generator.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h)

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L16-L19)** · `namespace core {`

> The enhancements generator: the nine *_enhancements.ini files Smart
> Citizen layers over base.ini, built from the DataForge XML cache. Output
> matches scripts/generate_enhancements_ini.py byte for byte. Lookups run
> in parallel first, then the category passes.

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L26)** · `inline const QStringList kGeneratorCategories = {`

> Category ids, as Smart Citizen names them.

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L41)** · `QString baseIni;                         // output goes beside it`

> output goes beside it

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L42)** · `QString englishBaseIni;                  // annotation source on a non-English run; empty: baseIni`

> annotation source on a non-English run; empty: baseIni

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L43)** · `QString forgeDir;                        // contains raw/libs/foundry/records`

> contains raw/libs/foundry/records

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L44)** · `std::optional<QSet<QString>> categories; // nothing: all`

> nothing: all

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L45)** · `QString patchesDir;                      // loc-string workarounds; empty: none`

> loc-string workarounds; empty: none

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L47)** · `QMap<QString, tags::TagConfig> tagConfigs; // missing categories use defaults`

> missing categories use defaults

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L53)** · `QHash<QString, bool> missionTitleTags; // "rep_track" defaults off in the app`

> "rep_track" defaults off in the app

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L58)** · `int threads = 0; // 0: one per core`

> 0: one per core

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L63)** · `QStringList files; // written, absolute`

> written, absolute

**[Line 67](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L67)** · `QString outputFileName(const QString &category);`

> The output file for a category id.

**[Line 70](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L70-L71)** · `GeneratorOptions optionsFromSettings(Settings &settings);`

> Everything but the paths, as the app's settings have it (what
> _run_enhancements_generation hands the worker).

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Generator.h#L74-L75)** · `void applyOptionsJson(GeneratorOptions &options, const QJsonObject &json);`

> Overrides from the parity runner's options JSON (keys as in
> tools/parity/run_python_generator.py); missing keys keep their value.

## [`Lookups.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.cpp)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.cpp#L15)** · `QSet<QString> relativeParts(const RecordStore &store, const QString &path)`

> Path parts below the records root, lower-cased, file name included.

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.cpp#L61)** · `static const std::array<std::pair<const char *, const char *>, 5> subdirTypes = {{`

> Subdir -&gt; component type, in the Python dict's order.

**[Line 119](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.cpp#L119-L120)** · `const bool miningLaser = inWeapons && findDescendant(root, "SEntityComponentMiningLaserParams");`

> Weapons never carry a component tag (#220), except ship-mounted
> mining lasers (#266).

**[Line 138](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.cpp#L138)** · `if (!tag.isEmpty() && !typeless.match(tag).hasMatch())`

> A typeless "[S1-A]" means nothing in a blueprint list (#160).

**[Line 189](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.cpp#L189)** · `out.insert(qs(uuid), qint64(std::trunc(*v))); // int(float(...))`

> int(float(...))

## [`Lookups.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L12-L14)** · `namespace core::enh {`

> The lookups the generator builds before its category passes. Ports
> build_ammo_lookup, build_scitem_lookups, build_controller_lookup,
> build_armor_lookup and main()'s reputation / standings builders.

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L17)** · `RecordLookup buildAmmoLookup(const RecordStore &store, const QString &relDir);`

> ammoparams/&lt;kind&gt;: __ref (else file stem) -&gt; record.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L22)** · `MagazineLookup magazines;                      // entity class -> (ammo record, capacity)`

> entity class -&gt; (ammo record, capacity)

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L23)** · `QHash<QString, QString> entityNames;           // __ref -> display name`

> __ref -&gt; display name

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L24)** · `QHash<QString, QString> entityNamesByFilename; // lower-cased stem -> display name`

> lower-cased stem -&gt; display name

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L25)** · `QHash<QString, QString> entityNameTags;        // __ref -> component tag for blueprint lists`

> __ref -&gt; component tag for blueprint lists

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L30)** · `RecordLookup buildControllerLookup(const RecordStore &store);`

> ships/controller/controller_flight_&lt;class&gt;.xml, by lower-cased class.

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L32)** · `RecordLookup buildArmorLookup(const RecordStore &store);`

> ships/armor/*.xml, by lower-cased class name.

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L35)** · `QHash<QString, qint64> buildReputationLookup(const RecordStore &store);`

> reward __ref -&gt; int(float(reputationAmount)).

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L40)** · `QHash<QString, QString> ranks;  // standing __ref -> rank display name`

> standing __ref -&gt; rank display name

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Lookups.h#L41)** · `QHash<QString, QString> tracks; // standing __ref -> reputation track name`

> standing __ref -&gt; reputation track name

## [`MissionDetails.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp)

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L53)** · `qint64 requireInt(std::string_view text)`

> Python int() of a count attribute: anything else raises.

**[Line 65](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L65)** · `const char *kind; // "ship", "npc" or nullptr for either`

> "ship", "npc" or nullptr for either

**[Line 70](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L70-L72)** · `constexpr SpawnKeyword kSpawnKeywords[] = {`

> Earlier entries win: specific names, factions, civilians, objectives,
> allies (hostile in mercenary context), NPC roles, generic hostile words,
> wave/tier rollups, the generic friendly catch-all.

**[Line 105](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L105)** · `{"civillian", nullptr, Spawn::Friendly, "Civilians"}, // CIG typo`

> CIG typo

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L131)** · `{"reinforcments", nullptr, Spawn::Hostile, "Reinforcements"}, // CIG typo`

> CIG typo

**[Line 154](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L154)** · `std::optional<std::pair<Spawn, QString>> wrapperHostileFallback(Node group)`

> A player-relative MissionProperty wrapper rescues an unclassified group.

**[Line 268](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L268)** · `const auto strict = [](const std::vector<RouteTokens> &per) {`

> Strict: a variant without the var means it may not register.

**[Line 387](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L387)** · `if (name.contains(u"turret", Qt::CaseInsensitive))`

> Turrets are reported on their own line.

**[Line 428](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L428)** · `QStringList lines;`

> Unknown is never shown (#187).

**[Line 464](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L464)** · `if (getOr(prop, "missionVariableName") != "OverrideTurretHosility_BP") // CIG's spelling`

> CIG's spelling

**[Line 539](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L539)** · `const std::vector<Node> outcomes =`

> The success outcome, primary faction only (as SCMDB shows it).

**[Line 582](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L582-L583)** · `const bool ambiguous = spawnAmbiguousKeys && spawnAmbiguousKeys->contains(key);`

> #165: a description shared by missions with different hostiles
> can't show one count for them.

**[Line 594](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionDetails.cpp#L594)** · `}`

> The Python swallows the error and keeps the lines it had.

## [`MissionRewards.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp)

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L45-L46)** · `const std::vector<std::pair<QSet<QString>, QString>> &poolLabelOverrides()`

> Manual labels for pools CIG puts behind one shared description (#360),
> keyed by the pool's exact item set. English only by construction.

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L74)** · `for (const auto &[set, label] : poolLabelOverrides()) {`

> A near miss means CIG changed a tracked pool: worth a maintainer's look.

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L99)** · `if (m.hasMatch() && m.capturedView(1).toLongLong() <= 20) // larger is part of a name ("S71 Rifle")`

> larger is part of a name ("S71 Rifle")

**[Line 152](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L152)** · `QString stem;     // lower-cased, bp_ prefix removed`

> lower-cased, bp_ prefix removed

**[Line 153](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L153)** · `QString fallback; // filename-derived name`

> filename-derived name

**[Line 192](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L192-L193)** · `QString name;`

> The entity's own name by UUID, else by file stem, else the
> file name made readable.

**[Line 275](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L275-L276)** · `std::sort(entries.begin(), entries.end(), [](const Entry &a, const Entry &b) {`

> By (system/label keys, header, fingerprint): deterministic whatever
> order the contracts were scanned in.

**[Line 295](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L295)** · `QHash<QString, int> headerCounts;`

> Colliding headers are told apart by their first item, then a number.

**[Line 320](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L320)** · `namespace {`

> ── resource signatures ──────────────────────────────────────────────────

**[Line 324](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L324)** · `const OrderedMap<int> &mineableRsValues()`

> Curated per-ore base RS values (not in DataForge).

**[Line 405](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L405)** · `namespace {`

> ── contract generators ─────────────────────────────────────────────────

**[Line 474](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L474)** · `std::vector<Node> allContracts(Node root)`

> Concatenated .//CareerContract and .//Contract matches.

**[Line 485](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L485)** · `QHash<QString, QString> titleTags;    // title key -> "[RS ####/...]"`

> title key -&gt; "[RS ####/...]"

**[Line 486](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L486)** · `QHash<QString, QStringList> descOres; // desc key -> ores`

> desc key -&gt; ores

**[Line 531](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L531)** · `QString variantLabelShort(const QString &debugName)`

> The region or distinguishing token of a contract debugName.

**[Line 559](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L559)** · `struct PoolEntry`

> title -&gt; system -&gt; pool identity -&gt; (label, items).

**[Line 641](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L641-L642)** · `const SpawnBreakdown handlerSpawns = extractSpawnCounts(`

> Handler-scope spawns only, not the union of every
> child contract's roster (#186).

**[Line 664](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L664-L665)** · `if (isSentinelKey(titleKey))`

> Never augment CIG's sentinel keys: their text
> shows wherever a reference fails to bind.

**[Line 673](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L673-L674)** · `bool hasBp = false;`

> This contract's pools, grouped by rank label;
> keyed below by its own pool set (#360).

**[Line 679](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L679)** · `byLabel; // label -> (uuids, items)`

> label -&gt; (uuids, items)

**[Line 722](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L722-L723)** · `qint64 successXp = 0, failureXp = 0;`

> XP: the first positive legacy reward is success,
> the first negative failure.

**[Line 780](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L780)** · `for (const Node sub : findAll(contract, ".//subContracts/SubContract")) {`

> Sub-contracts override title/desc only.

**[Line 801](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L801)** · `}`

> One malformed contract is skipped, as in the Python.

**[Line 811](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L811)** · `for (auto &[title, variants] : scan.missions)`

> Stanton first, then the rest alphabetically.

**[Line 835](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L835)** · `const bool overridesOk = ctx.tagLoc == ctx.loc;`

> Overrides are keyed on English names: only on an English run.

**[Line 855](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L855)** · `QSet<QString> spawnAmbiguous;`

> #165: descriptions shared by missions with different hostile rosters.

**[Line 906](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L906)** · `QHash<QString, QSet<QString>> puTitleToDescs;`

> pu_missions titles -&gt; their descriptions; haul descriptions (#102).

**[Line 927](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L927)** · `const auto sortedDescs = [](const QSet<QString> &set) {`

> Route bodies in a fixed order: the Python iterates a set here.

**[Line 981](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L981)** · `bool survivingNoBpCargo = false;`

> Any PU cargo-delivery description of this title outside the CG ones.

**[Line 1057](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L1057)** · `QStringList descKeys;`

> #151: a description key equal to the title key gets no body.

**[Line 1153](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L1153)** · `const int pct = int(variantChance * 100); // truncates, as int() does`

> truncates, as int() does

**[Line 1219](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L1219)** · `out.insert(descKey, text); // a later title has the blueprints`

> a later title has the blueprints

**[Line 1223](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L1223)** · `for (const auto &[titleKey, variants] : scan.missions) {`

> Drop pu-only descriptions under BP titles, except hauls (#31, #102).

**[Line 1231](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L1231-L1232)** · `QSet<QString> orphans = puTitleToDescs.value(titleKey);`

> A named copy: subtract() returns a reference into its object, and a
> temporary in a range-for initializer dies before the loop body runs.

**[Line 1240](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/MissionRewards.cpp#L1240)** · `OrderedMap<std::vector<qint64>> puTitleXps;`

> XP for titles only pu_missions reach.

## [`Missions.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L15-L19)** · `namespace core::enh {`

> Mission titles and descriptions: the MISSION DETAILS body (engagement,
> difficulty, spawns, reputation, turrets), haul routes in titles, the
> POTENTIAL BLUEPRINTS / ITEM REWARDS sections from contract generators,
> and the Battaglia RS tags. Ports the mission half of
> generate_enhancements_ini.py.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L22)** · `template <class V> class OrderedMap`

> An insertion-ordered map with QString keys (a Python dict).

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L54)** · `QString classifyMissionEngagement(const QString &locKey); // "Ship", "FPS", "FPS & Ship"`

> ── engagement and routes ──────────────────────────────────────────────

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L56)** · `QString classifyMissionEngagement(const QString &locKey); // "Ship", "FPS", "FPS & Ship"`

> "Ship", "FPS", "FPS &amp; Ship"

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L57)** · `QString routeTokenRole(const QString &var);               // "from", "to" or ""`

> "from", "to" or ""

**[Line 62](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L62)** · `using RouteTokens = OrderedMap<QString>; // var -> "~mission(Var|Mod)"`

> var -&gt; "~mission(Var|Mod)"

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L66)** · `QString deriveRouteFragment(const QList<const QString *> &bodies, const tags::TagConfig *config,`

> The route core for a haul title ("A &gt; B"), "" when none applies.

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L69)** · `Loc sizeAbbreviationOverrides(const Loc &loc, const QSet<QString> &shortenedSizes);`

> Cargo-grade words shortened at their loc keys ("Extra Small" -&gt; "XS").

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L72)** · `enum class Spawn { Hostile, Friendly, Objective, Unknown };`

> ── spawns ─────────────────────────────────────────────────────────────

**[Line 75](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L75)** · `struct SpawnBreakdown`

> Per bucket: label -&gt; count.

**[Line 90](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L90)** · `int parseDifficultyRating(const QString &value);`

> ── mission details ────────────────────────────────────────────────────

**[Line 101](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L101)** · `QString stripCigSizePrefix(const QString &name);`

> ── blueprints ─────────────────────────────────────────────────────────

**[Line 109](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L109)** · `QHash<QString, QStringList> items; // pool __ref -> sorted item names`

> pool __ref -&gt; sorted item names

**[Line 110](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L110)** · `QHash<QString, QString> names;     // pool __ref -> lower-cased filename stem`

> pool __ref -&gt; lower-cased filename stem

**[Line 118](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L118)** · `using FingerprintMap = std::vector<std::pair<QStringList, std::vector<std::pair<QString, QString>>>>;`

> One fingerprint (item list) -&gt; the (system, label) pairs that produced it.

**[Line 122](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L122)** · `std::vector<int> rsValueSteps(const QString &ore);`

> ── resource signatures (Battaglia scan/mining contracts) ──────────────

**[Line 128](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L128)** · `QStringList battagliaContractOres(Node contract);`

> The ores a Battaglia contract targets, in ResourceType order, deduplicated.

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Missions.h#L131)** · `Loc generateMissions(const Context &ctx);`

> ── the category ───────────────────────────────────────────────────────

## [`RecordStore.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.cpp)

**[Line 73](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.cpp#L73)** · `while (!dir.isEmpty()) {`

> Register the directory chain up to the root.

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.cpp#L131)** · `std::sort(files.begin(), files.end(),`

> The index sorts each directory's path strings.

## [`RecordStore.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L10-L16)** · `namespace core::enh {`

> The DataForge XML cache (&lt;forge&gt;/raw/libs/foundry/records), listed once.
> Lists come back in the order the Python generator saw files, because when
> two records share a loc key the last one wins: pathlib's rglob order
> (a directory's own files when its parent is scanned, its subdirectories
> later from a LIFO stack), with each directory's files sorted by path for
> the cached index. Directory listings follow NTFS's order (upper-cased
> UTF-16 compare). Paths are absolute with forward slashes.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L22)** · `static std::shared_ptr<const RecordStore> scan(const QString &recordsDir);`

> Lists every *.xml under `recordsDir`; nothing when it doesn't exist.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L30)** · `QStringList indexRglob(const QString &relDir) const;`

> _index_rglob(xml_path_index, records/&lt;relDir&gt;, records).

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L32)** · `QStringList filesIn(const QString &relDir) const;`

> The index's own list for exactly records/&lt;relDir&gt;.

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L34)** · `QStringList rglob(const QString &relDir) const;`

> (records/&lt;relDir&gt;).rglob("*.xml").

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L36)** · `QStringList glob(const QString &relDir, const QString &pattern) const;`

> (records/&lt;relDir&gt;).glob(pattern) with a "*"/"?" wildcard on file names.

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L39)** · `static bool ntfsLess(const QString &a, const QString &b);`

> NTFS directory order for two names.

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L45)** · `QStringList subdirs; // NTFS order`

> NTFS order

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L46)** · `QStringList files;   // *.xml names, NTFS order`

> *.xml names, NTFS order

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L49)** · `QStringList walkOrder(const QString &rel) const;`

> Directories in the order rglob yields their files, starting at `rel`.

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L53)** · `QHash<QString, Dir> dirs_; // "" is the records root; '/'-separated`

> "" is the records root; '/'-separated

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/RecordStore.h#L54)** · `QStringList indexOrder_;   // directories with files, in the index's key order`

> directories with files, in the index's key order

## [`Stats.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp)

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L27)** · `bool setAndNonZero(const std::optional<std::string_view> &v)`

> `v not in (None, "0", "0.0")`

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L43)** · `QString f0(double v)`

> f"{v:,.0f}", f"{v:.2f}" and friends.

**[Line 106](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L106)** · `std::optional<double> damageValue(Node info, const char *attr)`

> float(info.get(attr, 0)): a missing attribute is 0; nothing for junk.

**[Line 257](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L257)** · `const std::vector<Node> infos = iter(ammoRoot, "DamageInfo");`

> The first DamageInfo anywhere.

**[Line 330](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L330)** · `const auto positive = [](const std::optional<std::string_view> &v) -> std::optional<double> {`

> Positive float of a truthy, non-"0" attribute value.

**[Line 394](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L394)** · `const auto optFloat = [](const std::optional<std::string_view> &v) -> std::optional<double> {`

> Lock range from targetingParams' lockRangeMin / lockRangeMax.

**[Line 488](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L488)** · `if (minV && maxV && *maxV > 0)`

> Both must parse: one bad number voids the line, as the shared try block does.

**[Line 563](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L563-L564)** · `Node params = findByType(root, "SQuantumDriveParams");`

> The 4.x rework dropped the __type marker: try the typed form, then
> the bare &lt;params&gt; child.

**[Line 621](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.cpp#L621)** · `void energyHeatWear(QStringList &parts, Node fa)`

> The beam parts shared by mining lasers and salvage tools.

## [`Stats.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h)

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h#L16-L19)** · `namespace core::enh {`

> The "--- STATS ---" blocks for components, missiles, weapons and ships,
> read from DataForge records. Each returns the block (lines joined by the
> literal "\n"), "" for no stats; a PyError is the Python raising, which
> makes the scan skip that record.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h#L22-L24)** · `class PyError final : public std::runtime_error`

> Raised only through raise(): copying it is private, so it cannot be
> sliced, yet the throw (which needs that copy constructor) is allowed from
> inside the class. Handlers catch it by reference.

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h#L36)** · `double requireFloat(const std::optional<std::string_view> &value);`

> float(text), raising like Python on anything else.

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h#L39)** · `std::optional<std::string_view> firstSet(Node el, std::initializer_list<const char *> names);`

> The first attribute in `names` with a non-empty value (an `a or b or c`).

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h#L50)** · `std::vector<std::pair<QString, double>> parts; // label -> amount, first-seen order`

> label -&gt; amount, first-seen order

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h#L64)** · `using MagazineLookup = QHash<QString, std::pair<QString, QString>>;`

> magazine entity class -&gt; (ammoParamsRecord, maxAmmoCount).

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Stats.h#L66)** · `QString enhancementsWeapon(Node root, const RecordLookup &ammo, const Loc *loc,`

> `magazines` is non-null on the FPS path only.

## [`Tags.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L13-L14)** · `const QHash<QString, QString> &itemTypeAbbrev()`

> Item Type -&gt; abbreviation, the Class: stand-in for lean items. Ship-weapon
> types map to the strings-tab damage letters (E/B/D/EMP).

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L36)** · `{QStringLiteral("Plasma Canon"), QStringLiteral("E")}, // CIG typo`

> CIG typo

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L57)** · `const QRegularExpression &sizeLineRe()`

> "Size: 1" or "Size: S0" in description text; the digits only.

**[Line 86](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L86)** · `QString sizeFromNameAttr(Node root)`

> "_S0*(\d+)_" on the record's Name attribute, as a plain number.

**[Line 125](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L125)** · `QString size = sizeFromDesc(desc);`

> Size: the description, then the class name, the Name loc key, AttachDef.

**[Line 180](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L180-L181)** · `const tags::Mapping &classes = tags::defaultKindMappings().value(QStringLiteral("class"));`

> Strict path: the full trio with a known class goes through the Tag
> Builder, so the user's component config applies.

**[Line 194](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L194)** · `return QStringLiteral("[%1-S%2-%3]").arg(classes.value(className)[1], size, grade);`

> Every element disabled: the legacy hardcoded shape.

**[Line 198](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L198)** · `QString typeAbbrev;`

> Fallback: classify by Item Type when Class: is missing or unknown.

**[Line 320](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L320)** · `QString damage;`

> The ammo's largest damage type, by its full mapping name.

**[Line 336](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L336-L337)** · `if (damage.isEmpty())`

> EMP devices and tractor beams have no damage: no tag, except that
> mining lasers get the component Type+Size shape (#266).

**[Line 367](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.cpp#L367)** · `QString descKeyFor(const QString &nameKey)`

> key[:-len("_Name")] + "_Desc" for a key ending in "_name" (any case).

## [`Tags.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L13-L15)** · `namespace core::enh {`

> Name tags the generator puts on item names ("[MIL-S1-A] Bracer",
> "[IR-S2] Arrester", "[Energy-S3] ..."), read from the item's description
> text and record. An empty string stands for Python's None.

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L18)** · `struct RecordLookup`

> Records keyed by __ref (ammo), kept alive with their documents.

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L26)** · `using NameTagger = std::function<QString(const QString &desc, Node root)>;`

> (description, record) -&gt; tag or "".

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L29-L30)** · `QString componentNameTag(const QString &desc, Node root, const tags::TagConfig *config = nullptr,`

> _component_name_tag: the full Size/Grade/Class trio renders through the
> Tag Builder; leaner items fall back to [TYPE-Sx(-grade)] from Item Type.

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L35-L36)** · `std::optional<tags::TagConfig> miningLaserTagConfig(const tags::TagConfig *componentsConfig);`

> Type(+Size) config for mining lasers from the components config; nothing
> when the Type element is off.

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L41-L42)** · `NameTagger shipWeaponNameTagger(const RecordLookup &ammo, const tags::TagConfig *config,`

> _ship_weapon_name_tag_factory: damage type of the weapon's ammo plus
> size; mining lasers get the component Type+Size shape instead.

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L48)** · `QString bareTypeTagFromDesc(const QString &desc, const tags::TagConfig *componentsConfig);`

> Type-only tag for size-less items whose "Item Type:" is Fuel Nozzle.

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L50)** · `Loc bareTypeTags(const Loc &loc, const tags::TagConfig *componentsConfig);`

> Those tags on each *_Name whose *_Desc qualifies (and its _short).

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L52)** · `QHash<QString, QString> bareTypeNameTagLookup(const Loc &loc, const tags::TagConfig *componentsConfig);`

> Display name -&gt; bare-type tag, for blueprint lists.

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Tags.h#L55)** · `const tags::TagConfig &defaultTagConfig(const QString &category);`

> The default config for a Tag Builder category (process-wide).

## [`Xml.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.cpp)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.cpp#L12)** · `bool descendant = false; // reached through "//"`

> reached through "//"

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.cpp#L13)** · `std::string_view tag;    // "*" matches any element`

> "*" matches any element

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.cpp#L14)** · `std::string_view attr;   // predicate [@attr] / [@attr='value']`

> predicate [@attr] / [@attr='value']

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.cpp#L18)** · `std::vector<Step> compile(std::string_view path)`

> ".//a/b[@x='y']" -&gt; steps. Only the forms the generator uses.

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.cpp#L40)** · `std::string_view pred = part.substr(open + 1, part.size() - open - 2); // @attr='v'`

> @attr='v'

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.cpp#L78)** · `template <class Visit> bool select(Node context, const std::vector<Step> &steps, std::size_t i, Visit &visit)`

> Runs the steps from `context`; `visit` returns false to stop early.

## [`Xml.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L12-L15)** · `namespace core::enh {`

> lxml.etree, as the enhancements generator uses it, over pugixml: parse a
> record, ElementPath find/findall ("tag", "a/b", ".//tag",
> ".//tag[@attr='v']"), iter() in document order including the element
> itself, get() that tells a missing attribute from an empty one.

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L20-L21)** · `class XmlDoc`

> A parsed DataForge record; null when the file is missing or not XML
> (lxml's ParseError).

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L27)** · `static XmlDoc parse(std::string_view text); // tests`

> tests

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L41)** · `std::optional<std::string_view> get(Node n, const char *name);`

> el.get(name): nothing when the attribute is absent.

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L43)** · `std::string_view getOr(Node n, const char *name, std::string_view fallback = {});`

> el.get(name, default).

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L52)** · `Node find(Node n, std::string_view path);`

> ElementPath.

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L56)** · `std::vector<Node> iter(Node n, std::string_view tag = {});`

> el.iter(tag) / el.iter(): the element and its descendants, document order.

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L58)** · `template <class Visit> void forEachElement(Node n, Visit &&visit) // visit(Node) -> bool: false stops`

> visit(Node) -&gt; bool: false stops

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L78)** · `std::vector<Node> children(Node n);`

> list(el): element children.

**[Line 81](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L81)** · `Node findDescendant(Node root, std::string_view tagName); // _find: ".//tag"`

> The generator's helpers.

**[Line 82](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L82)** · `Node findDescendant(Node root, std::string_view tagName); // _find: ".//tag"`

> _find: ".//tag"

**[Line 83](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L83)** · `Node findByType(Node root, std::string_view typeName);    // _find_by_type`

> _find_by_type

**[Line 84](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/enhancements/Xml.h#L84)** · `std::optional<std::string_view> attrOf(Node root, std::string_view tagName, const char *attr); // _attr`

> _attr
