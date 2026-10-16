# Notes: `src/core/loadout`

The comments that used to sit in the source files of `src/core/loadout`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/loadout`](Code-src-core-loadout).

## `Catalog.cpp`

**[Lines 42–43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L42-L43)** · above `double numAny(Node n, std::initializer_list<const char *> attrs, double fallback = 0)`

The first of `attrs` the element has (attribute names vary in case between the vehicle XMLs).

**[Lines 80–82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L80-L82)** · above `struct Description`

"Item Type: Power Plant\\nManufacturer: ...\\n\\nThe PowerBolt ...": the "Key: Value" header lines, and the prose after them. The text holds literal "\\n" escapes, as base.ini does.

**[Lines 110–111](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L110-L111)** · above `QString fallbackName(const QString &id)`

"COOL\_AEGS\_S01\_Bracer\_SCItem" -> "COOL AEGS S01 Bracer": for items the language file doesn't name.

**[Line 141](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L141)** · in `parseLoadout`, on `e.refItem = u'#' + ref;`

resolved once every item is known

**[Line 151](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L151)** · above `Port portFromVehicleXml(const QString &name, Node itemPort, const missions::LocText &loc)`

What a vehicle XML ItemPort or an item's SItemPortDef says.

**[Lines 206–207](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L206-L207)** · above `double resourceAmount(Node amountParent)`

An amount in a resource delta: segments, standard units, or the smaller units.

**[Line 254](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L254)** · in `parseResources`, above `for (const Node other : findAll(params, "states/ItemResourceState")) {`

A quantum drive burns fuel in its travelling state, not the first one.

**[Lines 273–274](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L273-L274)** · above `Node firstWith(Node n, std::string_view part, const char *attr)`

The first element in `n`'s subtree (n included) whose tag contains `part` and that has a positive `attr`.

**[Line 293](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L293)** · above `class RefIndex`

Records by \_\_ref, read on first use: ammo and manufacturers.

**[Line 328](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L328)** · in `class Builder`, on `std::pair<QString, QString> manufacturer(const QString &guid);`

name, code

**[Lines 435–436](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L435-L436)** · above `const QSet<QString> &wantedTypes()`

The AttachDef types a loadout shows or counts; the rest (seats, doors, screens, controllers) are skipped before they are parsed.

**[Lines 481–482](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L481-L482)** · in `Builder::addItems`, above `QStringList files;`

Ship items, ground vehicle items, weapon mounts, mounted guns, and the doors folder's few modules.

**[Line 623](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L623)** · in `Builder::addItem`, above `st.fuelPerGm = item.resources.quantumFuel / 1000.0;`

The travelling state's micro units read as mSCU a gigametre.

**[Lines 696–699](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L696-L699)** · above `void applyModification(const XmlDoc &doc, const QString &name, const QString &vehiclesDir)`

Applies a vehicle XML's &lt;Modification name=...>: its patch file's elements replace the base elements with the same id, then its Elems set attributes. A patch can replace the root &lt;Vehicle> itself, so the Elems are read first and ids are looked up afresh: a replacement frees what it replaces.

**[Line 746](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L746)** · above `QString loadoutKey(const std::vector<LoadoutEntry> &entries)`

A stock loadout as text, to tell copies of a ship from variants.

**[Lines 824–825](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L824-L825)** · in `Builder::addShip`, above `if (const Node container = findDescendant(root, "SItemPortContainerComponentParams")) {`

Newer ships declare ports in the record too (components, turrets, life support); a record port replaces a vehicle XML one of the same name.

**[Lines 874–876](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L874-L876)** · in `Builder::addShips`, above `std::stable_sort(catalog_.ships.begin(), catalog_.ships.end(), [](const Ship &a, const Ship &b) {`

Records under one name: copies with the same stock loadout go (the shortest record name stays); the rest are variants and keep the part of the record name that sets them apart ("Kruger S-65 Stingray (Ballistic)").

**[Line 929](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L929)** · above `QStringView bareTag(const QString &tag)`

Tags compare without the "$" some records put in front of them.

**[Line 945](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L945)** · in `typeMatches`, above `if (t.subTypes.isEmpty() || item.subType.isEmpty() || same(item.subType, "UNDEFINED"_L1))`

An item of no particular subtype goes wherever its type does.

**[Lines 953–955](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.cpp#L953-L955)** · in `typeMatches`, above `if (same(t.type, "WeaponGun"_L1) && same(item.type, "Turret"_L1) && same(item.subType, "GunTurret"_L1))`

Gimbal mounts go in gun ports (mining gimbals in mining laser ports and the other way round), and a bare turret arm takes the guns and tools made for mounts, as the stock loadouts have them.

## `Catalog.h`

**[Lines 13–16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L13-L16)** · above `namespace core::loadout {`

The ship loadout catalog: every player ship with its hardpoints (from the vehicle implementation XMLs, variants applied) and stock loadout, and every ship item with the stats a loadout is judged by, read from the DataForge cache. Text is in the language of the base.ini it is given.

**[Line 19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L19)** · above `struct Damage`

Per damage type: damage, resistances, multipliers.

**[Lines 42–43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L42-L43)** · above `struct PortType`

An item type a port takes: "WeaponGun" with subtypes {"Gun"}; no subtypes for any.

In `struct Port`:

| Line | Code | Note |
|---|---|---|
| [52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L52) | `QString name;` | "hardpoint\_weapon\_class2\_nose" |
| [53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L53) | `QString label;` | the port's display name; may be empty |

In `struct Port`:

| Line | Code | Note |
|---|---|---|
| [55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L55) | `std::vector<PortType> types;` | empty: anything |
| [56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L56) | `QStringList portTags;` | tags the port offers an item's RequiredTags |
| [57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L57) | `QStringList requiredTags;` | tags an item must carry |
| [58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L58) | `bool editable = true;` | players can swap what's in it |
| [59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L59) | `bool hidden = false;` | "invisible": not shown on the ship's HUD |

**[Lines 62–63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L62-L63)** · above `struct PowerRange`

One step of a component's output by the power it gets: from `start` pips up it works at `modifier` of its full output.

**[Line 69](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L69)** · above `struct Resources`

The item's place in the 4.x resource network: its first (online) state.

In `struct Resources`:

| Line | Code | Note |
|---|---|---|
| [72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L72) | `double powerDraw = 0;` | power segments it takes at full power |
| [73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L73) | `double powerMinFraction = 0;` | of powerDraw, while on |
| [74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L74) | `double powerOutput = 0;` | power segments it generates |
| [75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L75) | `double coolantOutput = 0;` | coolant it generates |
| [76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L76) | `double quantumFuel = 0;` | its quantum fuel use, in the record's micro units |
| [77](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L77) | `double em = 0, ir = 0;` | nominal signatures while on |

In `struct WeaponStats`:

| Line | Code | Note |
|---|---|---|
| [83](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L83) | `QString fireMode;` | the default fire action's name ("Rapid") |
| [84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L84) | `double fireRate = 0;` | shots a minute |

In `struct WeaponStats`:

| Line | Code | Note |
|---|---|---|
| [86](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L86) | `Damage damage;` | a shot, all pellets |
| [87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L87) | `double speed = 0;` | m/s |
| [88](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L88) | `double range = 0;` | m: speed × lifetime |

In `struct WeaponStats`:

| Line | Code | Note |
|---|---|---|
| [90](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L90) | `int ammo = 0;` | magazine, or capacitor shots for a regenerating weapon |
| [91](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L91) | `bool regenerates = false;` | refills its capacitor from the weapon power pool |
| [92](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L92) | `double regenPerSecond = 0;` | capacitor shots refilled a second at full power |
| [93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L93) | `double regenCooldown = 0;` | s after firing before it refills |
| [94](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L94) | `double heatPerShot = 0;` | toward overheatTemperature |

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L96)** · in `struct WeaponStats`, on `double overheatFixTime = 0;`

s locked out once overheated

**[Line 100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L100)** · in `struct WeaponStats`, above `double timeToOverheat() const;`

s of continuous fire before it overheats; 0 when it never does.

**[Lines 102–103](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L102-L103)** · in `struct WeaponStats`, above `double sustainedDps(double efficiency = 1) const;`

Damage a second over a fire–overheat–recover or fire–empty–refill cycle, with the capacitor refilling at `efficiency` of full power.

**[Line 110](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L110)** · in `struct MissileStats`, on `QString tracking;`

"Infrared", "Electromagnetic", "CrossSection"

In `struct ShieldStats`:

| Line | Code | Note |
|---|---|---|
| [118](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L118) | `Damage resistanceMin, resistanceMax;` | 0..1 of damage the shield shrugs off |
| [119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L119) | `Damage absorptionMin, absorptionMax;` | 0..1 of damage the shield takes; the rest reaches the hull |

In `struct QuantumStats`:

| Line | Code | Note |
|---|---|---|
| [124](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L124) | `double speed = 0, splineSpeed = 0;` | m/s |
| [125](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L125) | `double spoolTime = 0, cooldown = 0;` | s |
| [126](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L126) | `double stageOneAccel = 0, stageTwoAccel = 0;` | m/s² |
| [127](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L127) | `double fuelPerGm = 0;` | SCU of quantum fuel a gigametre |

In `struct ThrusterStats`:

| Line | Code | Note |
|---|---|---|
| [132](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L132) | `QString kind;` | "Main", "Retro", "Maneuver", "Vtol" |
| [133](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L133) | `double thrust = 0;` | N |

In `struct ArmorStats`:

| Line | Code | Note |
|---|---|---|
| [138](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L138) | `Damage multiplier{1, 1, 1, 1, 1, 1};` | of damage the hull takes |
| [139](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L139) | `Damage deflection;` | a hit doing less than this per type glances off |

In `struct FlightStats`:

| Line | Code | Note |
|---|---|---|
| [145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L145) | `double scmSpeed = 0, boostForward = 0, boostBackward = 0, maxSpeed = 0;` | m/s |
| [146](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L146) | `double pitch = 0, yaw = 0, roll = 0;` | °/s |
| [147](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L147) | `double pitchBoost = 1, yawBoost = 1, rollBoost = 1;` | boosted: × these |
| [148](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L148) | `double boostCapacity = 0, boostRegen = 0, boostRegenDelay = 0;` | afterburner capacitor |

**[Line 153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L153)** · in `struct CountermeasureStats`, on `QString kind;`

"Decoy" (flares) or "Noise" (chaff)

**[Lines 157–159](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L157-L159)** · above `struct LoadoutEntry`

A stock loadout entry. Records name the item twice, by class name and by reference, and the two disagree in a few hundred entries (one copied from another ship and left stale); Loadout picks per entry.

In `struct LoadoutEntry`:

| Line | Code | Note |
|---|---|---|
| [163](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L163) | `QString item;` | the entityClassName's item id; may be empty |
| [164](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L164) | `QString refItem;` | the entityClassReference's item id; may be empty |

**[Line 170](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L170)** · in `struct Item`, on `QString id;`

the record's class name: "POWR\_LPLT\_S01\_PowerBolt\_SCItem"

In `struct Item`:

| Line | Code | Note |
|---|---|---|
| [173](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L173) | `QString manufacturer, manufacturerCode;` | "Lightning Power Ltd.", "LPLT" |
| [174](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L174) | `QString type, subType;` | AttachDef: "PowerPlant", "Power" |
| [175](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L175) | `int size = 0, grade = 0;` | grade 1..4 shows as A..D |
| [176](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L176) | `QString itemClass;` | "Civilian", "Military", ...: the description's Class line |

In `struct Item`:

| Line | Code | Note |
|---|---|---|
| [179](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L179) | `bool named = false;` | has a real display name (not a placeholder) |
| [180](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L180) | `std::vector<Port> ports;` | what it holds (gimbals, racks, turrets) |
| [181](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L181) | `std::vector<LoadoutEntry> loadout;` | what it comes with |

**[Line 191](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L191)** · in `struct Item`, on `double fuelCapacity = 0;`

SCU: fuel and quantum fuel tanks

**[Line 200](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L200)** · in `struct HullPart`, on `bool vital = false;`

the hull's main sections: losing one loses the ship

In `struct PowerPool`:

| Line | Code | Note |
|---|---|---|
| [205](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L205) | `QString itemType;` | "WeaponGun", "Shield", ... |
| [206](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L206) | `int size = 0;` | fixed pools: the pips the pool has |

**[Line 212](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L212)** · in `struct Ship`, on `QString id;`

"AEGS\_Avenger\_Stalker"

In `struct Ship`:

| Line | Code | Note |
|---|---|---|
| [216](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L216) | `double length = 0, width = 0, height = 0;` | m |
| [217](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L217) | `double mass = 0;` | kg, the hull without its items |

**[Line 230](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L230)** · in `struct Catalog`, on `std::vector<Ship> ships;`

by name

In `struct Catalog`:

| Line | Code | Note |
|---|---|---|
| [232](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L232) | `QHash<QString, int> byId;` | lower-cased item id -> items index |
| [233](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L233) | `QHash<QString, int> byGuid;` | item \_\_ref -> items index |
| [234](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L234) | `bool hasVehicles = false;` | the cache has vehicle definitions (newer caches only) |

In `struct CatalogSources`:

| Line | Code | Note |
|---|---|---|
| [242](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L242) | `QString recordsDir;` | dataForgeRecordsDir() |
| [243](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L243) | `QString vehiclesDir;` | dataForgeVehiclesDir() |
| [244](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L244) | `const IniMap *loc = nullptr;` | the display language's base.ini |

**[Lines 249–250](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L249-L250)** · above `bool fits(const Port &port, const Item &item, const QStringList &shipTags);`

Whether `item` can go in `port` on a ship offering `shipTags`: its type and size, and the tags each side requires of the other.

**[Line 253](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Catalog.h#L253)** · above `bool isPlayerShipRecord(const QString &recordName);`

The ship records players fly: not AI, template, tutorial or event copies.

## `Loadout.cpp`

**[Lines 58–59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.cpp#L58-L59)** · in `Loadout::Loadout`, above `for (const LoadoutEntry &entry : ship.loadout) {`

Stock items on ports the vehicle XML doesn't list (controllers, armor on some ships) still count; they can't be swapped.

**[Lines 87–88](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.cpp#L87-L88)** · in `Loadout::fill`, above `const LoadoutEntry *entry = entryFor(overrides, port.name);`

The ship's loadout names what goes in the item's ports; failing that, the item comes with its own.

**[Lines 147–149](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.cpp#L147-L149)** · in `Loadout::compatible`, above `static const QRegularExpression notForSale(`

Placeholder and test records, and copies of an item under its name (turret or mission versions): the base record stands for them, unless a copy is what's fitted.

**[Lines 158–160](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.cpp#L158-L160)** · in `Loadout::compatible`, above `if (!fitted && (item.type == u"Turret" || item.type == u"TurretBase")) {`

Turrets: generic mounts ("gimbalMount", "turretMount", "fixedMount") and ones a tag ties to this ship or port. The rest are other ships' own turrets, which nothing stops on paper.

**[Line 183](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.cpp#L183)** · in `Loadout::compatible`, on `return a->grade < b->grade;`

A before D

**[Line 204](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.cpp#L204)** · in `Loadout::apply`, above `QList<QPair<QString, QString>> sorted = entries;`

Parents first, so a child's entry lands in the item its parent got.

## `Loadout.h`

**[Lines 11–13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L11-L13)** · above `namespace core::loadout {`

A ship's fitted items as a tree of slots: the ship's ports, each holding an item, whose own ports hold more (a gimbal's gun, a rack's missiles). Starts from the stock loadout; editable slots take any item that fits.

In `struct Slot`:

| Line | Code | Note |
|---|---|---|
| [19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L19) | `QString path;` | port names from the ship down: "hardpoint\_weapon\_class2\_nose/hardpoint\_class\_2" |
| [20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L20) | `const Item *item = nullptr;` | what's fitted; null when empty |
| [21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L21) | `std::vector<Slot> children;` | the fitted item's ports |

**[Lines 24–27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L24-L27)** · above `const Item *stockItem(const Catalog &catalog, const QStringList &shipTags, const Port *port,`

The item a stock entry puts in `port` (null: none; `port` may be null for a port the ship doesn't list). When the entry's class name and reference name different items, the one that holds the entry's child entries wins, then the one that fits the port, then the class name.

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L35)** · in `class Loadout`, above `Loadout(const Catalog &catalog, const Ship &ship);`

The ship as it comes. `catalog` must outlive the loadout.

**[Lines 43–44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L43-L44)** · in `class Loadout`, above `bool setItem(const QString &path, const QString &itemId);`

Fits `itemId` (empty: empties the slot) in an editable slot when it fits; the item's own ports get what it comes with.

**[Line 46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L46)** · in `class Loadout`, above `std::vector<const Item *> compatible(const QString &path) const;`

Every named item that fits the slot, best first (largest, then grade, then name).

**[Lines 49–50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L49-L50)** · in `class Loadout`, above `QList<QPair<QString, QString>> entries() const;`

Every editable slot's item (path, item id; "" for empty), parents first: what a saved loadout keeps. The rest comes with the ship.

**[Lines 52–53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L52-L53)** · in `class Loadout`, above `int apply(const QList<QPair<QString, QString>> &entries);`

Back from entries(), on the stock loadout; slots that no longer exist or items that no longer fit are skipped. Returns how many were skipped.

**[Line 55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L55)** · in `class Loadout`, above `QList<QPair<QString, QString>> changes() const;`

Slots whose item differs from the stock loadout's.

**[Line 58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L58)** · in `class Loadout`, above `template <class Visit> void forEach(Visit &&visit) const`

Every slot, depth first, with its depth.

**[Line 59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Loadout.h#L59)** · in `class Loadout`, on `template <class Visit> void forEach(Visit &&visit) const`

visit(const Slot &amp;, int depth)

## `Performance.cpp`

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.cpp#L32)** · above `QString groupOf(const std::vector<const Item *> &ancestors)`

Who fires a gun: the turret it sits in, if any.

**[Line 123](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.cpp#L123)** · in `consumers`, above `const auto give = [&](Consumer &c, int want) {`

Up to `want` pips, never below the consumer's minimum once on.

**[Line 134](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.cpp#L134)** · in `consumers`, above `std::vector<Consumer *> open;`

Explicit pips first, then the defaults in order.

**[Line 269](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.cpp#L269)** · in `computeTotals`, above `const QString category = categoryOf(*item);`

Powered components: their share of output and signature.

**[Line 292](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.cpp#L292)** · in `computeTotals`, above `t.em += weaponEm * t.weaponEfficiency;`

Weapons and power plants run in proportion to the power they get.

## `Performance.h`

**[Lines 11–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L11-L15)** · above `namespace core::loadout {`

What a loadout adds up to: damage, defense, power and cooling, flight and quantum travel, from the fitted items' records. Per-item figures are the game's; the totals that depend on how CIG combines them (power effects, signatures, travel time, time to kill) are this app's model of it, as noted on each.

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L18)** · above `struct Consumer`

A column on the power screen: the weapons pool, or one powered item.

In `struct Consumer`:

| Line | Code | Note |
|---|---|---|
| [21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L21) | `QString key;` | "weapons", or the item's slot path |
| [22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L22) | `QString label;` | the item's name; "" for the weapons pool |
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L23) | `QString category;` | "weapons", "flight", "shield", "quantum", "radar", "lifesupport", "cooler", "utility" |
| [24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L24) | `int min = 0;` | pips it needs to run at all (0 or from this to max) |
| [25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L25) | `int max = 0;` | pips at full power |
| [26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L26) | `int pips = 0;` | pips given |

In `struct PowerPlan`:

| Line | Code | Note |
|---|---|---|
| [31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L31) | `QHash<QString, int> pips;` | Consumer::key -> pips; the rest get the default |
| [32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L32) | `bool nav = false;` | NAV mode: weapons and shields off, the quantum drive on |

**[Lines 35–39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L35-L39)** · above `std::vector<Consumer> consumers(const Loadout &loadout, const PowerPlan &plan);`

The loadout's power consumers, pips from `plan`. The rest get the game's default split while the power plants have pips: coolers 1 pip each, shields and life support full, radar its minimum, the weapon pool and engines half (the quantum drive full in NAV mode); then weapons, engines, radar, coolers and utility fill up in that order.

**[Line 42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L42)** · above `double powerModifier(const Resources &resources, int pips);`

A component's share of its output at `pips` (its power ranges).

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L48)** · in `struct WeaponFit`, on `QString group;`

"pilot", "manned" (crewed turret), "remote", "pds"

**[Line 50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L50)** · in `struct WeaponFit`, on `Damage perShot;`

all pellets

**[Line 57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L57)** · in `struct Totals`, above `std::vector<WeaponFit> weapons;`

Damage: every fitted gun, by who fires it.

**[Line 67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L67)** · in `struct Totals`, on `double weaponEfficiency = 1;`

weapon pool pips / pool size: scales capacitor refill

**[Line 71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L71)** · in `struct Totals`, above `double shieldHp = 0, shieldRegen = 0;`

Defense.

**[Line 72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L72)** · in `struct Totals`, on `double shieldHp = 0, shieldRegen = 0;`

powered generators only

**[Line 74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L74)** · in `struct Totals`, on `Damage shieldResistance, shieldAbsorption;`

the best fitted generator's maximums

**[Line 81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L81)** · in `struct Totals`, above `double powerOutput = 0;`

Power, cooling, signatures (model).

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L87)** · in `struct Totals`, above `std::optional<FlightStats> flight;`

Flight.

In `struct Totals`:

| Line | Code | Note |
|---|---|---|
| [89](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L89) | `double mainThrust = 0, retroThrust = 0, maneuverThrust = 0, vtolThrust = 0;` | N |
| [90](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L90) | `double hullMass = 0, loadedMass = 0;` | kg |
| [91](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L91) | `double accelForward = 0;` | m/s², main thrusters |
| [92](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L92) | `double hydrogenFuel = 0, quantumFuel = 0;` | SCU |

**[Line 94](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L94)** · in `struct Totals`, above `std::optional<QuantumStats> quantum;`

Quantum travel.

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L96)** · in `struct Totals`, on `double quantumRange = 0;`

Gm on a full tank

**[Lines 101–103](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L101-L103)** · above `double quantumTravelTime(const QuantumStats &drive, double metres);`

Seconds of quantum travel over `metres`, spool not included (model: stage one acceleration to half the drive speed, stage two to full, braking the same way).

**[Lines 106–110](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L106-L110)** · above `struct Engagement`

Your sustained fire against a target ship (model): shields take the absorbed share less their resistance, the rest bleeds to the hull; the hull takes damage through its armor, and a hit doing less than the armor's deflection for its type glances off. Shield regeneration is left out, as under continuous fire.

In `struct Engagement`:

| Line | Code | Note |
|---|---|---|
| [113](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L113) | `double shieldTime = 0;` | s until the shields drop; 0 when they don't |
| [114](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L114) | `double killTime = 0;` | s until the vital hull is gone; 0 when never |
| [115](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/loadout/Performance.h#L115) | `int deflected = 0;` | guns whose every hit glances off the armor |
