# `src/core/tags`

The Tag Builder: the configurable bracketed tags the generator puts on item names, plus the route and shortening applied to hauling mission titles.

Source: [`src/core/tags`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/tags)

Notes: [the comments that used to be in these files](Notes-src-core-tags), each linked to the line it described.

## `TagBuilder.h` / `TagBuilder.cpp`

A port of Smart Citizen's `tag_builder.py`. It uses Qt Core only and never reads settings: callers pass the configuration. That lets the same code drive both the generator (`enhancements`) and the live preview on the Enhancements page. The default configuration reproduces the tags Smart Citizen wrote before the Tag Builder existed, byte for byte.

**Categories.** `kCategories` lists the five things that can be tagged: `components`, `missiles`, `ship_weapons`, `commodities` and `mission_titles`.

**A tag is a list of elements.** Each category supports certain element kinds (`elementKinds(category)`), such as class, size and grade for components, or damage type and size for ship weapons. A `TagConfig` holds:

- `elements`: which kinds appear, in what order, each enabled or not and with a style. For example class can be `M`, `MIL` or `Military` (`stylesFor(kind)`).
- How it's put together: `separator` (hyphen, pipe, ...), `enclosing` (square brackets, parentheses, none...), and `placement` (before or after the name).
- `classMapping`: the short, medium and long text for each value of a "mapped" kind (class, type, ordinance, damage, label, collection, usage). `defaultKindMappings()` has the defaults; `isMappedKind` says which kinds use one.
- For mission titles: the route arrow, title separator, how much of each location to show, and which shortenings are on (phrases, cargo sizes, rank text, hauling-name standardization).

The option tables (`separators()`, `enclosings()`, `routeArrows()`, `shortenPhraseOptions()`, `sizeAbbreviations()`, `craftUsageCategories()` and so on) are what the Enhancements page offers in its dropdowns, with their labels and the text each produces.

**Rendering.**

- `renderTag(config, values)` turns a map of element kind to raw value into the finished tag, brackets included, for example `[MIL-S2-A]`. It returns empty when no enabled element has a value.
- `joinTag(name, tag, placement)` puts it before or after the name with one space.
- Mission titles: `renderRoute(from, to, arrow, fromMany, toMany)` builds `Area18 > Lorville` (arrow variants can show one or many endpoints), `applyMissionTitle(original, route, config)` prepends, appends or replaces, and `abbreviateTitle` shortens the stock title ("Opportunity for Independent Cargo Hauler" becomes "Intro", "Extra Small" becomes "XS"). Game tokens such as `~mission(...)` are never touched.

**Storage and upgrades.** `TagConfig::toJson()` writes the config exactly as Python's `json.dumps(asdict(cfg), ensure_ascii=False, sort_keys=True)` did, so stored settings are compatible with Smart Citizen. `fromJson` and `fromObject` read it back, including legacy fields. `Settings` stores one blob per category, and on load `migrateMapping` and `backfillNewElements` upgrade older configs: renamed damage keys, and element kinds added in later versions inserted at their usual position.

**`fingerprint(configs, annotateMissionDescs)`**: 12 hex characters identifying the whole Tag Builder state. The app compares it with the fingerprint stored beside the generated files to know when tag settings changed and the enhancements need regenerating.
