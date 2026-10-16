# `src/core/loadout`

The Loadout tab's logic: every player ship with its hardpoints and stock loadout, every ship item with its stats, swapping items, and adding up what a loadout does. Like the missions catalog, this is SCXtool's own feature rather than a port. The UI side is `app/LoadoutController`; `scxloadout` prints the same data for checking.

Source: [`src/core/loadout`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/loadout)

Notes: [the comments that used to be in these files](Notes-src-core-loadout), each linked to the line it described.

## `Catalog.h` / `Catalog.cpp`

**`buildCatalog(sources, cancel)`** reads the DataForge cache, the vehicle implementation XMLs that extraction writes to `raw/vehicles`, and the display language's `base.ini`. It produces ships and items.

**Items** (`Item`): every ship item of the types a loadout cares about (`wantedTypes()`: weapons, missiles and racks, shields, power plants, coolers, quantum drives, thrusters, armor, countermeasures, gimbals and turrets, and so on). Each has:

- Identity and text: class-name id (`POWR_LPLT_S01_PowerBolt_SCItem`), GUID, name, short name, description, manufacturer, type and sub-type, and class (Civilian, Military, ...) from the description's "Class" line. `gradeLetter()` gives the grade.
- Tags and required tags, its own `ports` (a gimbal holds a gun, a rack holds missiles) and the `loadout` it comes with.
- `resources`: how it sits in the game's 4.x power network, its consumption and the output it delivers at each number of power pips (`PowerRange`).
- Stats, depending on the type: `WeaponStats` (damage per shot by type, fire rate, heat and capacitor; `burstDps()`, `sustainedDps()`, `timeToOverheat()`), `MissileStats`, `ShieldStats` (HP, regeneration, resistance and absorption per damage type), `QuantumStats`, `ThrusterStats`, `ArmorStats` (damage multipliers and deflection thresholds), `FlightStats`, `CountermeasureStats`.

`Damage` holds a value per damage type (physical, energy, distortion, thermal, biochemical, stun) with `total()` and arithmetic.

**Ships** (`Ship`): every player ship and ground vehicle, with name, manufacturer, career and role, its hull parts (for HP: `hullHp()`, `vitalHp()`), its `ports` (hardpoints) and port tags, its stock `loadout`, and its power pools. Ports come from the vehicle implementation XML with the ship's **variant modifications** applied. Many ships are a base vehicle plus a modification file, so this is how variants get their own hardpoints. `isPlayerShipRecord` filters out AI, template, tutorial and event copies.

**Compatibility.** `fits(port, item, shipTags)` decides whether an item can go in a port: its type and sub-type must be one the port takes (`PortType`), its size must fit, and the tags each side requires of the other must be present (port tags, required tags, and the ship's tags).

**Stale stock entries.** Records name each stock item twice, by class name and by GUID reference, and in a few hundred entries the two disagree (one was copied from another ship and left stale). `LoadoutEntry` keeps both; `Loadout` picks per entry, as below.

## `Loadout.h` / `Loadout.cpp`

A ship's fitted items as a tree of **slots**: the ship's ports, each holding an item, whose own ports hold more (a gimbal's gun, a rack's missiles). Each slot has a `path` of port names from the ship down, for example `hardpoint_weapon_class2_nose/hardpoint_class_2`, which identifies it in saved loadouts.

- `Loadout(catalog, ship)` starts from the stock loadout. `stockItem` resolves each stock entry: when the class name and the reference disagree, the item that holds the entry's child entries wins, then the one that fits the port, then the class name.
- `setItem(path, itemId)` fits an item in an editable slot if it fits, filling the new item's own ports with what it comes with; an empty id empties the slot.
- `compatible(path)` lists every named item that fits, best first: largest, then grade, then name. This is the swap list in the UI.
- `entries()` and `apply(entries)` save and restore a loadout as `(path, item id)` pairs. Only editable slots are saved, and on restore, slots that no longer exist or items that no longer fit after a game patch are skipped and counted.
- `changes()` lists slots that differ from stock; `forEach` walks every slot depth-first.

## `Performance.h` / `Performance.cpp`

What a loadout adds up to. Per-item figures come straight from the game's records. **Totals that depend on how CIG combines them are this app's own model of the game**, noted on each function in [the folder's notes](Notes-src-core-loadout#performanceh): power effects, signatures, quantum travel time and time to kill. Treat them as estimates.

**Power.** `consumers(loadout, plan)` lists the columns of the power screen: the weapons pool, and each powered item (flight, shields, quantum, radar, life support, coolers, utility). Pips come from the user's `PowerPlan`; anything the user hasn't set gets the game's default split. That means coolers 1 pip each, shields and life support full, radar its minimum, the weapon pool and engines half (the quantum drive full in NAV mode), then weapons, engines, radar, coolers and utility fill the remaining power in that order. `powerModifier(resources, pips)` is the share of an item's output it delivers at that many pips.

**Totals.** `computeTotals(loadout, consumers)` returns `Totals`:

- **Damage**, per gun and grouped by who fires it: pilot, manned turrets, remote turrets, point defense. Each group has alpha, burst DPS and sustained DPS, plus burst damage by type. Sustained DPS accounts for overheating or the capacitor emptying, with the capacitor refilling at the weapon pool's power share.
- **Defense**: shield HP and regeneration (powered generators only), the best generator's resistance and absorption, and the hull's armor multipliers and deflection.
- **Power, cooling and signatures** (modelled).
- **Flight**: thrust by direction, empty and loaded mass, forward acceleration, hydrogen and quantum fuel.
- **Quantum**: the drive's stats and range on a full tank.

**Models.**

- `quantumTravelTime(drive, metres)`: seconds of travel, not counting spool. It models stage one accelerating to half the drive's speed, stage two to full speed, and braking the same way.
- `engage(attacker, target)`: the attacker's sustained fire against a target ship. Shields take their absorbed share, reduced by their resistance, and the rest bleeds through to the hull. The hull takes damage through its armor, and a hit doing less than the armor's deflection for its damage type glances off. Shield regeneration is ignored, as under continuous fire. The result is the time until shields drop, the time until the vital hull is destroyed, and how many guns can't penetrate the armor at all.
