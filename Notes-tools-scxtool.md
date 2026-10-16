# Notes: `tools/scxtool`

The comments that used to sit in the source files of `tools/scxtool`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tools/scxtool`](Code-tools-scxtool).

## `CMakeLists.txt`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/CMakeLists.txt#L1)** · above `add_executable(scxtool main.cpp)`

Developer CLI over the engine (parity runs, timing). Not shipped.

## `main.cpp`

Sections: DataForge

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L1-L2)** · above `#include "engine/Parallel.h"`

scxtool: developer CLI over the engine, for parity runs and timing. Not shipped with the app.

**[Lines 184–187](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L184-L187)** · above `int cmdVerify(const char *path, std::size_t every)`

Decodes entries and checks them against the archive's own records: the stored bytes against the 0x5003 SHA-256, the decoded size against the central directory. `every` = 1 checks all entries; encrypted ones are always checked.

**[Line 237](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L237)** · above `int cmdExtract(int argc, char **argv)`

unp4k-style extraction: `filter` uses unp4k's rules unless --glob.

**[Line 309](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L309)** · above `int cmdCryXmlCheck(const char *path, std::size_t every)`

Converts every CryXml entry and checks that the result is well-formed XML.

**[Line 315](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L315)** · in `cmdCryXmlCheck`, above `static const std::vector<std::string_view> kXmlExtensions = {`

Extensions CryEngine stores as XML (binary or text).

### DataForge

**[Line 378](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L378)** · above `const std::vector<std::string> kKeepSubpaths = {`

Smart Citizen's DATAFORGE\_KEEP\_SUBPATHS (src/utils/pak\_extractor.py).

**[Lines 498–499](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L498-L499)** · above `void normalizeUnforgeOutput(std::string &text)`

unforge's output has a JIT-dependent extra stack frame in a few of its null-pointer error messages; drop it so both forms compare equal.

**[Line 537](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L537)** · in `cmdForgeCompare`, above `std::vector<std::string> cached;`

Every cached file under the chosen subtrees.

**[Line 591](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L591)** · in `cmdForgeCompare`, above `std::vector<std::string> missing;`

Records the cache should have but doesn't.

**[Lines 626–628](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L626-L628)** · above `int cmdRecord(const char *source, std::string_view query, std::size_t max)`

Prints records as XML, found by GUID or by a substring of their name or path. Reaches records that share a file with another, which `forge` never writes (tags, for one).

**[Line 658](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxtool/main.cpp#L658)** · above `int cmdGameData(int argc, char **argv)`

sc.gamedata's CLI: game\_data.json from the archive's (or a) Game2.dcb.
