# Notes: `tools/scxloadout`

The comments that used to sit in the source files of `tools/scxloadout`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tools/scxloadout`](Code-tools-scxloadout).

## `CMakeLists.txt`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxloadout/CMakeLists.txt#L1)** · above `add_executable(scxloadout main.cpp)`

Developer CLI: the ship loadout catalog over a real DataForge cache. Not shipped.

## `main.cpp`

**[Lines 1–7](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxloadout/main.cpp#L1-L7)** · above `#include "core/loadout/Catalog.h"`

scxloadout: the ship loadout catalog outside the app, for checking it against real game data. Build the cache with `scxmissions forge`.

```
scxloadout ships <cache-dir> <base.ini>             every ship, with a summary
scxloadout show <cache-dir> <base.ini> <ship-id>    a ship's stock loadout and totals
scxloadout audit <cache-dir> <base.ini>             stock entries the catalog can't place
scxloadout compat <cache-dir> <base.ini> <ship-id> <slot-path>   what fits a slot
```

**[Line 220](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxloadout/main.cpp#L220)** · above `int compat(const QString &cache, const QString &baseIni, const QString &id, const QString &path)`

What fits one of a ship's slots.

**[Lines 234–235](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxloadout/main.cpp#L234-L235)** · above `int audit(const QString &cache, const QString &baseIni)`

Stock loadout entries the catalog can't place: items it doesn't know, ports the ship or the item doesn't have.

**[Line 262](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/scxloadout/main.cpp#L262)** · in `audit`, on `continue;`

its children can't be placed either way
