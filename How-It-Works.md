# How it works

The workflow is four steps. In Simple mode one button runs all of them; in Advanced mode each has its own control.

1. **Extract.** Smart Citizen++ opens `Data.p4k` for the channel you have selected and unpacks two things: the stock English `global.ini`, and the DataForge database, which it converts to XML. DataForge is where the game keeps its records for every ship, component, weapon, mission, commodity and blueprint. Everything comes from your own install, not from a download or community mirror, so after a patch you extract again and the data matches the build you are playing.
2. **Generate.** The enhancement generator reads those records and writes a set of enhancement INI files, one per category (ships, components, ship weapons, FPS weapons, missiles, mission rewards, commodities, journal, medical consumables). Lookups run in parallel across all CPU cores.
3. **Merge.** The string table is built in layers: the stock strings, then a community translation if you picked another language, then the generated enhancements, then your own edits from `user.ini`. Each row shows where its current value came from.
4. **Apply.** The merged result is written to `StarCitizen\<channel>\data\Localization\<language>\global.ini`. The existing file is backed up first, the written file is validated, and the backup is restored automatically if validation fails. `g_language` is set in `user.cfg` so the game loads the right file, and a short line is added under the version label on the main menu so you can confirm the pack is active.

The generated text matches the original Python Smart Citizen byte for byte. A parity test suite in `tests/parity` checks this.
