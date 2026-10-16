# `src/core/user`

The user's own edits. `user.ini` is the one file the app can't regenerate, so this folder is careful about it.

Source: [`src/core/user`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/user)

Notes: [the comments that used to be in these files](Notes-src-core-user), each linked to the line it described.

## `UserIni.h` / `UserIni.cpp`

`UserIni` manages one channel's `user.ini`: every edit made in the String Editor, as `key=value` lines. A port of `user_ini_manager.py`.

**Format.** UTF-8 without a BOM, CRLF line ends, and values kept **verbatim**: no stripping, because a leading or trailing space can be meaningful (a favourite prefix of a single space, issue #100).

**Saving.**

- `save(entries)` writes every entry whose custom value differs from its original, in table order; `save(map)` writes a map directly. Both return how many lines were written.
- **Before any write that changes the file**, the current file is copied to the channel's `backups` folder as `user.ini.bak_YYYYMMDD_HHMMSS_ffffff`. The newest 5 are kept (`kKeepBackups`). If the new text is identical, no snapshot is made. This exists because users lost their edits to OneDrive (issue #172).
- `shouldAutosave(entries)` guards the save that runs when the app closes. If nothing is in memory but the file on disk has content, something went wrong when loading, and saving would wipe the user's edits. That actually happened in Smart Citizen 1.3.0, so the save is refused.

**Snapshots.** `backup()` takes one now; `backups()` lists them newest first; `restore(file)` puts one back, snapshotting the current file first so a restore can itself be undone. The Config page's "Restore user.ini" uses these.

**Reset.** `reset(keepBackup)` renames `user.ini` to `user.ini.bak-YYYYMMDD-HHMMSS`, or deletes it, so the next load starts clean.

**First run.** `generateFromDiff(referenceBaseIni, currentGameFile)` bootstraps a `user.ini` for someone who has already edited their game's `global.ini` by hand: every key whose value differs from the stock `base.ini` becomes an edit. It only runs when no `user.ini` exists yet.

## `migrateUserDataDir`

Also in `UserIni.h`: `migrateUserDataDir(oldRoot, newRoot, move)` copies (or moves) everything from the old data folder into the new one when the user changes the data folder on the Config page (issue #103). Files already in the new location win, and a new folder nested inside the old one is handled without copying it into itself. It returns how many files were transferred.

This is unrelated to `core/LegacyData`, which moves folders after the app's rename.
