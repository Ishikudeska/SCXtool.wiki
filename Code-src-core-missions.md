# `src/core/missions`

Notes moved out of the source files in `src/core/missions`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Catalog.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp)

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L25)** · `const QRegularExpression &tokenPattern()`

> ~mission(Token) and ~mission(Token|Modifier).

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L37-L38)** · `struct TokenValue`

> What a token stands for: localization references the game picks one of,
> a location search, the organizations it can be, or a random NPC name.

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L43)** · `QStringList organizations; // by name`

> by name

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L49)** · `QHash<QString, QString> strings; // by tag name: "Name" -> "@key"`

> by tag name: "Name" -&gt; "@key"

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L50)** · `QSet<QString> tags;              // with their ancestors`

> with their ancestors

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L53)** · `struct Tokens`

> What one mission's properties and string params define.

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L56)** · `QHash<QString, TokenValue> values;   // lower-cased token -> value`

> lower-cased token -&gt; value

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L57)** · `std::vector<LocationSlot> locations; // in definition order`

> in definition order

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L58)** · `QString missionType;                 // a contract's missionTypeOverride`

> a contract's missionTypeOverride

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L61)** · `QString tidy(QString text)`

> CIG pads some texts with runs of blank lines; keep one between paragraphs.

**[Line 68](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L68)** · `bool hasText(const QString &text)`

> Whether `text` says anything beside unfilled [Tokens].

**[Line 81](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L81)** · `QString folderLabel(const QString &folder)`

> "delivery" -&gt; "Delivery", "pu_mercenary" -&gt; "Pu mercenary".

**[Line 118](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L118)** · `QStringList systems_;                        // known system names, for name hints`

> known system names, for name hints

**[Line 119](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L119)** · `QHash<QString, int> placeSetByKey_;          // LocationSearch::key() -> placeSets index`

> LocationSearch::key() -&gt; placeSets index

**[Line 120](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L120)** · `QHash<QString, QString> typeNames_;          // MissionType __ref -> display name`

> MissionType __ref -&gt; display name

**[Line 121](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L121)** · `QHash<QString, XmlDoc> templates_;           // contract template __ref -> record`

> contract template __ref -&gt; record

**[Line 122](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L122)** · `QHash<QString, Organization> organizations_; // MissionOrganization __ref ->`

> MissionOrganization __ref -&gt;

**[Line 123](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L123)** · `QStringList organizationOrder_;              // their refs, by name`

> their refs, by name

**[Line 124](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L124)** · `QHash<QString, qint64> reputation_;          // reputation reward __ref -> amount`

> reputation reward __ref -&gt; amount

**[Line 125](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L125)** · `QHash<QString, QString> factions_;           // FactionReputation __ref -> name`

> FactionReputation __ref -&gt; name

**[Line 126](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L126)** · `QHash<QString, QString> scopes_;             // SReputationScopeParams __ref -> track name`

> SReputationScopeParams __ref -&gt; track name

**[Line 181](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L181)** · `reputation_ = enh::buildReputationLookup(store);`

> Reputation: amounts by reward, and the names of factions, tracks and ranks.

**[Line 200](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L200)** · `if (it.value() == enh::humanizeKey(it.key())) // no display name: no use showing a GUID`

> no display name: no use showing a GUID

**[Line 204](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L204-L206)** · `QHash<QString, QString> itemFiles; // lower-cased file stem -> path`

> Blueprint pools, with each blueprint's item named from the item record
> its file name matches ("bp_craft_&lt;item&gt;"). The generator reads all
> ~24k item records for those names; the blueprints need ~1.6k of them.

**[Line 207](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L207)** · `QHash<QString, QString> itemFiles; // lower-cased file stem -> path`

> lower-cased file stem -&gt; path

**[Line 211](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L211)** · `QHash<QString, QString> itemNames; // lower-cased item stem -> display name`

> lower-cased item stem -&gt; display name

**[Line 251](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L251)** · `void Builder::addBlueprints(Mission &m, Node contract)`

> A contract's blueprint pools, merged where they share a rank and chance.

**[Line 277](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L277)** · `QString Builder::rankName(const QString &standing) const`

> "Rank (Track)" for a standing, "" when unknown.

**[Line 308](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L308)** · `Node location;`

> A location, or (for a token) a combined value wrapping one.

**[Line 331](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L331)** · `slot.token = existing->token; // an override keeps the slot's token`

> an override keeps the slot's token

**[Line 340](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L340-L342)** · `if (type == "MissionPropertyValue_StringHash") {`

> Each kind of value is kept beside the others: a contract can give its
> contractor as both a string and an organization, and either can lack
> text.

**[Line 353](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L353)** · `QSet<QString> named;`

> Named outright, or found by their tags.

**[Line 370](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L370)** · `void Builder::applyParams(Tokens &t, Node params)`

> A contract generator's contractParams or a contract's paramOverrides.

**[Line 394](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L394)** · `if (depth > 4) // tokens that refer to each other`

> tokens that refer to each other

**[Line 418](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L418)** · `if ((modifier.isEmpty() || modifier.compare(nameKind, Qt::CaseInsensitive) == 0) &&`

> Who it can be: every name, when the game picks among several.

**[Line 430](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L430)** · `for (const QString &kind : {modifier.isEmpty() ? nameKind : modifier, nameKind})`

> Otherwise the first one's string the modifier names, else its name.

**[Line 450](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L450)** · `int Builder::variants(const QString &text, const Tokens &t) const`

> How many texts the game picks from when `text` is one token.

**[Line 476](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L476-L477)** · `for (const LocationSlot &slot : t.locations) {`

> Slots with one search are one place to go, unless they name different
> tokens (pickup and drop-off can share a search).

**[Line 546](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L546-L547)** · `const std::vector<Node> outcomes =`

> The first outcome's reputation is for success; the others (failure,
> abandoning) are mostly losses.

**[Line 580](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L580)** · `Tokens t;`

> Template, then the generator's params, then the contract's own.

**[Line 612](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L612)** · `continue; // nothing the game could list`

> nothing the game could list

**[Line 640](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L640)** · `for (const Node legacy : findAll(contract, ".//ContractResult_LegacyReputation")) {`

> Reputation flagged for the first outcome is for success.

**[Line 654](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L654)** · `it != reputation_.cend()) // no outcome flagged: by its sign`

> no outcome flagged: by its sign

**[Line 692](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L692)** · `const auto each = [&](const QString &dir, void (Builder::*add)(const QString &)) {`

> A record the readers trip over is left out, not the whole catalog.

**[Line 758](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L758)** · `const auto sortTitle = [](const QString &title) {`

> Titles by their first word, past any leading quote or bracket.

**[Line 774](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.cpp#L774)** · `const auto byPayout = [&catalog, &byTitle](bool highFirst) {`

> Fixed payouts by amount, then calculated ones, then none.

## [`Catalog.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L12-L16)** · `namespace core::missions {`

> The mission catalog: every released mission broker entry and contract with
> its text, mission giver, payout, reputation and blueprint rewards and the
> places it can send you, read from the DataForge cache. Text is in the language of the base.ini it is given;
> runtime tokens (~mission(Location)) are filled where the record decides
> them and shown as [Location] where the game picks at random.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L23)** · `qint64 amount = 0; // Fixed: the reward`

> Fixed: the reward

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L24)** · `qint64 max = 0;    // Fixed: the cap when bonuses raise it; 0 when none`

> Fixed: the cap when bonuses raise it; 0 when none

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L25)** · `QString currency;  // the record's currencyType ("UEC")`

> the record's currencyType ("UEC")

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L26)** · `qint64 buyIn = 0;  // paid up front to take the mission`

> paid up front to take the mission

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L31)** · `QString faction;     // "Covalex Shipping"; may be empty`

> "Covalex Shipping"; may be empty

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L32)** · `QString scope;       // the reputation track ("Courier", "Standing"); may be empty`

> the reputation track ("Courier", "Standing"); may be empty

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L33)** · `qint64 amount = 0;   // negative for a loss`

> negative for a loss

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L34)** · `bool success = true; // granted on success, else when the mission fails or is abandoned`

> granted on success, else when the mission fails or is abandoned

**[Line 40](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L40)** · `QString label;     // the pool's rank label; may be empty`

> the pool's rank label; may be empty

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L41)** · `double chance = 1; // of being awarded one, 0 to 1`

> of being awarded one, 0 to 1

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L42)** · `QStringList items; // the blueprints the pool can award`

> the blueprints the pool can award

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L47)** · `QString variable;       // the mission variable ("PickupLocation")`

> the mission variable ("PickupLocation")

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L48)** · `QString token;          // the text token it fills ("Location"); may be empty`

> the text token it fills ("Location"); may be empty

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L49)** · `int placeSet = -1;      // index into Catalog::placeSets`

> index into Catalog::placeSets

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L50)** · `QStringList searchTags; // the search's tag names, for a search nothing matched`

> the search's tag names, for a search nothing matched

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L55)** · `QString id;            // the record's or contract's name`

> the record's or contract's name

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L56)** · `QString file;          // the record's path under records/`

> the record's path under records/

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L57)** · `bool contract = false; // from a contract generator, else a mission broker entry`

> from a contract generator, else a mission broker entry

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L59)** · `int titleVariants = 1, descriptionVariants = 1; // the game picks one at random`

> the game picks one at random

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L60)** · `QStringList systems;                            // where its places are, sorted`

> where its places are, sorted

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L63)** · `std::vector<BlueprintReward> blueprints; // contracts only`

> contracts only

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L64)** · `QString requiredRank;                    // the standing it needs: "Rank (Track)"; may be empty`

> the standing it needs: "Rank (Track)"; may be empty

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L72)** · `std::vector<std::vector<int>> placeSets; // indexes into places, sorted by name`

> indexes into places, sorted by name

**[Line 73](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L73)** · `QStringList categories, systems;         // facet values, sorted`

> facet values, sorted

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L74)** · `bool hasPlaces = false;                  // the cache has the location templates (newer caches only)`

> the cache has the location templates (newer caches only)

**[Line 79](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L79)** · `QString recordsDir;          // dataForgeRecordsDir()`

> dataForgeRecordsDir()

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L80)** · `QString tagTable;            // dataForgeTagTablePath()`

> dataForgeTagTablePath()

**[Line 81](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L81)** · `const IniMap *loc = nullptr; // the display language's base.ini`

> the display language's base.ini

**[Line 90](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L90-L91)** · `QString search;`

> In the title, giver, category, description, a place, a blueprint or a
> reputation faction; any case.

**[Line 93](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L93)** · `QString category; // empty for any`

> empty for any

**[Line 94](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L94)** · `QString system;   // empty for any`

> empty for any

**[Line 100](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Catalog.h#L100)** · `std::vector<int> filterMissions(const Catalog &catalog, const Filter &filter);`

> Indexes into catalog.missions that pass `filter`, in display order.

## [`Places.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp)

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L19)** · `TagTable TagTable::load(const QString &path)`

> ── tags ───────────────────────────────────────────────────────────────

**[Line 77](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L77)** · `LocText::LocText(const IniMap &loc) : loc_(loc)`

> ── localization ───────────────────────────────────────────────────────

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L96)** · `static const QRegularExpression slashed(QStringLiteral(R"(^<\s*/.*/\s*>$)"));`

> CIG's placeholders, "&lt;= PLACEHOLDER =&gt;" and "&lt; / NOT AVAILABLE / &gt;".

**[Line 103](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L103)** · `QString LocationSearch::key() const`

> ── searches ───────────────────────────────────────────────────────────

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L131)** · `QStringList refsAt(Node node, const char *path)`

> Tag references under `node` at `path`, without null GUIDs.

**[Line 180](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L180)** · `PlaceIndex PlaceIndex::build(const enh::RecordStore &store, const TagTable &tags, const LocText &loc)`

> ── places ─────────────────────────────────────────────────────────────

**[Line 192](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L192)** · `std::array<QSet<QString>, kTagTypes> tags; // by TagType`

> by TagType

**[Line 193](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L193)** · `QString stem;                              // the record's file name, without .xml`

> the record's file name, without .xml

**[Line 194](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L194)** · `QStringList strings;                       // its name strings' keys`

> its name strings' keys

**[Line 236](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L236-L237)** · `QHash<QString, int> systemRoots;`

> Star systems are the children of a "System" tag; the tree has more than
> one, so take the one the templates use most.

**[Line 248](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L248)** · `QHash<QString, QString> locationTags;`

> That subtree's tags by lower-cased name ("stanton4a"), shallowest first.

**[Line 295](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L295)** · `const auto sortName = [](const QString &name) {`

> By name, ignoring leading quotes and the like ("Buckets" sorts under B).

**[Line 335](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.cpp#L335)** · `const std::vector<int> *candidates = nullptr;`

> Walk the rarest positive tag's places; every place without one.

## [`Places.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h)

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L16-L26)** · `namespace core::missions {`

> Where missions can send you. DataForge gives a mission's location as a tag
> search ("a ShippingHub in Stanton"), which the game resolves against the
> MissionLocationTemplate records: one per place, each tagged and named.
> Tags form a tree, and a search for a tag also finds its descendants.
>
> About half the templates carry no star system tags: the game knows where
> they are from the level layout, which DataForge does not hold. For those,
> the system, planet and moon come from the record's name
> ("ugf_security_stanton4a_..." is on Stanton 4a), else from its name
> strings' keys ("mission_location_stanton_..."); reused layouts with
> neither stay unplaced, as they are in many places at once.

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L29)** · `class TagTable`

> The tag tree, from the table extractDataForge writes (raw/tags.tsv).

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L33)** · `static TagTable load(const QString &path); // empty when missing`

> empty when missing

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L39)** · `QStringList findByName(const QString &name) const;`

> Every tag with this name, in table order: names are not unique.

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L41)** · `QStringList lineage(const QString &guid) const;`

> `guid` and its ancestors, nearest first.

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L55-L57)** · `class LocText`

> Display text for a localization reference ("@key" or "key"): "" for a
> sentinel or a missing key. Falls back to a case-insensitive match, as the
> game does.

**[Line 71](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L71)** · `QString id;      // the template's __ref`

> the template's __ref

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L72)** · `QString name;    // its "Name" string, else its address, else the record name`

> its "Name" string, else its address, else the record name

**[Line 73](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L73)** · `QString address; // its "Address" string ("... around Daymar"); may be empty`

> its "Address" string ("... around Daymar"); may be empty

**[Line 74](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L74)** · `QString system;  // the star system's tag name ("Stanton"); may be empty`

> the star system's tag name ("Stanton"); may be empty

**[Line 77](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L77-L80)** · `enum class TagType { General, Produces, Consumes };`

> A TagSearch condition matches a place when any of its terms does: all of
> the term's positive tags and none of its negative ones, among the place's
> tags of the condition's type (what it is, produces or consumes). A search
> matches when all of its conditions do.

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L96)** · `QString key() const;              // equal searches, equal keys`

> equal searches, equal keys

**[Line 97](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L97)** · `QStringList positiveTags() const; // of the General conditions`

> of the General conditions

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L99-L100)** · `LocationSearch parseLocationSearch(enh::Node value);`

> The TagSearch conditions of a MissionPropertyValue_Location (or of any
> value with matchConditions).

**[Line 102](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L102)** · `bool matchesGeneral(const LocationSearch &search, const QSet<QString> &tags);`

> Whether `tags` (with their ancestors) pass the search's General conditions.

**[Line 108](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L108)** · `static PlaceIndex build(const enh::RecordStore &store, const TagTable &tags, const LocText &loc);`

> Every enabled template under missiondata/pu_locations.

**[Line 112](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L112)** · `const std::vector<Place> &places() const { return places_; }`

> Sorted by name, then address.

**[Line 114](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L114)** · `std::vector<int> match(const LocationSearch &search) const;`

> The matching places, in places() order, one per name and address.

**[Line 116](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L116)** · `QStringList systems() const; // sorted`

> sorted

**[Line 121](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/missions/Places.h#L121-L122)** · `std::array<std::vector<QSet<QString>>, kTagTypes> tags_;`

> Per TagType: per place, its tags and their ancestors; tag -&gt; places
> with it, ascending.
