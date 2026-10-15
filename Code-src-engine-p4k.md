# `src/engine/p4k`

Notes moved out of the source files in `src/engine/p4k`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Archive.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp)

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L17)** · `constexpr std::uint32_t kLocalHeaderSig = 0x04034b50;    // PK\3\4`

> PK\3\4

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L18)** · `constexpr std::uint32_t kCigLocalHeaderSig = 0x14034b50; // PK\3\x14, accepted by unp4k, unused today`

> PK\3\x14, accepted by unp4k, unused today

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L34)** · `constexpr std::size_t kReadChunk = 1 << 20; // multiple of the AES block size`

> multiple of the AES block size

**[Line 83](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L83)** · `struct ExtraField`

> --- Extra fields ---------------------------------------------------------

**[Line 95](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L95)** · `bool tiles = false; // the fields cover the extra data exactly`

> the fields cover the extra data exactly

**[Line 106](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L106)** · `ExtraFields splitExtra(std::span<const std::uint8_t> extra, bool lengthIncludesHeader)`

> CIG's lengths include the 4-byte tag+length header; standard ZIP's don't.

**[Line 140](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L140)** · `std::vector<std::uint8_t> &outputBuffer()`

> --- Decoders -------------------------------------------------------------

**[Line 159](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L159-L160)** · `class StoredDecoder final : public Decoder`

> Passes bytes through. For decrypted data it drops trailing zero bytes, as
> the C# does after decrypting (the AES padding is zeros).

**[Line 272](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L272-L274)** · `class ZstdDecoder final : public Decoder`

> Method 100. unp4k checks for the zstd magic and passes the bytes through
> unchanged when it is missing. Decodes exactly one frame: encrypted entries
> carry up to 15 zero bytes of AES padding after it.

**[Line 344](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L344)** · `break; // needs more input`

> needs more input

**[Line 406](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L406-L407)** · `const std::size_t tailSize = static_cast<std::size_t>(std::min<std::uint64_t>(size, 1 << 20));`

> Scan back for the end record. Data.p4k has a 16-byte "CIG" comment and
> then 828 zero bytes after it, so it is not at the very end.

**[Line 439](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L439-L440)** · `directoryEnd = zip64Pos;`

> The directory size field (z + 40) is 1,024 bytes too large in LIVE's
> Data.p4k, so bound the directory by where the ZIP64 record starts.

**[Line 456](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L456)** · `std::vector<std::uint8_t> buf(kDirectoryChunk);`

> Stream the directory through a bounded buffer: one pass, no 443 MB copy.

**[Line 575](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.cpp#L575)** · `break; // keep the first, as SharpZipLib's FindEntry does`

> keep the first, as SharpZipLib's FindEntry does

## [`Archive.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h)

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L21)** · `enum class Method : std::uint16_t {`

> Compression methods seen in P4K archives. ZSTD is CIG's method 100.

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L28)** · `std::string_view methodName(std::uint16_t method);`

> unp4k's names for the methods ("Stored", "Deflated", "ZStd").

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L31)** · `inline constexpr std::array<std::uint8_t, 16> kCigKey = {0x5E, 0x7A, 0x20, 0x02, 0x30, 0x2E, 0xEB, 0x1A,`

> AES-128 key CIG uses for encrypted P4K entries (zero IV, CBC, no padding).

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L41)** · `std::uint32_t centralOffset = 0; // this entry's record, relative to the central directory start`

> this entry's record, relative to the central directory start

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L46)** · `std::uint16_t flags = 0; // zip general-purpose flags`

> zip general-purpose flags

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L47)** · `bool encrypted = false;  // CIG AES (0x5002 extra field)`

> CIG AES (0x5002 extra field)

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L50)** · `using Sink = std::function<Result<void>(std::span<const std::uint8_t>)>;`

> Receives decoded bytes in order. Returning an error stops the read.

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L56)** · `ProgressFn progress; // central-directory bytes parsed so far`

> central-directory bytes parsed so far

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L61-L70)** · `class Archive`

> A Star Citizen P4K archive (also reads plain ZIP/ZIP64 files).
>
> The format is ZIP64 with CIG extensions: method 100 is ZSTD, and a fixed
> 206-byte extra field whose lengths include their own 4-byte headers carries
> the ZIP64 sizes (0x0001), an encryption flag (0x5002) and a SHA-256 of the
> stored bytes (0x5003). Names use backslashes; they are exposed with '/'.
>
> The central directory (443 MB for LIVE) is parsed once at open into a
> compact index. All reads are positional, so one Archive can be shared by
> any number of threads.

**[Line 84](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L84)** · `std::optional<std::size_t> find(std::string_view path) const;`

> Case-insensitive lookup; accepts '\' or '/'.

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L87-L88)** · `Result<void> read(std::size_t index, const Sink &sink) const;`

> Decoded content: decrypted if needed, then decompressed. Fails with
> Errc::Corrupt if the result is not the central directory's size.

**[Line 92](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L92)** · `Result<void> readStored(std::size_t index, const Sink &sink) const;`

> The bytes as stored in the archive (before decryption).

**[Line 95](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L95-L96)** · `Result<std::optional<crypto::Sha256::Digest>> storedHash(std::size_t index) const;`

> SHA-256 of the stored bytes from CIG's 0x5003 field, read from the
> central directory on demand. Empty if the entry has none.

**[Line 113](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Archive.h#L113)** · `mutable std::vector<std::uint32_t> lookup_; // open-addressed hash of lower-cased names`

> open-addressed hash of lower-cased names

## [`Extractor.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.cpp)

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.cpp#L58)** · `std::size_t p = 0, n = 0;`

> Iterative wildcard match with single-star backtracking.

## [`Extractor.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h)

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h#L18-L21)** · `bool unp4kFilterMatches(std::string_view filter, std::string_view name);`

> unp4k's command-line filter. "*.ext" means ".ext"; "*" and ".*" match
> everything; otherwise a case-insensitive substring of the entry name, so
> "global.ini" matches every language's file. A filter ending in "xml" also
> selects .dcb files.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h#L24-L25)** · `bool globMatches(std::string_view pattern, std::string_view name);`

> Case-insensitive glob over the whole entry name: '*' matches any run of
> characters (including '/'), '?' matches one. "Data/Game*.dcb".

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h#L35)** · `unsigned threads = 0; // 0 = hardware concurrency`

> 0 = hardware concurrency

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h#L38-L39)** · `std::function<Result<std::vector<std::uint8_t>>(std::string_view name, std::vector<std::uint8_t> bytes)>`

> Rewrites an entry's decoded bytes before they are written (e.g.
> CryXmlB to XML). Entries are streamed to disk when this is empty.

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h#L47)** · `std::size_t skipped = 0; // already present (skipExisting)`

> already present (skipExisting)

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h#L52-L55)** · `Result<ExtractStats> extract(const Archive &archive, std::span<const std::size_t> entries,`

> Writes each entry to &lt;outputDir&gt;/&lt;entry name&gt;, in parallel. Each file is
> written to a temporary name and renamed into place, so a failed or
> cancelled run never leaves a truncated file that skipExisting would then
> keep forever (unp4k's behaviour).

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/Extractor.h#L59)** · `std::filesystem::path entryOutputPath(const std::filesystem::path &outputDir, std::string_view name);`

> Output path of an entry under `outputDir`.

## [`TreeIndex.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.cpp)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.cpp#L15)** · `int compareCaseless(std::string_view a, std::string_view b)`

> -1/0/1 comparing ASCII case-insensitively.

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.cpp#L46-L48)** · `auto folderOf = [&](std::string_view dir, auto &self) -> NodeId {`

> The folder for `dir` (a prefix of some item path), created with its
> ancestors when new. Parents are always created before their children,
> so a parent's id is lower than its children's.

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.cpp#L78)** · `if (name.empty()) { // a zip folder entry ("a/b/")`

> a zip folder entry ("a/b/")

**[Line 97](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.cpp#L97)** · `std::vector<NodeId> order(nodes.size() - 1);`

> Group siblings: by parent, folders first, then name ignoring case.

**[Line 124](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.cpp#L124)** · `for (std::size_t id = nodes.size() - 1; id > 0; --id) {`

> Totals: children have higher ids than their parents.

**[Line 159](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.cpp#L159-L160)** · `const bool wantFolder = !path.empty();`

> More path to come needs a folder; at the end a file wins over a
> folder of the same name.

## [`TreeIndex.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L13-L20)** · `class TreeIndex`

> A directory tree over a flat list of '/'-separated paths (an archive's
> 1.37M entry names, DataForge record paths), for browsing. Folders merge
> case-insensitively and list before files; siblings sort by name ignoring
> case. Each folder's children sit in one contiguous range, so a tree view
> can ask for "child n of folder x" in constant time.
>
> Names are views into the caller's path strings, which must outlive the
> index.

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L31)** · `std::uint64_t packed = 0; // compressed size`

> compressed size

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L38)** · `std::uint32_t row = 0;        // position among the parent's children`

> position among the parent's children

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L39)** · `std::uint32_t firstChild = 0; // into the child table`

> into the child table

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L41)** · `std::uint32_t item = kNone; // the Item a file came from; kNone for folders`

> the Item a file came from; kNone for folders

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L42)** · `std::uint32_t files = 0;    // folders: files beneath`

> folders: files beneath

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L43)** · `std::uint64_t size = 0;     // folders: totals beneath`

> folders: totals beneath

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L47-L48)** · `static std::optional<TreeIndex> build(std::span<const Item> items,`

> Builds the tree. Returns nothing if `cancel` was raised. A path that
> names both a file and a folder ("a/b" and "a/b/c") keeps both nodes.

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L61)** · `std::string path(NodeId id) const;`

> "Data/Libs/x.xml" (no leading slash; the root is "").

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L63)** · `std::optional<NodeId> find(std::string_view path) const;`

> Case-insensitive; '\' or '/'. The root for "".

**[Line 65](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L65)** · `void collectItems(NodeId id, std::vector<std::uint32_t> &out) const;`

> The items of every file at or beneath `id`, in tree order.

**[Line 67](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/p4k/TreeIndex.h#L67)** · `NodeId nodeOfItem(std::uint32_t index) const { return itemNodes_[index]; }`

> The node built from item `index`.
