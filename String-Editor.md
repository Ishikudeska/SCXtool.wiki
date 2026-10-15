# String Editor

The Advanced mode table lists every localization string in the game:

- **Columns** for the stock value, the current value (stock plus any imported layers), your custom value, and a status of Modified, Enhanced, Unmodified or New.
- **Search and filters** by key or text, category (Ships, Ship Items, Missions, Gear, Commodities, Journal, Other) and status, with toggles for hiding unmodified rows, showing only ship names, or showing only favorites. Each column header also has its own filter box.
- **Preview pane** that renders the game's formatting tokens (line breaks, underlined headings, highlighted values, mission placeholders) so you can check a long description before applying it.
- **Edits are saved automatically** to `user.ini`, kept separately for each channel (LIVE, PTU, EPTU, HOTFIX, TECH-PREVIEW). They survive game patches and are reapplied on top of fresh stock strings.
- **Import INI** merges another INI file into your edits, with a per-key choice to keep yours, use the imported value, append, prepend or write a custom value.
- **Export loc-pack** bundles the applied `global.ini` into a zip that anyone can drop into their game folder without installing Smart Citizen++.
