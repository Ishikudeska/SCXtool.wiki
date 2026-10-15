# `tools/scxtool`

Notes moved out of the source files in `tools/scxtool`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/CMakeLists.txt#L1)** · `add_executable(scxtool main.cpp)`

> Developer CLI over the engine (parity runs, timing). Not shipped.

## [`main.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L1-L2)** · `#include "engine/Parallel.h"`

> scxtool: developer CLI over the engine, for parity runs and timing.
> Not shipped with the app.

**[Line 184](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L184-L187)** · `int cmdVerify(const char *path, std::size_t every)`

> Decodes entries and checks them against the archive's own records: the
> stored bytes against the 0x5003 SHA-256, the decoded size against the
> central directory. `every` = 1 checks all entries; encrypted ones are always
> checked.

**[Line 237](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L237)** · `int cmdExtract(int argc, char **argv)`

> unp4k-style extraction: `filter` uses unp4k's rules unless --glob.

**[Line 309](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L309)** · `int cmdCryXmlCheck(const char *path, std::size_t every)`

> Converts every CryXml entry and checks that the result is well-formed XML.

**[Line 315](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L315)** · `static const std::vector<std::string_view> kXmlExtensions = {`

> Extensions CryEngine stores as XML (binary or text).

**[Line 374](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L374)** · `constexpr std::string_view kRecordsRoot = "libs/foundry/records/";`

> --- DataForge ---------------------------------------------------------------

**[Line 378](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L378)** · `const std::vector<std::string> kKeepSubpaths = {`

> Smart Citizen's DATAFORGE_KEEP_SUBPATHS (src/utils/pak_extractor.py).

**[Line 498](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L498-L499)** · `void normalizeUnforgeOutput(std::string &text)`

> unforge's output has a JIT-dependent extra stack frame in a few of its
> null-pointer error messages; drop it so both forms compare equal.

**[Line 537](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L537)** · `std::vector<std::string> cached;`

> Every cached file under the chosen subtrees.

**[Line 591](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L591)** · `std::vector<std::string> missing;`

> Records the cache should have but doesn't.

**[Line 626](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L626-L628)** · `int cmdRecord(const char *source, std::string_view query, std::size_t max)`

> Prints records as XML, found by GUID or by a substring of their name or
> path. Reaches records that share a file with another, which `forge` never
> writes (tags, for one).

**[Line 658](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxtool/main.cpp#L658)** · `int cmdGameData(int argc, char **argv)`

> sc.gamedata's CLI: game_data.json from the archive's (or a) Game2.dcb.
