# `src/core/missions`

The mission catalog behind the Missions tab: every mission and contract in the game, with its text, contractor, payout, rewards and the places it can send you. This is SCXtool's own feature, not a port. It reads the DataForge cache and the selected language's `base.ini`; the UI side is `app/MissionsController`, and `scxmissions dump` prints the same catalog for checking.

Source: [`src/core/missions`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/missions)

Notes: [the comments that used to be in these files](Notes-src-core-missions), each linked to the line it described.

## `Catalog.h` / `Catalog.cpp`

**`buildCatalog(sources, cancel)`** reads two kinds of record and produces a `Catalog`:

- **Mission broker entries** (`missionbroker/pu_missions`): the classic missions. A record marked `notForRelease` is skipped.
- **Contract generators** (`contracts/contractgenerator`): the newer system, where one generator holds many contracts (career contracts and list contracts). Each contract's properties are layered: the template's, then the generator's parameters, then the contract's own. Unreleased handlers and contracts are skipped here too.

Each becomes a **`Mission`**:

| Field | What it holds |
|---|---|
| `title`, `description` | Display text in the selected language, with runtime tokens filled in (below). `titleVariants` and `descriptionVariants` count the alternatives the game picks between at random. |
| `giver`, `category`, `difficulty` | The contractor (from the mission organizations), the mission type, and the difficulty |
| `payout` | `Fixed` (an amount, with a cap when bonuses can raise it), `Calculated` (the game works it out at run time) or `None`; plus currency and any buy-in paid up front |
| `reputation` | Per faction and track ("Covalex Shipping", "Courier"): the amount, and whether it's granted on success or on failure/abandon |
| `blueprints` | Contracts only: each blueprint pool's rank label, chance of awarding one, and the items it can award |
| `requiredRank` | The standing needed to take it, as "Rank (Track)" |
| `locations`, `systems` | The mission's location slots, each resolved to a set of possible places (see `Places`), and the star systems those are in |

**Tokens.** Mission text contains placeholders like `~mission(Location)` or `~mission(Contractor|Address)`. The builder fills a token whenever the record determines its value (the contractor's name, a fixed destination), and shows `[Location]` where the game picks at random when the mission is offered. Nested tokens are resolved with a depth limit.

The `Catalog` also holds every known place, the distinct sets of places missions use (`placeSets`, shared so identical searches aren't stored twice), and the category and system lists the filters offer. `hasPlaces` is false for caches from before the location data was cached.

**`filterMissions(catalog, filter)`** applies the Missions tab's filters: a search over the title, giver, category, description, places, blueprints and reputation factions; category; system; payout kind; "blueprints only"; and sorting by title or by payout.

The build can take a few seconds, so `MissionsController` runs it as a background job the first time the tab is shown, and `cancel` stops it.

## `Places.h` / `Places.cpp`

Resolving where a mission can send you.

**How the game does it.** DataForge doesn't name a mission's destination. It gives a **tag search**, such as "a ShippingHub in Stanton", which the game resolves at run time against the `MissionLocationTemplate` records: one per place, each tagged and named. Tags form a tree, and searching for a tag also finds places tagged with its descendants.

**The pieces.**

- **`TagTable`** loads the tag tree from the `raw/tags.tsv` file that extraction writes: names (not unique, so `findByName` returns several), parents, `lineage` (a tag and its ancestors) and `children`.
- **`LocText`** turns a localization reference (`@key` or `key`) into display text from `base.ini`, falling back to a case-insensitive match as the game does, and treating sentinel keys as empty.
- **`LocationSearch`** is a parsed tag search (`parseLocationSearch`): a list of conditions, each over one tag type (what a place **is**, what it **produces**, or what it **consumes**). A condition matches when any of its terms does, a term being "all of these tags and none of those". The search matches when all conditions do.
- **`PlaceIndex::build`** reads every enabled template under `missiondata/pu_locations` into a `Place` (name, address such as "... around Daymar", star system) and indexes each place's tags, with ancestors, per tag type. **`match(search)`** returns the matching places, one per distinct name and address.

**Places without a system.** About half the templates carry no star-system tag: the game knows where they are from the level layout, which DataForge doesn't contain. For those, the system, planet and moon are inferred from the record's name (`ugf_security_stanton4a_...` is on Stanton 4a), or else from the keys of its name strings (`mission_location_stanton_...`). Reused layouts that have neither stay unplaced, since they really are in many places at once.

`PlaceIndex` and `LocText` are also used by the loadout catalog.
