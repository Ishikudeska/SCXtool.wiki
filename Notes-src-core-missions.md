# Notes: `src/core/missions`

The comments that used to sit in the source files of `src/core/missions`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/missions`](Code-src-core-missions).

## `Catalog.cpp`

**[Line 25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L25)** · above `const QRegularExpression &tokenPattern()`

\~mission(Token) and \~mission(Token|Modifier).

**[Lines 37–38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L37-L38)** · above `struct TokenValue`

What a token stands for: localization references the game picks one of, a location search, the organizations it can be, or a random NPC name.

**[Line 43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L43)** · in `struct TokenValue`, on `QStringList organizations;`

by name

In `struct Organization`:

| Line | Code | Note |
|---|---|---|
| [49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L49) | `QHash<QString, QString> strings;` | by tag name: "Name" -> "@key" |
| [50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L50) | `QSet<QString> tags;` | with their ancestors |

**[Line 53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L53)** · above `struct Tokens`

What one mission's properties and string params define.

In `struct Tokens`:

| Line | Code | Note |
|---|---|---|
| [56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L56) | `QHash<QString, TokenValue> values;` | lower-cased token -> value |
| [57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L57) | `std::vector<LocationSlot> locations;` | in definition order |
| [58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L58) | `QString missionType;` | a contract's missionTypeOverride |

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L61)** · above `QString tidy(QString text)`

CIG pads some texts with runs of blank lines; keep one between paragraphs.

**[Line 68](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L68)** · above `bool hasText(const QString &text)`

Whether `text` says anything beside unfilled \[Tokens\].

**[Line 81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L81)** · above `QString folderLabel(const QString &folder)`

"delivery" -> "Delivery", "pu\_mercenary" -> "Pu mercenary".

In `class Builder`:

| Line | Code | Note |
|---|---|---|
| [118](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L118) | `QStringList systems_;` | known system names, for name hints |
| [119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L119) | `QHash<QString, int> placeSetByKey_;` | LocationSearch::key() -> placeSets index |
| [120](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L120) | `QHash<QString, QString> typeNames_;` | MissionType \_\_ref -> display name |
| [121](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L121) | `QHash<QString, XmlDoc> templates_;` | contract template \_\_ref -> record |
| [122](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L122) | `QHash<QString, Organization> organizations_;` | MissionOrganization \_\_ref -> |
| [123](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L123) | `QStringList organizationOrder_;` | their refs, by name |
| [124](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L124) | `QHash<QString, qint64> reputation_;` | reputation reward \_\_ref -> amount |
| [125](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L125) | `QHash<QString, QString> factions_;` | FactionReputation \_\_ref -> name |
| [126](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L126) | `QHash<QString, QString> scopes_;` | SReputationScopeParams \_\_ref -> track name |

**[Line 181](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L181)** · in `Builder::Builder`, above `reputation_ = enh::buildReputationLookup(store);`

Reputation: amounts by reward, and the names of factions, tracks and ranks.

**[Line 200](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L200)** · in `Builder::Builder`, on `if (it.value() == enh::humanizeKey(it.key()))`

no display name: no use showing a GUID

**[Lines 204–206](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L204-L206)** · in `Builder::Builder`, above `QHash<QString, QString> itemFiles;`

Blueprint pools, with each blueprint's item named from the item record its file name matches ("bp\_craft\_&lt;item>"). The generator reads all \~24k item records for those names; the blueprints need \~1.6k of them.

**[Line 207](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L207)** · in `Builder::Builder`, on `QHash<QString, QString> itemFiles;`

lower-cased file stem -> path

**[Line 211](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L211)** · in `Builder::Builder`, on `QHash<QString, QString> itemNames;`

lower-cased item stem -> display name

**[Line 251](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L251)** · above `void Builder::addBlueprints(Mission &m, Node contract)`

A contract's blueprint pools, merged where they share a rank and chance.

**[Line 277](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L277)** · above `QString Builder::rankName(const QString &standing) const`

"Rank (Track)" for a standing, "" when unknown.

**[Line 308](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L308)** · in `Builder::applyProperty`, above `Node location;`

A location, or (for a token) a combined value wrapping one.

**[Line 331](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L331)** · in `Builder::applyProperty`, on `slot.token = existing->token;`

an override keeps the slot's token

**[Lines 340–342](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L340-L342)** · in `Builder::applyProperty`, above `if (type == "MissionPropertyValue_StringHash") {`

Each kind of value is kept beside the others: a contract can give its contractor as both a string and an organization, and either can lack text.

**[Line 353](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L353)** · in `Builder::applyProperty`, above `QSet<QString> named;`

Named outright, or found by their tags.

**[Line 370](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L370)** · above `void Builder::applyParams(Tokens &t, Node params)`

A contract generator's contractParams or a contract's paramOverrides.

**[Line 394](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L394)** · in `Builder::render`, on `if (depth > 4)`

tokens that refer to each other

**[Line 418](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L418)** · in `Builder::tokenText`, above `if ((modifier.isEmpty() || modifier.compare(nameKind, Qt::CaseInsensitive) == 0) &&`

Who it can be: every name, when the game picks among several.

**[Line 430](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L430)** · in `Builder::tokenText`, above `for (const QString &kind : {modifier.isEmpty() ? nameKind : modifier, nameKind})`

Otherwise the first one's string the modifier names, else its name.

**[Line 450](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L450)** · above `int Builder::variants(const QString &text, const Tokens &t) const`

How many texts the game picks from when `text` is one token.

**[Lines 476–477](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L476-L477)** · in `Builder::finish`, above `for (const LocationSlot &slot : t.locations) {`

Slots with one search are one place to go, unless they name different tokens (pickup and drop-off can share a search).

**[Lines 546–547](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L546-L547)** · in `Builder::addBrokerEntry`, above `const std::vector<Node> outcomes =`

The first outcome's reputation is for success; the others (failure, abandoning) are mostly losses.

**[Line 580](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L580)** · in `Builder::addContractGenerator`, above `Tokens t;`

Template, then the generator's params, then the contract's own.

**[Line 612](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L612)** · in `Builder::addContractGenerator`, on `continue;`

nothing the game could list

**[Line 640](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L640)** · in `Builder::addContractGenerator`, above `for (const Node legacy : findAll(contract, ".//ContractResult_LegacyReputation")) {`

Reputation flagged for the first outcome is for success.

**[Line 654](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L654)** · in `Builder::addContractGenerator`, on `it != reputation_.cend())`

no outcome flagged: by its sign

**[Line 692](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L692)** · in `buildCatalog`, above `const auto each = [&](const QString &dir, void (Builder::*add)(const QString &)) {`

A record the readers trip over is left out, not the whole catalog.

**[Line 758](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L758)** · in `filterMissions`, above `const auto sortTitle = [](const QString &title) {`

Titles by their first word, past any leading quote or bracket.

**[Line 774](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.cpp#L774)** · in `filterMissions`, above `const auto byPayout = [&catalog, &byTitle](bool highFirst) {`

Fixed payouts by amount, then calculated ones, then none.

## `Catalog.h`

**[Lines 12–16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L12-L16)** · above `namespace core::missions {`

The mission catalog: every released mission broker entry and contract with its text, mission giver, payout, reputation and blueprint rewards and the places it can send you, read from the DataForge cache. Text is in the language of the base.ini it is given; runtime tokens (\~mission(Location)) are filled where the record decides them and shown as \[Location\] where the game picks at random.

In `struct Payout`:

| Line | Code | Note |
|---|---|---|
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L23) | `qint64 amount = 0;` | Fixed: the reward |
| [24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L24) | `qint64 max = 0;` | Fixed: the cap when bonuses raise it; 0 when none |
| [25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L25) | `QString currency;` | the record's currencyType ("UEC") |
| [26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L26) | `qint64 buyIn = 0;` | paid up front to take the mission |

In `struct ReputationReward`:

| Line | Code | Note |
|---|---|---|
| [31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L31) | `QString faction;` | "Covalex Shipping"; may be empty |
| [32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L32) | `QString scope;` | the reputation track ("Courier", "Standing"); may be empty |
| [33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L33) | `qint64 amount = 0;` | negative for a loss |
| [34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L34) | `bool success = true;` | granted on success, else when the mission fails or is abandoned |

In `struct BlueprintReward`:

| Line | Code | Note |
|---|---|---|
| [40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L40) | `QString label;` | the pool's rank label; may be empty |
| [41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L41) | `double chance = 1;` | of being awarded one, 0 to 1 |
| [42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L42) | `QStringList items;` | the blueprints the pool can award |

In `struct LocationSlot`:

| Line | Code | Note |
|---|---|---|
| [47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L47) | `QString variable;` | the mission variable ("PickupLocation") |
| [48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L48) | `QString token;` | the text token it fills ("Location"); may be empty |
| [49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L49) | `int placeSet = -1;` | index into Catalog::placeSets |
| [50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L50) | `QStringList searchTags;` | the search's tag names, for a search nothing matched |

In `struct Mission`:

| Line | Code | Note |
|---|---|---|
| [55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L55) | `QString id;` | the record's or contract's name |
| [56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L56) | `QString file;` | the record's path under records/ |
| [57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L57) | `bool contract = false;` | from a contract generator, else a mission broker entry |

In `struct Mission`:

| Line | Code | Note |
|---|---|---|
| [59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L59) | `int titleVariants = 1, descriptionVariants = 1;` | the game picks one at random |
| [60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L60) | `QStringList systems;` | where its places are, sorted |

In `struct Mission`:

| Line | Code | Note |
|---|---|---|
| [63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L63) | `std::vector<BlueprintReward> blueprints;` | contracts only |
| [64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L64) | `QString requiredRank;` | the standing it needs: "Rank (Track)"; may be empty |

In `struct Catalog`:

| Line | Code | Note |
|---|---|---|
| [72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L72) | `std::vector<std::vector<int>> placeSets;` | indexes into places, sorted by name |
| [73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L73) | `QStringList categories, systems;` | facet values, sorted |
| [74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L74) | `bool hasPlaces = false;` | the cache has the location templates (newer caches only) |

In `struct CatalogSources`:

| Line | Code | Note |
|---|---|---|
| [79](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L79) | `QString recordsDir;` | dataForgeRecordsDir() |
| [80](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L80) | `QString tagTable;` | dataForgeTagTablePath() |
| [81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L81) | `const IniMap *loc = nullptr;` | the display language's base.ini |

**[Lines 90–91](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L90-L91)** · in `struct Filter`, above `QString search;`

In the title, giver, category, description, a place, a blueprint or a reputation faction; any case.

In `struct Filter`:

| Line | Code | Note |
|---|---|---|
| [93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L93) | `QString category;` | empty for any |
| [94](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L94) | `QString system;` | empty for any |

**[Line 100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Catalog.h#L100)** · above `std::vector<int> filterMissions(const Catalog &catalog, const Filter &filter);`

Indexes into catalog.missions that pass `filter`, in display order.

## `Places.cpp`

Sections: tags · localization · searches · places

### localization

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L96)** · in `LocText::operator`, above `static const QRegularExpression slashed(QStringLiteral(R"(^<\s*/.*/\s*>$)"));`

CIG's placeholders, "&lt;= PLACEHOLDER =>" and "&lt; / NOT AVAILABLE / >".

### searches

**[Line 131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L131)** · above `QStringList refsAt(Node node, const char *path)`

Tag references under `node` at `path`, without null GUIDs.

### places

In `PlaceIndex::build`:

| Line | Code | Note |
|---|---|---|
| [192](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L192) | `std::array<QSet<QString>, kTagTypes> tags;` | by TagType |
| [193](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L193) | `QString stem;` | the record's file name, without .xml |
| [194](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L194) | `QStringList strings;` | its name strings' keys |

**[Lines 236–237](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L236-L237)** · in `PlaceIndex::build`, above `QHash<QString, int> systemRoots;`

Star systems are the children of a "System" tag; the tree has more than one, so take the one the templates use most.

**[Line 248](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L248)** · in `PlaceIndex::build`, above `QHash<QString, QString> locationTags;`

That subtree's tags by lower-cased name ("stanton4a"), shallowest first.

**[Line 295](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L295)** · in `PlaceIndex::build`, above `const auto sortName = [](const QString &name) {`

By name, ignoring leading quotes and the like ("Buckets" sorts under B).

**[Line 335](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.cpp#L335)** · in `PlaceIndex::match`, above `const std::vector<int> *candidates = nullptr;`

Walk the rarest positive tag's places; every place without one.

## `Places.h`

**[Lines 16–26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L16-L26)** · above `namespace core::missions {`

Where missions can send you. DataForge gives a mission's location as a tag search ("a ShippingHub in Stanton"), which the game resolves against the MissionLocationTemplate records: one per place, each tagged and named. Tags form a tree, and a search for a tag also finds its descendants.

About half the templates carry no star system tags: the game knows where they are from the level layout, which DataForge does not hold. For those, the system, planet and moon come from the record's name ("ugf\_security\_stanton4a\_..." is on Stanton 4a), else from its name strings' keys ("mission\_location\_stanton\_..."); reused layouts with neither stay unplaced, as they are in many places at once.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L29)** · above `class TagTable`

The tag tree, from the table extractDataForge writes (raw/tags.tsv).

**[Line 33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L33)** · in `class TagTable`, on `static TagTable load(const QString &path);`

empty when missing

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L39)** · in `class TagTable`, above `QStringList findByName(const QString &name) const;`

Every tag with this name, in table order: names are not unique.

**[Line 41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L41)** · in `class TagTable`, above `QStringList lineage(const QString &guid) const;`

`guid` and its ancestors, nearest first.

**[Lines 55–57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L55-L57)** · above `class LocText`

Display text for a localization reference ("@key" or "key"): "" for a sentinel or a missing key. Falls back to a case-insensitive match, as the game does.

In `struct Place`:

| Line | Code | Note |
|---|---|---|
| [71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L71) | `QString id;` | the template's \_\_ref |
| [72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L72) | `QString name;` | its "Name" string, else its address, else the record name |
| [73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L73) | `QString address;` | its "Address" string ("... around Daymar"); may be empty |
| [74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L74) | `QString system;` | the star system's tag name ("Stanton"); may be empty |

**[Lines 77–80](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L77-L80)** · above `enum class TagType { General, Produces, Consumes };`

A TagSearch condition matches a place when any of its terms does: all of the term's positive tags and none of its negative ones, among the place's tags of the condition's type (what it is, produces or consumes). A search matches when all of its conditions do.

In `struct LocationSearch`:

| Line | Code | Note |
|---|---|---|
| [96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L96) | `QString key() const;` | equal searches, equal keys |
| [97](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L97) | `QStringList positiveTags() const;` | of the General conditions |

**[Lines 99–100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L99-L100)** · above `LocationSearch parseLocationSearch(enh::Node value);`

The TagSearch conditions of a MissionPropertyValue\_Location (or of any value with matchConditions).

**[Line 102](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L102)** · above `bool matchesGeneral(const LocationSearch &search, const QSet<QString> &tags);`

Whether `tags` (with their ancestors) pass the search's General conditions.

**[Line 108](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L108)** · in `class PlaceIndex`, above `static PlaceIndex build(const enh::RecordStore &store, const TagTable &tags, const LocText &loc);`

Every enabled template under missiondata/pu\_locations.

**[Line 112](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L112)** · in `class PlaceIndex`, above `const std::vector<Place> &places() const { return places_; }`

Sorted by name, then address.

**[Line 114](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L114)** · in `class PlaceIndex`, above `std::vector<int> match(const LocationSearch &search) const;`

The matching places, in places() order, one per name and address.

**[Line 116](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L116)** · in `class PlaceIndex`, on `QStringList systems() const;`

sorted

**[Lines 121–122](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/missions/Places.h#L121-L122)** · in `class PlaceIndex`, above `std::array<std::vector<QSet<QString>>, kTagTypes> tags_;`

Per TagType: per place, its tags and their ancestors; tag -> places with it, ascending.
