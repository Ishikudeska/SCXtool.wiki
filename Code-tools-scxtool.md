# `tools/scxtool`

`scxtool`: a command-line program over the engine, for checking the engine against real game data, parity runs and timing. It links only `scengine` (no Qt), and isn't shipped with the app. Built when `SC_BUILD_TOOLS` is on (the debug presets).

Not to be confused with the app itself, which is also called SCXtool; this developer tool is the lower-case `scxtool`.

Source: [`tools/scxtool`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tools/scxtool)

Notes: [the comments that used to be in these files](Notes-tools-scxtool), each linked to the line it described.

## `main.cpp`

One subcommand per engine feature. Each prints its result and how long it took, which makes it handy for performance work.

| Command | Does | Exercises |
|---|---|---|
| `info <archive>` | Archive summary: entry count, sizes, methods, encryption | `p4k::Archive::open` |
| `list <archive> [substring]` | Lists entries | Directory parsing |
| `cat <archive> <entry> [out]` | Writes one entry's decoded bytes | `Archive::read` |
| `verify <archive> [every-nth]` | Checks entries' SHA-256 against CIG's stored hashes | `storedHash`, `crypto::Sha256` |
| `extract <archive> <filter> <out> [--glob] [--xml]` | unp4k-style extraction; `--xml` converts CryXML | `p4k::extract`, `cryxml` |
| `cryxml <archive> <entry>` | One CryXML entry as text | `cryxml::toXml` |
| `cryxml-check <archive> [every-nth]` | Converts many CryXML entries and reports failures | `cryxml` |
| `forge <archive\|dcb> <out> [subpath...]` | DataForge records to XML files | `forge::exportRecords` |
| `forge-compare <archive\|dcb> <unforge-root> [subpath...]` | Compares with unforge's output; defaults to the subtrees Smart Citizen cached | `forge::RecordBuilder` |
| `record <archive\|dcb> <guid\|name> [max]` | Finds and prints records | `DataForge` lookups |
| `gamedata <archive\|dcb> [--output f] [--base-ini f] [--overlay f] [--channel c] [--generated-at t]` | Writes `game_data.json` | `gamedata::buildGameDataJson` |

A `.dcb` can be given instead of an archive for the DataForge commands; it's loaded directly, which is faster than reading it out of `Data.p4k` each time. `gamedata` isn't listed in the tool's own usage text yet.
