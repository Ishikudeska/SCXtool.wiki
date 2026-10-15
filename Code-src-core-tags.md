# `src/core/tags`

Notes moved out of the source files in `src/core/tags`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`TagBuilder.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp)

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L48-L49)** · `constexpr TextOption kRouteArrows[] = {`

> "-&gt;" not "→": mobiGlas has no glyph for U+2192 (#200). "shape" is built
> from the endpoint counts in renderRoute; its text here is the 1:1 form.

**[Line 70](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L70)** · `{"hauler_needed_for", "Shorten \"Hauler Needed for\" to the Rank separator", "Hauler Needed for", "-"},`

> The "-" is a fallback; abbreviateTitle uses the live rank separator.

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L74-L75)** · `{"ling_family_rank", "Add the Rank separator to Ling Family haul titles",`

> Ling Family titles put "Cargo" right after the rank token; the
> replacement is rebuilt from the rank settings in abbreviateTitle.

**[Line 83](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L83)** · `{"rank", "Remove \"Rank\"", "", ""}, // handled through the rank triggers`

> handled through the rank triggers

**[Line 89](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L89-L90)** · `constexpr const char *kRankTriggers[] = {" Rank -", " Rank,"};`

> The punctuation after "Rank" in stock titles; the leading space keeps
> "~mission(ReputationRank)" out of it.

**[Line 179](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L179)** · `return u'S' + raw; // "sn" and anything unknown`

> "sn" and anything unknown

**[Line 186](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L186)** · `return raw; // shown as-is so the user can add it to the mapping`

> shown as-is so the user can add it to the mapping

**[Line 193](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L193)** · `QString collapseWhitespace(const QString &text)`

> " ".join(text.split()): runs of Python whitespace become one space.

**[Line 220](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L220-L221)** · `QString standardizeHaulingTitle(const QString &title, bool removeRank, const QString &sep)`

> Rewrites a procedural haul title (it has both the rank and size tokens)
> into one canonical "Rank &lt;sep&gt; [Direct] Size Cargo Haul [Circuit]".

**[Line 446](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L446)** · `c.elements = {el("label", false, "short"), el("usage", false, "long"),`

> All off by default (#325): untagged names until the user opts in.

**[Line 521](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L521)** · `if (legacyOn)`

> Pre-redesign blobs stored one bool; opting in meant every option.

**[Line 595](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L595)** · `const QStringList preceding = expected.mid(0, pos);`

> After the last present element that precedes it canonically.

**[Line 705](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L705-L706)** · `replacement = removeRank ? sep : QStringLiteral("Rank") + sep;`

> Same slot as the " Rank -" triggers: keep the word "Rank"
> unless it's being removed, then the rank separator.

**[Line 720](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.cpp#L720)** · `for (const char *trigger : kRankTriggers) {`

> The punctuation after "Rank" always follows the rank separator.

## [`TagBuilder.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L15-L20)** · `namespace core::tags {`

> The Tag Builder: the bracketed annotations ("[MIL-S2-A]", "[E-S1]",
> "[CF|QDRV]") the enhancements generator puts on component, missile,
> ship-weapon and commodity names, plus the mission-title route and title
> shortening. Qt Core only, no settings access; shared by the generator and
> the Enhancements page preview. Ports src/utils/tag_builder.py. The default
> configs reproduce the pre-Tag-Builder output byte for byte.

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L27)** · `inline constexpr QChar kUsageInputSep = QChar(0x1F);`

> Separator inside a values-map "usage" entry (between category names).

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L30)** · `QStringList elementKinds(const QString &category);`

> Element kinds each category supports, in default order.

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L33)** · `struct Option`

> (key, label) choices for an element kind's style; first is the default.

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L42)** · `struct TextOption`

> (key, label, rendered text) tables.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L51)** · `std::span<const TextOption> titleSeparators(); // also the rank separators`

> also the rank separators

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L60)** · `std::span<const Option> placements();             // prepend / append`

> prepend / append

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L61)** · `std::span<const Option> missionTitlePlacements(); // append / prepend / replace`

> append / prepend / replace

**[Line 62](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L62)** · `std::span<const Option> locationDetails();        // address / name`

> address / name

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L64)** · `struct PhraseOption`

> Title-shortening checkboxes: (key, label, phrase, replacement).

**[Line 76](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L76)** · `std::span<const std::pair<const char *, const char *>> sizeAbbreviations();`

> Cargo-grade words and their abbreviations, longest first.

**[Line 79](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L79)** · `struct UsageCategory`

> Crafting usage categories: (name, short, med, long, legend group).

**[Line 90](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L90)** · `QString damageMappingKey(const QString &compactLabel);`

> The generator's compact damage labels -&gt; the mapping's full names.

**[Line 93](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L93)** · `using Variants = std::array<QString, 3>; // short, medium, long`

> short, medium, long

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L96-L97)** · `const QHash<QString, Mapping> &defaultKindMappings();`

> Default variant mappings per mapped kind ("class", "type", "ordinance",
> "damage", "label", "collection", "usage").

**[Line 105](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L105)** · `QString style; // empty: the first style option`

> empty: the first style option

**[Line 127](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L127-L128)** · `QString toJson() const;`

> json.dumps(asdict(cfg), ensure_ascii=False, sort_keys=True), with the
> sets as sorted lists: the stored form and the fingerprint input.

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L131)** · `static TagConfig fromObject(const QJsonObject &object);`

> TagConfig.from_dict, including the legacy "abbreviate_title" bool.

**[Line 137](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L137-L139)** · `void migrateMapping(const QString &category, TagConfig &config);`

> Settings-load upgrades: ship-weapon damage keys renamed to full words, and
> element kinds added in later versions inserted at their canonical
> position (with their default mappings).

**[Line 143](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L143-L144)** · `QString renderTag(const TagConfig &config, const QHash<QString, QString> &values);`

> The tag for `values` (kind -&gt; raw value), with its brackets, or empty when
> no enabled element has a value.

**[Line 147](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L147-L148)** · `QString joinTag(const QString &name, const QString &tag, const QString &placement);`

> Name and tag joined by one space: the tag goes after the name only for
> placement "append", before it otherwise.

**[Line 156](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L156-L157)** · `QString abbreviateTitle(const QString &title, const QSet<QString> &enabled = {},`

> Shortens a stock mission title per the enabled option keys; game tokens
> (~mission(...)) are never touched.

**[Line 162](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/tags/TagBuilder.h#L162)** · `QString fingerprint(const QMap<QString, TagConfig> &configs, bool annotateMissionDescs);`

> 12 hex characters identifying the whole Tag Builder state.
