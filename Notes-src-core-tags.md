# Notes: `src/core/tags`

The comments that used to sit in the source files of `src/core/tags`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/tags`](Code-src-core-tags).

## `TagBuilder.cpp`

**[Lines 48–49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L48-L49)** · above `constexpr TextOption kRouteArrows[] = {`

"->" not "→": mobiGlas has no glyph for U+2192 (#200). "shape" is built from the endpoint counts in renderRoute; its text here is the 1:1 form.

**[Line 70](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L70)** · above `{"hauler_needed_for", "Shorten \"Hauler Needed for\" to the Rank separator", "Hauler Needed for", "-"},`

The "-" is a fallback; abbreviateTitle uses the live rank separator.

**[Lines 74–75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L74-L75)** · above `{"ling_family_rank", "Add the Rank separator to Ling Family haul titles",`

Ling Family titles put "Cargo" right after the rank token; the replacement is rebuilt from the rank settings in abbreviateTitle.

**[Line 83](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L83)** · on `{"rank", "Remove \"Rank\"", "", ""},`

handled through the rank triggers

**[Lines 89–90](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L89-L90)** · above `constexpr const char *kRankTriggers[] = {" Rank -", " Rank,"};`

The punctuation after "Rank" in stock titles; the leading space keeps "\~mission(ReputationRank)" out of it.

**[Line 179](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L179)** · in `styleValue`, on `return u'S' + raw;`

"sn" and anything unknown

**[Line 186](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L186)** · in `styleValue`, on `return raw;`

shown as-is so the user can add it to the mapping

**[Line 193](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L193)** · above `QString collapseWhitespace(const QString &text)`

" ".join(text.split()): runs of Python whitespace become one space.

**[Lines 220–221](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L220-L221)** · above `QString standardizeHaulingTitle(const QString &title, bool removeRank, const QString &sep)`

Rewrites a procedural haul title (it has both the rank and size tokens) into one canonical "Rank &lt;sep> \[Direct\] Size Cargo Haul \[Circuit\]".

**[Line 446](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L446)** · in `defaultConfig`, above `c.elements = {el("label", false, "short"), el("usage", false, "long"),`

All off by default (#325): untagged names until the user opts in.

**[Line 521](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L521)** · in `TagConfig::fromObject`, above `if (legacyOn)`

Pre-redesign blobs stored one bool; opting in meant every option.

**[Line 595](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L595)** · in `backfillNewElements`, above `const QStringList preceding = expected.mid(0, pos);`

After the last present element that precedes it canonically.

**[Lines 705–706](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L705-L706)** · in `abbreviateTitle`, above `replacement = removeRank ? sep : QStringLiteral("Rank") + sep;`

Same slot as the " Rank -" triggers: keep the word "Rank" unless it's being removed, then the rank separator.

**[Line 720](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.cpp#L720)** · in `abbreviateTitle`, above `for (const char *trigger : kRankTriggers) {`

The punctuation after "Rank" always follows the rank separator.

## `TagBuilder.h`

**[Lines 15–20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L15-L20)** · above `namespace core::tags {`

The Tag Builder: the bracketed annotations ("\[MIL-S2-A\]", "\[E-S1\]", "\[CF|QDRV\]") the enhancements generator puts on component, missile, ship-weapon and commodity names, plus the mission-title route and title shortening. Qt Core only, no settings access; shared by the generator and the Enhancements page preview. The default configs reproduce the pre-Tag-Builder output byte for byte.

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L27)** · above `inline constexpr QChar kUsageInputSep = QChar(0x1F);`

Separator inside a values-map "usage" entry (between category names).

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L30)** · above `QStringList elementKinds(const QString &category);`

Element kinds each category supports, in default order.

**[Line 33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L33)** · above `struct Option`

(key, label) choices for an element kind's style; first is the default.

**[Line 42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L42)** · above `struct TextOption`

(key, label, rendered text) tables.

**[Line 51](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L51)** · on `std::span<const TextOption> titleSeparators();`

also the rank separators

| Line | Code | Note |
|---|---|---|
| [60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L60) | `std::span<const Option> placements();` | prepend / append |
| [61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L61) | `std::span<const Option> missionTitlePlacements();` | append / prepend / replace |
| [62](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L62) | `std::span<const Option> locationDetails();` | address / name |

**[Line 64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L64)** · above `struct PhraseOption`

Title-shortening checkboxes: (key, label, phrase, replacement).

**[Line 76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L76)** · above `std::span<const std::pair<const char *, const char *>> sizeAbbreviations();`

Cargo-grade words and their abbreviations, longest first.

**[Line 79](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L79)** · above `struct UsageCategory`

Crafting usage categories: (name, short, med, long, legend group).

**[Line 90](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L90)** · above `QString damageMappingKey(const QString &compactLabel);`

The generator's compact damage labels -> the mapping's full names.

**[Line 93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L93)** · on `using Variants = std::array<QString, 3>;`

short, medium, long

**[Lines 96–97](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L96-L97)** · above `const QHash<QString, Mapping> &defaultKindMappings();`

Default variant mappings per mapped kind ("class", "type", "ordinance", "damage", "label", "collection", "usage").

**[Line 105](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L105)** · in `struct ElementSpec`, on `QString style;`

empty: the first style option

**[Lines 127–128](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L127-L128)** · in `struct TagConfig`, above `QString toJson() const;`

json.dumps(asdict(cfg), ensure\_ascii=False, sort\_keys=True), with the sets as sorted lists: the stored form and the fingerprint input.

**[Line 131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L131)** · in `struct TagConfig`, above `static TagConfig fromObject(const QJsonObject &object);`

TagConfig.from\_dict, including the legacy "abbreviate\_title" bool.

**[Lines 137–139](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L137-L139)** · above `void migrateMapping(const QString &category, TagConfig &config);`

Settings-load upgrades: ship-weapon damage keys renamed to full words, and element kinds added in later versions inserted at their canonical position (with their default mappings).

**[Lines 143–144](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L143-L144)** · above `QString renderTag(const TagConfig &config, const QHash<QString, QString> &values);`

The tag for `values` (kind -> raw value), with its brackets, or empty when no enabled element has a value.

**[Lines 147–148](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L147-L148)** · above `QString joinTag(const QString &name, const QString &tag, const QString &placement);`

Name and tag joined by one space: the tag goes after the name only for placement "append", before it otherwise.

**[Lines 156–157](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L156-L157)** · above `QString abbreviateTitle(const QString &title, const QSet<QString> &enabled = {},`

Shortens a stock mission title per the enabled option keys; game tokens (\~mission(...)) are never touched.

**[Line 162](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/tags/TagBuilder.h#L162)** · above `QString fingerprint(const QMap<QString, TagConfig> &configs, bool annotateMissionDescs);`

12 hex characters identifying the whole Tag Builder state.
