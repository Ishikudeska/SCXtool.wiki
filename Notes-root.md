# Notes: repository root

The comments that used to sit in the source files of the repository root, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [Repository root](Code-root).

## `.git-blame-ignore-revs`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.git-blame-ignore-revs#L1-L3)** · above `bd60d784cf62234d1cfe17af96cacd1c3c01d863`

Commits that only reformat code, hidden from blame. GitHub reads this file automatically; for local `git blame`, run once:

```
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

**[Line 5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.git-blame-ignore-revs#L5)** · above `bd60d784cf62234d1cfe17af96cacd1c3c01d863`

Apply .clang-format to all C++ sources

## `.gitattributes`

**[Line 3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.gitattributes#L3)** · above `*.bat text eol=crlf`

Windows-only files keep CRLF.

**[Line 9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.gitattributes#L9)** · above `tests/fixtures/** -text`

Byte-exact fixtures: never normalize line endings or encodings.

## `.gitignore`

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.gitignore#L1-L2)** · above `/Smart Citizen CPLusPLus/`

Reference sources (the original Python app and the C# tools). Kept locally as porting references and test oracles, never committed.

**[Line 6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.gitignore#L6)** · above `/build/`

Build trees and packaged artifacts

**[Line 11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.gitignore#L11)** · above `CMakeUserPresets.json`

Local CMake / IDE state

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.gitignore#L22)** · above `/tools/parity/.venv/`

Parity-test scratch output

**[Line 26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.gitignore#L26)** · above `/smart-citizen-main/`

smart-citizen parity version kept

## `CMakeLists.txt`

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/CMakeLists.txt#L18)** · above `set(QT_QML_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})`

QML modules at the build root, where qmlls (-b &lt;build dir>) looks for them.
