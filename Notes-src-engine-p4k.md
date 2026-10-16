# Notes: `src/engine/p4k`

The comments that used to sit in the source files of `src/engine/p4k`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/p4k`](Code-src-engine-p4k).

## `Archive.cpp`

Sections: Extra fields · Decoders

| Line | Code | Note |
|---|---|---|
| [17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L17) | `constexpr std::uint32_t kLocalHeaderSig = 0x04034b50;` | PK\\3\\4 |
| [18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L18) | `constexpr std::uint32_t kCigLocalHeaderSig = 0x14034b50;` | PK\\3\\x14, accepted by unp4k, unused today |

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L34)** · on `constexpr std::size_t kReadChunk = 1 << 20;`

multiple of the AES block size

### Extra fields

**[Line 95](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L95)** · in `struct ExtraFields`, on `bool tiles = false;`

the fields cover the extra data exactly

**[Line 106](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L106)** · above `ExtraFields splitExtra(std::span<const std::uint8_t> extra, bool lengthIncludesHeader)`

CIG's lengths include the 4-byte tag+length header; standard ZIP's don't.

### Decoders

**[Lines 159–160](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L159-L160)** · above `class StoredDecoder final : public Decoder`

Passes bytes through. For decrypted data it drops trailing zero bytes, as the C# does after decrypting (the AES padding is zeros).

**[Lines 272–274](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L272-L274)** · above `class ZstdDecoder final : public Decoder`

Method 100. unp4k checks for the zstd magic and passes the bytes through unchanged when it is missing. Decodes exactly one frame: encrypted entries carry up to 15 zero bytes of AES padding after it.

**[Line 344](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L344)** · in `ZstdDecoder::decompress`, on `break;`

needs more input

**[Lines 406–407](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L406-L407)** · in `Archive::parseDirectory`, above `const std::size_t tailSize = static_cast<std::size_t>(std::min<std::uint64_t>(size, 1 << 20));`

Scan back for the end record. Data.p4k has a 16-byte "CIG" comment and then 828 zero bytes after it, so it is not at the very end.

**[Lines 439–440](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L439-L440)** · in `Archive::parseDirectory`, above `directoryEnd = zip64Pos;`

The directory size field (z + 40) is 1,024 bytes too large in LIVE's Data.p4k, so bound the directory by where the ZIP64 record starts.

**[Line 456](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L456)** · in `Archive::parseDirectory`, above `std::vector<std::uint8_t> buf(kDirectoryChunk);`

Stream the directory through a bounded buffer: one pass, no 443 MB copy.

**[Line 575](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.cpp#L575)** · in `Archive::buildLookup`, on `break;`

keep the first, as SharpZipLib's FindEntry does

## `Archive.h`

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L21)** · above `enum class Method : std::uint16_t {`

Compression methods seen in P4K archives. ZSTD is CIG's method 100.

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L28)** · above `std::string_view methodName(std::uint16_t method);`

unp4k's names for the methods ("Stored", "Deflated", "ZStd").

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L31)** · above `inline constexpr std::array<std::uint8_t, 16> kCigKey = {0x5E, 0x7A, 0x20, 0x02, 0x30, 0x2E, 0xEB, 0x1A,`

AES-128 key CIG uses for encrypted P4K entries (zero IV, CBC, no padding).

**[Line 41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L41)** · in `struct Entry`, on `std::uint32_t centralOffset = 0;`

this entry's record, relative to the central directory start

In `struct Entry`:

| Line | Code | Note |
|---|---|---|
| [46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L46) | `std::uint16_t flags = 0;` | zip general-purpose flags |
| [47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L47) | `bool encrypted = false;` | CIG AES (0x5002 extra field) |

**[Line 50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L50)** · above `using Sink = std::function<Result<void>(std::span<const std::uint8_t>)>;`

Receives decoded bytes in order. Returning an error stops the read.

**[Line 56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L56)** · in `struct OpenOptions`, on `ProgressFn progress;`

central-directory bytes parsed so far

**[Lines 61–70](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L61-L70)** · above `class Archive`

A Star Citizen P4K archive (also reads plain ZIP/ZIP64 files).

The format is ZIP64 with CIG extensions: method 100 is ZSTD, and a fixed 206-byte extra field whose lengths include their own 4-byte headers carries the ZIP64 sizes (0x0001), an encryption flag (0x5002) and a SHA-256 of the stored bytes (0x5003). Names use backslashes; they are exposed with '/'.

The central directory (443 MB for LIVE) is parsed once at open into a compact index. All reads are positional, so one Archive can be shared by any number of threads.

**[Line 84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L84)** · in `class Archive`, above `std::optional<std::size_t> find(std::string_view path) const;`

Case-insensitive lookup; accepts '\\' or '/'.

**[Lines 87–88](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L87-L88)** · in `class Archive`, above `Result<void> read(std::size_t index, const Sink &sink) const;`

Decoded content: decrypted if needed, then decompressed. Fails with Errc::Corrupt if the result is not the central directory's size.

**[Line 92](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L92)** · in `class Archive`, above `Result<void> readStored(std::size_t index, const Sink &sink) const;`

The bytes as stored in the archive (before decryption).

**[Lines 95–96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L95-L96)** · in `class Archive`, above `Result<std::optional<crypto::Sha256::Digest>> storedHash(std::size_t index) const;`

SHA-256 of the stored bytes from CIG's 0x5003 field, read from the central directory on demand. Empty if the entry has none.

**[Line 113](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Archive.h#L113)** · in `class Archive`, on `mutable std::vector<std::uint32_t> lookup_;`

open-addressed hash of lower-cased names

## `Extractor.cpp`

**[Line 58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.cpp#L58)** · in `globMatches`, above `std::size_t p = 0, n = 0;`

Iterative wildcard match with single-star backtracking.

## `Extractor.h`

**[Lines 18–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.h#L18-L21)** · above `bool unp4kFilterMatches(std::string_view filter, std::string_view name);`

unp4k's command-line filter. "\*.ext" means ".ext"; "\*" and ".\*" match everything; otherwise a case-insensitive substring of the entry name, so "global.ini" matches every language's file. A filter ending in "xml" also selects .dcb files.

**[Lines 24–25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.h#L24-L25)** · above `bool globMatches(std::string_view pattern, std::string_view name);`

Case-insensitive glob over the whole entry name: '\*' matches any run of characters (including '/'), '?' matches one. "Data/Game\*.dcb".

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.h#L35)** · in `struct ExtractOptions`, on `unsigned threads = 0;`

0 = hardware concurrency

**[Lines 38–39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.h#L38-L39)** · in `struct ExtractOptions`, above `std::function<Result<std::vector<std::uint8_t>>(std::string_view name, std::vector<std::uint8_t> bytes)>`

Rewrites an entry's decoded bytes before they are written (e.g. CryXmlB to XML). Entries are streamed to disk when this is empty.

**[Line 47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.h#L47)** · in `struct ExtractStats`, on `std::size_t skipped = 0;`

already present (skipExisting)

**[Lines 52–55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.h#L52-L55)** · above `Result<ExtractStats> extract(const Archive &archive, std::span<const std::size_t> entries,`

Writes each entry to &lt;outputDir>/&lt;entry name>, in parallel. Each file is written to a temporary name and renamed into place, so a failed or cancelled run never leaves a truncated file that skipExisting would then keep forever (unp4k's behaviour).

**[Line 59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/Extractor.h#L59)** · above `std::filesystem::path entryOutputPath(const std::filesystem::path &outputDir, std::string_view name);`

Output path of an entry under `outputDir`.

## `TreeIndex.cpp`

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.cpp#L15)** · above `int compareCaseless(std::string_view a, std::string_view b)`

-1/0/1 comparing ASCII case-insensitively.

**[Lines 46–48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.cpp#L46-L48)** · in `TreeIndex::build`, above `auto folderOf = [&](std::string_view dir, auto &self) -> NodeId {`

The folder for `dir` (a prefix of some item path), created with its ancestors when new. Parents are always created before their children, so a parent's id is lower than its children's.

**[Line 78](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.cpp#L78)** · in `TreeIndex::build`, on `if (name.empty()) {`

a zip folder entry ("a/b/")

**[Line 97](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.cpp#L97)** · in `TreeIndex::build`, above `std::vector<NodeId> order(nodes.size() - 1);`

Group siblings: by parent, folders first, then name ignoring case.

**[Line 124](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.cpp#L124)** · in `TreeIndex::build`, above `for (std::size_t id = nodes.size() - 1; id > 0; --id) {`

Totals: children have higher ids than their parents.

**[Lines 159–160](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.cpp#L159-L160)** · in `TreeIndex::find`, above `const bool wantFolder = !path.empty();`

More path to come needs a folder; at the end a file wins over a folder of the same name.

## `TreeIndex.h`

**[Lines 13–20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L13-L20)** · above `class TreeIndex`

A directory tree over a flat list of '/'-separated paths (an archive's 1.37M entry names, DataForge record paths), for browsing. Folders merge case-insensitively and list before files; siblings sort by name ignoring case. Each folder's children sit in one contiguous range, so a tree view can ask for "child n of folder x" in constant time.

Names are views into the caller's path strings, which must outlive the index.

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L31)** · in `struct Item`, on `std::uint64_t packed = 0;`

compressed size

In `struct Node`:

| Line | Code | Note |
|---|---|---|
| [38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L38) | `std::uint32_t row = 0;` | position among the parent's children |
| [39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L39) | `std::uint32_t firstChild = 0;` | into the child table |

In `struct Node`:

| Line | Code | Note |
|---|---|---|
| [41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L41) | `std::uint32_t item = kNone;` | the Item a file came from; kNone for folders |
| [42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L42) | `std::uint32_t files = 0;` | folders: files beneath |
| [43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L43) | `std::uint64_t size = 0;` | folders: totals beneath |

**[Lines 47–48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L47-L48)** · in `class TreeIndex`, above `static std::optional<TreeIndex> build(std::span<const Item> items,`

Builds the tree. Returns nothing if `cancel` was raised. A path that names both a file and a folder ("a/b" and "a/b/c") keeps both nodes.

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L61)** · in `class TreeIndex`, above `std::string path(NodeId id) const;`

"Data/Libs/x.xml" (no leading slash; the root is "").

**[Line 63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L63)** · in `class TreeIndex`, above `std::optional<NodeId> find(std::string_view path) const;`

Case-insensitive; '\\' or '/'. The root for "".

**[Line 65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/p4k/TreeIndex.h#L65)** · in `class TreeIndex`, above `void collectItems(NodeId id, std::vector<std::uint32_t> &out) const;`

The items of every file at or beneath `id`, in tree order.
