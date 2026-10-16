# `tools/scxloadout`

`scxloadout`: the ship loadout catalog (`core/loadout`) outside the app, for checking it against real game data. Links `sccore`; not shipped. Build its cache with `scxmissions forge`.

Source: [`tools/scxloadout`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tools/scxloadout)

Notes: [the comments that used to be in these files](Notes-tools-scxloadout), each linked to the line it described.

## `main.cpp`

```
scxloadout ships  <cache-dir> <base.ini>                        every ship, with a summary
scxloadout show   <cache-dir> <base.ini> <ship-id>              a ship's stock loadout and totals
scxloadout audit  <cache-dir> <base.ini>                        stock entries the catalog can't place
scxloadout compat <cache-dir> <base.ini> <ship-id> <slot-path>  what fits a slot
```

- **`ships`** lists every ship the catalog found, with counts.
- **`show`** prints a ship's slot tree as the Loadout tab builds it (`Loadout`), with each item, followed by the computed totals (`Performance`).
- **`audit`** lists stock loadout entries the catalog couldn't place: an unknown item, a port the ship doesn't have, an item that doesn't fit. It's the quickest way to see what a game patch broke, and where the stale class-name/reference disagreements are.
- **`compat`** lists what fits one slot, in the order the swap list shows them, for checking the compatibility rules (`fits`).

Ship ids are record class names (`AEGS_Avenger_Stalker`); slot paths are port names joined with `/`.
