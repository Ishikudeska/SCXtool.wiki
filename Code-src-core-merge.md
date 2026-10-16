# `src/core/merge`

Combines the layers of strings into one table: the stock text, the generated enhancements and the user's edits. Both the String Editor's table and the apply step are built from this.

Source: [`src/core/merge`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/merge)

Notes: [the comments that used to be in these files](Notes-src-core-merge), each linked to the line it described.

## `SourceLoader.h` / `SourceLoader.cpp`

Reads the sources from disk and turns them into table rows. A port of Smart Citizen's `load_sources_from_settings` and `load_source_files`, without the retired URL sources and language-overlay files.

**`loadSources(files)`** reads three named sources, in this order (`hierarchy`):

1. `global`: the channel's `base.ini`, the stock strings. For a non-English language this is that language's `base.ini`, which already has the community translation layered over English.
2. `enhancements`: every **enabled** `*_enhancements.ini`, combined into one source, later files winning (file order is `model/Enhancements::files()`). It also records which table category each enhancement key belongs to, from the file it came from.
3. `user`: the channel's `user.ini`, values kept verbatim. It may not exist yet.

Problems such as a missing `base.ini` are collected in `problems` rather than failing, so the UI can explain what's missing.

**`buildEntries(loaded, userOverrides)`** builds the String Editor's rows: one `StringEntry` per key in the merged base sources, plus any key only the user has. Each gets its category and a status from `statusFromSource`: `Unmodified` for stock text, `Enhanced` when the generator changed it, `New` for keys not in the stock `base.ini`, and `Modified` when the user has edited it. `userOverrides`, when given, replaces what `user.ini` says (used for in-memory edits not yet saved).

## `Merger.h` / `Merger.cpp`

**`mergeSourcesByHierarchy(sources, hierarchy, userOverrides)`** merges the sources in order, later sources winning, then lays the user's overrides on top, then syncs key variants. A port of `merge_sources_by_hierarchy`. The result is an `IniMap`, whose insertion order matters: see [`text`](Code-src-core-text).

**Key variants.** The game data spells some item keys in more than one way, for example `item_Name_QDRV_RSI_S02_Hemera` and `item_nameQDRV_RSI_S02_Hemera_SCItem`, and different screens read different spellings. If an enhancement or edit reached only one spelling, the item would look different in different places. `syncKeyVariants(merged, userEditedKeys)` makes them agree:

- Only `item_Name*` and `item_Desc*` keys take part. Doing this across all keys made unrelated keys collide, such as `Stanton2` and `Stanton_2` (issue #255).
- Variants are matched by `canonicalItemKey`: `_SCItem` dropped, lower-cased, underscores removed, then `_` put back before component codes (`shld`, `powr`, `cool`, `qdrv`, ...).
- The longest value wins, first in insertion order on a tie, **except** that a variant the user edited always beats unedited ones.
