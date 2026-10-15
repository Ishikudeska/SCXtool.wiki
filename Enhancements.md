# Enhancements

Every category, and most individual lines, can be turned on or off from the Enhancements tab.

## Name tags

Bracketed tags on item names tell you what an item is without opening its description:

- **Components** (shields, power plants, coolers, quantum drives, jump drives) get class, size and grade, for example `[MIL-S1-A] Bracer`. An optional Type element adds the component type.
- **Ship weapons** get damage type and size, for example `[Energy-S3]`. Mining lasers get type and size instead.
- **Missiles** get tracking type and size, for example `[IR-S2] Arrester`.
- **Commodities** can show a label, what their crafting materials are used for, and a collection tag.

The **Tag Builder** controls how tags look: the order of the parts, which parts appear, abbreviation length (`M`, `MIL` or `Military`), the separator, the bracket style, and whether the tag goes before or after the name. A live preview shows the result.

## Stat blocks

Descriptions get a stats section built from the item's records. Depending on the item, this covers things like SCM speed, cargo capacity, shield HP, DPS, mining laser beam stats (fracture and extraction), and handheld salvage tool rates. The block can sit above or below the lore text.

## Missions

- **MISSION DETAILS** block on contract descriptions: mission type, difficulty, spawns, reputation, blueprints, ace pilots and resource signatures. Each line can be shown or hidden.
- **XP with its reputation track**, for example `750 XP (Hauling)`.
- **POTENTIAL BLUEPRINTS** and **ITEM REWARDS** sections listing what a contract can pay out, read from the game's contract generators.
- **Title tags**: reputation reward, `[ACE]`, and `[BP]` when every version of a mission pays a blueprint or `[BP?]` when it only sometimes does.
- **Section labels** (MISSION DETAILS, POTENTIAL BLUEPRINTS and so on) and their emphasis style can be renamed and restyled.

## Hauling routes in titles

Hauling contract titles can lead with their route, for example `Area18 > Lorville - <original title>`. Multi-stop hauls list every drop-off (`Area18 > Lorville, New Babbage`). You choose whether the route is prepended, appended or replaces the title, the arrow style (including arrows that show one or many endpoints on each side), and how much of each location to show. Optional shortening trims the stock title (for example "Opportunity for Independent Cargo Hauler" becomes "Intro") and abbreviates cargo sizes ("Extra Small" becomes "XS") so the route fits.

## Mining, crafting and commodities

- Ore names can carry their base resource signature, for example `Aluminium (RS 4285)`, which shows up everywhere the game displays the name, including the mission tracker.
- Recco Battaglia scan and mining contracts get an `[RS ####]` title tag and an optional breakdown of each target ore's RS values.
- The Mining Compendium journal entry lists each ore's base RS next to the locations where it can be mined.
- Crafting materials show a BLUEPRINT DATA section with what they are used to craft and where to find them.

## Other enhancements

- **Medical consumables**: MedPen, OxyPen, AdrenaPen and the other CureLife pens get a plain line saying what they actually do.
- **Ship favorites**: star a ship and its name gets a prefix (default `*`) that sorts it to the top of the in-game ship list.
- **Fixes for CIG data bugs**: declarative patch files under `resources/patches/` work around known mistakes in the game data, such as a contract pointing at another mission's description. They are reapplied on every regeneration and can be deleted once CIG fixes the bug.
