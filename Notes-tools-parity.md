# Notes: `tools/parity`

The comments that used to sit in the source files of `tools/parity`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [Developer tools](Dev-Tools).

## `apply_python.py`

**[Lines 1–12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/apply_python.py#L1-L12)** · module docstring

Produce Smart Citizen's applied global.ini for a set of inputs.

Runs the original Python code -- parse\_ini\_file, merge\_sources\_by\_hierarchy, the journal/frontend stamps and merge\_ini\_files -- the way MainWindow.apply\_to\_game chains them, so the C++ ApplyService output can be compared byte for byte. Dev-only; needs the reference checkout and PyQt6 (main\_window imports it).

```
python apply_python.py --reference "<Smart Citizen checkout>" \
    --cache "<...>/Smart Citizen/LIVE/cache" --user-ini "<...>/user.ini" \
    --version 9.9.9 --out global.ini
```

**[Line 20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/apply_python.py#L20)** · above `ENHANCEMENT_FILES = [`

Smart Citizen's AppSettings.ENHANCEMENTS\_FILES, in its dict order.

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/apply_python.py#L66)** · above `overrides = {k: v for k, v in user.items() if v}`

apply\_to\_game: every entry with a custom value overrides.

## `gen_blueprint_fixtures.py`

**[Lines 1–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_blueprint_fixtures.py#L1-L9)** · module docstring

Write tests/fixtures/blueprints.json from the original blueprint modules.

Runs owned\_items.py, blueprint\_meta.py and blueprint\_export.py over the Kraken global.ini shipped with Smart Citizen's tests; tests/core/tst\_blueprints.cpp replays the same work and must match. Re-run after changing a case:

```
python tools/parity/gen_blueprint_fixtures.py "Smart Citizen CPLusPLus"
```

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_blueprint_fixtures.py#L21)** · above `CONFIGS = [`

Kept in step with tst\_blueprints.cpp.

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_blueprint_fixtures.py#L27)** · above `FOREIGN_PREFIX = re.compile(r"^[A-Za-z]{2,5}/\d{1,2}/[A-Za-z]\s+")`

StarStrings' "Ind/1/B " prefix, which the fixture's names carry.

**[Line 81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_blueprint_fixtures.py#L81)** · above `"items": items if cfg["name"] == "square" else digest(items),`

In full once, for readable mismatches; a digest otherwise.

**[Line 93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_blueprint_fixtures.py#L93)** · above `decorated = sorted({v for k, v in ini.items() if k.startswith("item_Name") and FOREIGN_PREFIX.match(v)})`

Foreign-editor recovery against the true names.

## `gen_generator_fixtures.py`

**[Lines 1–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_generator_fixtures.py#L1-L15)** · module docstring

Record the enhancements generator's helper calls for tests/core/tst\_generator.

Runs Smart Citizen's own generator test files under pytest with a plugin that wraps selected functions of scripts/generate\_enhancements\_ini.py each time a test loads it. Every call (arguments as bound before the call, so in-place mutation doesn't leak in) and its result is written to tests/fixtures/generator\_calls.json; the C++ test replays them. Internal calls are recorded too, which is the point: a synthetic forge tree run through scan\_\* reaches the helpers with inputs the real data never has.

```
python gen_generator_fixtures.py --reference "<Smart Citizen checkout>" \
    [--out tests/fixtures/generator_calls.json]
```

Dev-only; needs pytest and lxml.

**[Lines 30–32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_generator_fixtures.py#L30-L32)** · above `FUNCTIONS = (`

Function name -> the parameter names that are recorded (others must be defaults or are dropped). Keep in sync with the dispatch table in tests/core/tst\_generator.cpp.

**[Line 131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_generator_fixtures.py#L131)** · on `except Exception as ex:`

recorded too: the C++ side must fail the same way

**[Line 160](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_generator_fixtures.py#L160)** · docstring of `Plugin`

Wraps the generator module whenever a test file execs it.

## `gen_tag_fixtures.py`

**[Lines 1–7](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_tag_fixtures.py#L1-L7)** · module docstring

Write tests/fixtures/tag\_builder.json from the original tag\_builder.py.

The C++ TagBuilder test replays the same cases and must match these values. Re-run after changing a case:

```
python tools/parity/gen_tag_fixtures.py "Smart Citizen CPLusPLus"
```

**[Line 16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/gen_tag_fixtures.py#L16)** · above `TITLES = [`

Cases shared with tests/core/tst\_tags.cpp; keep the order in step.

## `run_python_generator.py`

**[Lines 1–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/run_python_generator.py#L1-L19)** · module docstring

Run Smart Citizen's enhancements generator for parity checks.

Imports the original scripts/generate\_enhancements\_ini.py by path and calls main() the way EnhancementsGeneratorWorker does, with the options the app would pass for a fresh profile unless --options names a JSON file that overrides some of them. The pickle lookup cache is bypassed so nothing is written into the DataForge cache. Dev-only; needs lxml.

```
python run_python_generator.py --reference "<Smart Citizen checkout>" \
    --base-ini "<...>/LIVE/cache/base.ini" \
    --forge-dir "<LocalAppData>/Smart Citizen/LIVE/cache/dataforge" \
    --out <scratch dir> [--options opts.json]
```

Options JSON keys (all optional): categories (list), tag\_configs ({category: TagConfig dict}), annotate\_mission\_descs, rep\_xp\_label, mission\_headers, mission\_header\_em\_tag, mission\_detail\_fields, mission\_title\_tags, stats\_prepend, standardize\_earnable\_ship\_names, rs\_ore\_name\_annotations, english\_base\_ini (path).

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/parity/run_python_generator.py#L61)** · above `args.out.mkdir(parents=True, exist_ok=True)`

main() writes beside its base.ini, so give it a private copy.
