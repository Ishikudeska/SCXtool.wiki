# `tools/scxloadout`

Notes moved out of the source files in `tools/scxloadout`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxloadout/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxloadout/CMakeLists.txt#L1)** · `add_executable(scxloadout main.cpp)`

> Developer CLI: the ship loadout catalog over a real DataForge cache. Not shipped.

## [`main.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxloadout/main.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxloadout/main.cpp#L1-L7)** · `#include "core/loadout/Catalog.h"`

> scxloadout: the ship loadout catalog outside the app, for checking it
> against real game data. Build the cache with `scxmissions forge`.
>
>   scxloadout ships &lt;cache-dir&gt; &lt;base.ini&gt;             every ship, with a summary
>   scxloadout show &lt;cache-dir&gt; &lt;base.ini&gt; &lt;ship-id&gt;    a ship's stock loadout and totals
>   scxloadout audit &lt;cache-dir&gt; &lt;base.ini&gt;             stock entries the catalog can't place
>   scxloadout compat &lt;cache-dir&gt; &lt;base.ini&gt; &lt;ship-id&gt; &lt;slot-path&gt;   what fits a slot

**[Line 220](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxloadout/main.cpp#L220)** · `int compat(const QString &cache, const QString &baseIni, const QString &id, const QString &path)`

> What fits one of a ship's slots.

**[Line 234](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxloadout/main.cpp#L234-L235)** · `int audit(const QString &cache, const QString &baseIni)`

> Stock loadout entries the catalog can't place: items it doesn't know,
> ports the ship or the item doesn't have.

**[Line 262](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tools/scxloadout/main.cpp#L262)** · `continue; // its children can't be placed either way`

> its children can't be placed either way
