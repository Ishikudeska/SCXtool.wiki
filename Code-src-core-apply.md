# `src/core/apply`

Writing the result to the game: the "Apply" step. This is the code that touches the user's Star Citizen install, so it's built around never leaving the game in a broken state.

Source: [`src/core/apply`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/apply)

Notes: [the comments that used to be in these files](Notes-src-core-apply), each linked to the line it described.

## `ApplyService.h` / `ApplyService.cpp`

`applyToGame(inputs)` performs one apply. A port of Smart Citizen's `MainWindow.apply_to_game`, without the UI. In order:

1. **Check** that the stock `base.ini` exists; without it nothing can be written.
2. **Back up** the game's current `global.ini` (`GameFileBackups`). If the backup fails, stop.
3. **Merge** the sources with the user's overrides on top (`merge/Merger`). Enhancement keys listed in `excludeEnhancementKeys` are dropped first: the "New" lines (keys not in the stock `base.ini`), unless the user opted to include them.
4. Run the caller's `beforeStamps` hook on the merged strings. The app uses it to weave `[Owned]` tags into mission blueprint lists.
5. **Stamp** edited Journal entries and the main-menu version line (`Stamps`).
6. **Write** `global.ini` in `base.ini`'s line order (`GameFile`).
7. **Validate** the written file. If it fails, delete it and **restore the backup**.
8. Copy the selected language's `languages.ini` into the channel's `data` folder, when there is one.
9. Point `user.cfg`'s `g_language` at the selected language (`UserCfg`).

`ApplyInputs` carries everything needed: the sources (reloaded from disk just before applying), the user's overrides, the paths, the language id, and the app name and version for the stamps. `ApplyOutcome` reports success, the error or validation failure, the backup taken, whether it was restored, and what happened to `user.cfg`.

`userOverridesFrom(entries)` collects every row with a custom value, in table order. The caller saves `user.ini` **before** applying, so a failed game write can never lose the user's edits.

## `GameFile.h` / `GameFile.cpp`

Building and checking the file the game reads. A port of `merge_ini_files` and `validate_applied_file`.

**`renderGameFile(baseIniText, merged)`** walks `base.ini` line by line and keeps its structure exactly: comments, blank lines and line order are untouched. Each `key=value` line gets its value from `merged` when present (its stock value otherwise), and any `,metadata` suffix on the key is dropped. Keys that aren't in `base.ini` are **never** written. So "New" enhancement keys only matter through key-variant syncing during the merge, and the game file always has exactly the stock key set.

The output is UTF-8 **with a BOM**, because the game's loader needs it (issue #261), and CRLF line ends.

**`writeGameFile`** renders and writes atomically. **`validateGameFile(path, stockKeys)`** reopens the written file and checks it starts with the BOM and holds exactly the stock keys (values may differ). It returns a readable report of what's wrong, with a sample of missing or extra keys.

## `Backups.h` / `Backups.cpp`

`GameFileBackups` keeps copies of one game file in the channel's backups folder, named `<prefix>YYYYMMDD_HHMMSS`. The prefix defaults to `global.ini.bak_`. The [Game Settings](Code-src-core-gamesettings) tab uses two more series, `attributes.xml.bak_` and `actionmaps.xml.bak_`, in the same folder. Each prefix rotates and lists independently, so five of each are kept.

- `backup(gameFile)` copies the current file (nothing to do if it doesn't exist) and deletes the oldest copies beyond 5 (`kKeep`).
- "Oldest" is by modification time, and each copy is given the original file's modification time. Qt's file copy keeps it on Windows but not on Linux, so the code sets it explicitly.
- `list()` returns backups newest first, and `restore(backup, gameFile)` copies one back. The Config page's "Restore Backup" uses these.

## `Stamps.h` / `Stamps.cpp`

Small watermarks added at apply time, so a player can tell the localization pack is active.

- **Main menu:** `stampFrontendVersion` adds `Localizations Enhanced with SCXtool v<version>` on its own line of the `Frontend_PU_Version` string, under the game's version label.
- **Journal:** `stampJournalEntries` appends `[Edited with SCXtool v<version>]` to every Journal entry whose text differs from stock (or isn't in stock). Title-like keys (`_Title`, `_ShortTitle`, `_SubTitle`, `_SubHeading`, `_From`) are left alone.

Both are **idempotent**: any earlier stamp is removed before the new one is added, so re-applying or upgrading never stacks them. That includes stamps written by the original Smart Citizen (in all its historical phrasings) and by this app under its former name, Smart Citizen++.

## `UserCfg.h` / `UserCfg.cpp`

`ensureUserCfgLanguage(channelDir, languageId)` makes the channel's `user.cfg` select the language (`g_language = german_(germany)`), so the game loads the right `global.ini`. Star Citizen's parser is lenient about spacing, case and quotes, so any existing `g_language` line is recognized and **rewritten in place** rather than duplicated. The result says whether the file was created, the line added, updated, already correct, or the write failed. A port of `ensure_user_cfg_language`.

## `LocPack.h` / `LocPack.cpp`

"Export Loc-Pack": the applied `global.ini` zipped on its own, for sharing. Recipients drop it into their game's Localization folder, whether or not they use the app. `defaultLocPackFilename(channel)` gives `SCXtool-LocPack-<channel>-YYYYMMDD.zip`, since loc files are channel-specific. `writeLocPackZip` fails with a clear message when nothing has been applied yet. A port of `locpack_exporter.py`.
