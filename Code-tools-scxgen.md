# `tools/scxgen`

`scxgen`: runs the enhancements generator (`core/enhancements`) outside the app, over a real DataForge cache. It exists for generator parity runs (P4), so the C++ output can be diffed against the original Python generator's. Links `sccore`; not shipped.

Source: [`tools/scxgen`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tools/scxgen)

Notes: [the comments that used to be in these files](Notes-tools-scxgen), each linked to the line it described.

## `main.cpp`

```
scxgen --base-ini <base.ini> --forge-dir <dataforge> --out <dir>
       [--options opts.json] [--patches <dir>] [--threads N]
```

- Writes the nine `*_enhancements.ini` files into `<dir>`.
- Starts from the app's default options. `--options` overrides them from a JSON file with the same snake_case keys `tools/parity/run_python_generator.py` takes (applied by `applyOptionsJson`), so both generators can be run with identical options and their outputs compared file by file.
- `--patches` points at `resources/patches` for the loc-string workarounds; without it, none are applied.
- `--threads` limits the thread count (default one per core), useful for timing and for reproducing ordering problems.
- Progress and the generator's log go to the console through `core/log`.
