# `src/engine/zip`

Writing ZIP files. (Reading them is done by `p4k::Archive`, which reads plain ZIP and ZIP64 as well as P4K.)

Source: [`src/engine/zip`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/zip)

Notes: [the comments that used to be in these files](Notes-src-engine-zip), each linked to the line it described.

## `ZipWriter.h` / `ZipWriter.cpp`

A small ZIP writer for the two archives the app creates:

- **Loc-pack exports** (`core/apply/LocPack`): the applied `global.ini`, zipped for sharing.
- **Settings backups** (`core/profile/SettingsProfile`): settings, per-channel `user.ini` files and a manifest.

How to use it: `ZipWriter::create(path)`, then `add(name, data, level, modified)` once per file, then `finish()`.

- Entries are deflated with zlib at `level` 1 to 9 (raw deflate, no zlib header), or stored uncompressed with level 0.
- Names are UTF-8, flagged as such in the entry header (bit 11), so non-ASCII file names survive.
- `modified` becomes the entry's DOS date and time, in local time as ZIP tools expect.
- `finish()` writes the central directory and only then moves the file into place: it writes through an atomic `io::OutputFile`, so a failed or abandoned export never leaves a broken `.zip` at `path`.

It writes plain ZIP only, not ZIP64: entries and the archive must stay under 4 GB, which these small files always do.
