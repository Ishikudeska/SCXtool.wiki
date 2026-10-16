# `tools/scxmissions`

`scxmissions`: the mission catalog (`core/missions`) outside the app, for checking it against real game data, for example after a game patch. Links `sccore`; not shipped.

Source: [`tools/scxmissions`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tools/scxmissions)

Notes: [the comments that used to be in these files](Notes-tools-scxmissions), each linked to the line it described.

## `main.cpp`

```
scxmissions forge <Data.p4k> <cache-dir>            build a DataForge cache, as the app builds it
scxmissions dump  <cache-dir> <base.ini> [out.tsv]  the catalog as TSV, with a summary
```

- **`forge`** runs the same extraction the app does (`core/pipeline::extractDataForge`), keep list, tag table, vehicle definitions and data patches included, into any folder. The app reads its patches from its compiled-in resources; this tool reads them straight from `resources/patches` in the source tree, so patch edits can be tested without rebuilding the app. `scxloadout` uses the same cache.
- **`dump`** builds the catalog with `base.ini` as the display language and writes one row per mission to a TSV (or the console), followed by a summary: how long the build took; mission, place and place-set counts; payout kinds; how many have reputation (and how many lack a faction name), blueprints or a required rank; how many have places, only very broad place sets (over 25), no location slots, slots nothing matched, unfilled text tokens, or no star system; and counts by category and system. Diffing two dumps is a quick way to see what a game patch changed.
