# `src/engine/p4k`

Reading `Data.p4k`, Star Citizen's main game archive (well over 100 GB, about 1.37 million entries), and browsing or extracting its contents.

Source: [`src/engine/p4k`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/p4k)

Notes: [the comments that used to be in these files](Notes-src-engine-p4k), each linked to the line it described.

## `Archive.h` / `Archive.cpp`

`Archive` opens a P4K and reads its entries. It also reads ordinary ZIP and ZIP64 files, which is how the app reads back its own settings backups and loc-packs.

**The format.** A P4K is ZIP64 with CIG extensions:

- Compression method 100 is ZSTD (`Method::Zstd`), alongside the standard stored (0) and deflated (8).
- Each entry's central-directory record has a fixed 206-byte extra field. Unlike standard ZIP, its sub-field lengths *include* their own 4-byte headers. It carries the ZIP64 sizes (`0x0001`), an encryption flag (`0x5002`) and a SHA-256 of the stored bytes (`0x5003`).
- Encrypted entries use AES-128 CBC with CIG's fixed key (`kCigKey`) and a zero IV.
- Names use backslashes; `Archive` exposes them with `/`.

**Opening.** `Archive::open(path, options)` reads the end-of-central-directory records and parses the whole central directory (443 MB for LIVE) **once** into a compact index: one `Entry` per file plus a single buffer holding every name. The directory is streamed through a bounded buffer rather than loaded whole. `options.progress` reports how far it has got, and `options.cancel` aborts.

Two of `Data.p4k`'s oddities are handled here:

- The end record isn't at the very end of the file: a 16-byte "CIG" comment and 828 zero bytes follow it, so the reader scans backwards for it.
- The ZIP64 directory-size field is 1,024 bytes too large in LIVE's archive, so the directory is bounded by where the ZIP64 record starts instead.

`open` returns a `shared_ptr<const Archive>`. All reads go through one positional `io::RandomAccessFile`, so many threads can read entries from the same `Archive` at once.

**Reading entries.**

- `read(index, sink)` decrypts if needed, then decompresses, and passes the decoded bytes to `sink` in chunks (1 MB at a time), so even huge entries never sit in memory whole. `read(index)` returns the whole entry as a vector instead.
- The decoded size must equal the size recorded in the directory, or the read fails with `Errc::Corrupt`. Entries using PKWARE's own encryption or an unknown method fail with `Errc::Unsupported`.
- `readStored(index, sink)` gives the raw stored bytes, before decryption.
- `storedHash(index)` reads CIG's SHA-256 for an entry from the directory on demand, for verification.
- `find(path)` looks an entry up by name, case-insensitively, with either slash. The hash table behind it is built on the first call only (`std::call_once`), since many uses never look up by name.

ZSTD contexts and read buffers are kept per thread, so parallel reads don't allocate per entry.

**Used by:** extraction in `core/pipeline`, the P4K Explorer (`app/P4kTreeModel`), settings-backup import, `scxtool`, and the tests (which build archives with `tests/engine/P4kBuilder.h`).

## `Extractor.h` / `Extractor.cpp`

Bulk extraction, matching unp4k's behaviour.

- `unp4kFilterMatches(filter, name)` reproduces unp4k's command-line filter: `*.ext` means "ends with `.ext`", `*` and `.*` match everything, and anything else is a case-insensitive **substring**, so `global.ini` matches every language's `global.ini`. A filter ending in `xml` also selects `.dcb` files, as in unp4k.
- `globMatches(pattern, name)` is a case-insensitive glob over the whole name (`*` crosses folders, `?` is one character): `Data/Game*.dcb`.
- `selectEntries(archive, predicate)` collects the indices of matching entries.
- `extract(archive, entries, options)` writes each entry to `<outputDir>/<entry name>` in parallel (`engine::parallelFor`), creating folders as needed and counting extracted, skipped and failed entries in `ExtractStats`.
  - Each file goes through an atomic `io::OutputFile`, so a cancelled or failed run never leaves a truncated file. In unp4k, `skipExisting` would then keep that truncated file forever.
  - `options.transform` can rewrite an entry's bytes before writing (the app uses it to convert CryXML to text XML). Without a transform, entries are streamed straight to disk.

**Used by:** the P4K Explorer's "extract selection" and `scxtool extract`.

## `TreeIndex.h` / `TreeIndex.cpp`

A folder tree built over a flat list of `/`-separated paths, for the P4K Explorer: the archive's 1.37 million entry names, and the DataForge record paths shown beside them.

- Folders merge case-insensitively; folders list before files; siblings sort by name, ignoring case.
- Each folder's children are stored in one contiguous range, so a tree view can ask for "child *n* of folder *x*" in constant time (`child(folder, row)`). That is what lets the Explorer's tree scroll through a million entries smoothly.
- Folders carry totals for everything beneath them: file count, size and compressed size.
- `path(id)`, `find(path)`, `collectItems(id, out)` (every file at or below a node, for extracting a folder), and `nodeOfItem(index)` map between items and nodes.
- `build(items, cancel)` returns nothing if cancelled, since building the full tree takes a moment.

Names are `string_view`s into the caller's strings, which must outlive the index. A path that is both a file and a folder (`a/b` and `a/b/c`) keeps both nodes.
