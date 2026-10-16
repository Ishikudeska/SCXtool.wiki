# Developer tools

Command-line programs and scripts for working on SCXtool. None of them ship with the app.

## C++ tools

Built by the `*-debug` presets (or any build with `SC_BUILD_TOOLS=ON`) into `build/<preset>/tools/<name>/`. They run the same engine and core code as the app, without the UI, so you can check a change against real game data quickly.

### `scxtool`: the engine on the command line

For poking at `Data.p4k` and the DataForge database, timing, and parity runs. (It is unrelated to the app's own name, SCXtool; this one is lower-case.)

```
scxtool info <archive>                          archive summary
scxtool list <archive> [substring]              list entries
scxtool cat  <archive> <entry> [out-file]       one entry's bytes
scxtool verify <archive> [every-nth=100]        check entries' SHA-256
scxtool extract <archive> <filter> <out-dir> [--glob] [--xml]
                                                unp4k-style extraction
scxtool cryxml <archive> <entry>                one CryXML entry as text XML
scxtool cryxml-check <archive> [every-nth=1]    convert many CryXML entries, report failures
scxtool forge <archive|dcb> <out-dir> [subpath...]
                                                DataForge records to XML
scxtool forge-compare <archive|dcb> <unforge-root> [subpath...]
                                                compare with unforge's output
scxtool record <archive|dcb> <guid|name-substring> [max=5]
                                                find and print records
scxtool gamedata <archive|dcb> [--output <file>] [--base-ini <file>] [--overlay <file>]
                 [--channel <name>] [--generated-at <timestamp>]
                                                write game_data.json
```

Subpaths are relative to `libs/foundry/records/`; `forge-compare` defaults to the subtrees Smart Citizen cached. `gamedata` isn't in the tool's own usage text yet; its options are read in `cmdGameData()` in `tools/scxtool/main.cpp`.

### `scxgen`: the enhancements generator

```
scxgen --base-ini <base.ini> --forge-dir <dataforge> --out <dir>
       [--options opts.json] [--patches <dir>] [--threads N]
```

Writes the nine `*_enhancements.ini` files to `<dir>`. `--options` takes the same JSON as `tools/parity/run_python_generator.py` (snake_case keys such as `stats_prepend`), so the two outputs can be diffed directly.

### `scxmissions`: the mission catalog

```
scxmissions forge <Data.p4k> <cache-dir>              build a DataForge cache, as the app does
scxmissions dump <cache-dir> <base.ini> [out.tsv]     the catalog as TSV, with a summary
```

### `scxloadout`: the ship loadout catalog

Build its cache with `scxmissions forge` first.

```
scxloadout ships  <cache-dir> <base.ini>                       every ship, with a summary
scxloadout show   <cache-dir> <base.ini> <ship-id>             a ship's stock loadout and totals
scxloadout audit  <cache-dir> <base.ini>                       stock entries the catalog can't place
scxloadout compat <cache-dir> <base.ini> <ship-id> <slot-path> what fits a slot
```

`audit` is the quickest way to see what a game patch broke in the loadout catalog.

## Python scripts

Python 3. Some need extra packages, noted below.

| Script | Does | Needs |
|---|---|---|
| `tools/i18n/add_keys.py <strings.json> [--replace]` | Adds English UI strings to `ui.json` | |
| `tools/i18n/check_keys.py` | Reports keys the code uses that `ui.json` lacks; exit status 1 if any | |
| `tools/icon/build_ico.py [--preview <dir>]` | Builds `resources/icon/app.ico` from the two SVGs | PyQt6 |
| `tools/parity/run_python_generator.py` | Runs the original Python generator with the app's options, for comparison with `scxgen` | The Smart Citizen checkout, lxml |
| `tools/parity/apply_python.py` | Runs the original apply chain, for comparison with `ApplyService` | The Smart Citizen checkout, PyQt6 |
| `tools/parity/gen_generator_fixtures.py` | Re-records `tests/fixtures/generator_calls.json` | The Smart Citizen checkout, pytest, lxml |
| `tools/parity/gen_tag_fixtures.py` | Re-records `tests/fixtures/tag_builder.json` | The Smart Citizen checkout |
| `tools/parity/gen_blueprint_fixtures.py` | Re-records `tests/fixtures/blueprints.json` | The Smart Citizen checkout |

The parity scripts need the original app's checkout: `run_python_generator.py`, `apply_python.py` and `gen_generator_fixtures.py` take it as `--reference <dir>`, and `gen_tag_fixtures.py` and `gen_blueprint_fixtures.py` as their first argument (usually `"Smart Citizen CPLusPLus"`). Each script's full usage example is in [Notes: `tools/parity`](Notes-tools-parity). Scratch output goes in `tools/parity/out/` and a virtual environment in `tools/parity/.venv/`, both git-ignored.

Notes on the scripts' code: [`tools/parity`](Notes-tools-parity), [`tools/i18n`](Notes-tools-i18n), [`tools/icon`](Notes-tools-icon).
