# `tests/core`

Unit tests for `src/core`, label `unit core`. Many are ports of Smart Citizen's own Python tests, so the same cases that guarded the original guard the port; each file's header names the Python tests it ports. Tests needing files write them to a `QTemporaryDir`, including small fake DataForge caches and Star Citizen folders.

Source: [`tests/core`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/tests/core)

Notes: [the comments that used to be in these files](Notes-tests-core), each linked to the line it described.

| File | Covers | Ports |
|---|---|---|
| `tst_text.cpp` | INI parsing, the UTF-8 / Windows-1252 decoding decision (#251), whitespace-preserving `user.ini` values | `test_ini_encoding_fallback.py`, parts of `test_core.py`, `test_favorite_prefix_whitespace.py` |
| `tst_merge.cpp` | Merging sources in order, key-variant syncing, status and category classification, loading sources into entries | `test_ini_merger.py`, `test_status_classification.py`, category cases from `test_core.py` |
| `tst_apply.cpp` | Rendering and validating `global.ini`, game-file backups and rotation, main-menu and Journal stamps (including old forms and the former app name), `user.cfg`, and the whole apply against a fake Star Citizen folder, rollback included | `test_ini_merger.py`, `test_frontend_version_stamp.py`, `test_applied_file_validator.py`, `test_user_cfg.py` |
| `tst_userini.cpp` | `user.ini` snapshots, reset, the autosave guard, data-folder migration, whitespace in the favourite prefix | `test_user_ini_backups.py`, `test_user_ini_reset.py`, `test_user_ini_autosave_guard.py`, `test_user_data_dir_migration.py` |
| `tst_settings.cpp` | Settings defaults and round trips, the path layout and overrides (including `%VAR%` expansion), install discovery and picking the live install | `test_language_paths.py`, `test_cache_dir.py`, `test_sc_install_root.py`, `test_sc_install_scan_picks_live.py` |
| `tst_stringtable.cpp` | Ship sort order and favourites, filtering, the stranded-favourite case, OneDrive detection | `test_ship_sort_prefix.py`, `test_entry_filter.py`, `test_favorite_toggle_stranded.py`, `test_onedrive.py` |
| `tst_tags.cpp` | The Tag Builder against values recorded from `tag_builder.py` (`fixtures/tag_builder.json`), and the settings-load migrations | `gen_tag_fixtures.py` |
| `tst_generator.cpp` | The generator's helper functions: every call Smart Citizen's generator tests made, recorded in `fixtures/generator_calls.json`, is replayed and must return the same value. Whole-file output is checked by the parity test. | Smart Citizen's generator tests |
| `tst_pipeline.cpp` | Extracting `base.ini` and the DataForge cache from a built archive, freshness checks, and the data patcher | `test_dataforge_patcher.py`, `test_pak_extraction.py` |
| `tst_blueprints.cpp` | The log scanner, owned-item name matching, metadata, export and import, foreign-editor names, which channels to scan; and a replay over the Kraken `global.ini` (`fixtures/blueprints.json`) | `test_blueprint_log_scanner.py`, `test_owned_items.py`, `test_blueprint_meta.py`, `test_blueprint_export.py`, `test_foreign_editor_blueprint_names.py`, `test_blueprint_scan_channels.py` |
| `tst_missions.cpp` | The mission catalog over a small cache written by the test: tags, places, organizations, a mission type, broker entries, and a contract generator with a template | (SCXtool's own) |
| `tst_loadout.cpp` | The loadout catalog over a small cache and vehicle XMLs: a ship with variants, its items, compatibility, and the totals | (SCXtool's own) |
| `tst_i18n.cpp` | Translation lookup and fallback, `format`, available languages, and loading every shipped `ui.json` | `test_i18n.py`, `test_available_languages.py` |
| `tst_services.cpp` | Settings backups (including a real Smart Citizen backup), loc-packs, downloads, logging, crash reports, progress | `test_settings_profile.py`, `test_locpack_exporter.py`, `test_progress_sink.py` |
| `tst_appupdater.cpp` | Version parsing and comparison, choosing the installer asset, verifying a downloaded installer, the API address; with `SCX_NETWORK_TESTS=1`, a query to the real repository | |
| `tst_appinfo.cpp` | The identity is applied to the application; the build description names the libraries | |
| `tst_legacydata.cpp` | Moving folders left under the former name: every folder moved, custom folders repointed, merging into an existing folder without overwriting, the case where only logs existed under the new name, portable builds skipped | |
