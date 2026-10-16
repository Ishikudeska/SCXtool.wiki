# `tests/parity`

Byte-for-byte comparisons against the original tools on a real Star Citizen install: the proof that the port produces the same output. Label `parity`. They're opt-in: each test **skips** (rather than fails) when what it needs is missing, and the usual test command leaves them out (`ctest -LE parity`). Setup and environment variables are in [Testing: parity tests](Dev-Testing#parity-tests).

All three need caches that the original tools produced from the **same game build**. After a game patch, those caches are stale until the original tools regenerate them, and the comparisons fail until then.

Source: [`tests/parity`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tests/parity)

Notes: [the comments that used to be in these files](Notes-tests-parity), each linked to the line it described.

## `tst_parity_engine.cpp`

The engine against unp4k and unforge, given `SCX_P4K`:

- **P1**: the extracted `global.ini` equals unp4k's extraction byte for byte (`SCX_BASE_INI`).
- **P2**: entries decode to their recorded size, and their stored bytes match CIG's SHA-256. By default it checks every encrypted entry plus a sample; `SCX_PARITY_FULL=1` decodes every entry, which reads about 158 GB.
- **P3**: every record unforge cached is reproduced byte for byte (`SCX_FORGE_CACHE`).

## `tst_parity_generator.cpp`

**P4**: the nine `*_enhancements.ini` files equal what Smart Citizen's `scripts/generate_enhancements_ini.py` writes from the same `base.ini` and DataForge cache, run once with the app's default options and once with a customized set. Needs the Smart Citizen checkout and Python with lxml.

Three courier mission titles take their route modifiers from Python's set iteration order, which changes with `PYTHONHASHSEED`. For those, only the modifier-free text is compared.

## `tst_parity_core.cpp`

**P5**: the applied `global.ini` equals what Smart Citizen writes for the same `base.ini`, enhancement INIs and `user.ini` (from `SCX_SC_CACHE`). It runs the original apply chain through `tools/parity/apply_python.py`, so it needs the Smart Citizen checkout and Python with PyQt6.
