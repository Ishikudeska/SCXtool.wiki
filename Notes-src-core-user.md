# Notes: `src/core/user`

The comments that used to sit in the source files of `src/core/user`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/user`](Code-src-core-user).

## `UserIni.cpp`

**[Line 36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.cpp#L36)** · in `UserIni::load`, on `return loadIni(path_, false);`

`/*stripValues=*/` labelled the argument after it.

**[Lines 54–56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.cpp#L54-L56)** · in `UserIni::backupIfChanging`, above `if (normalizedNewlines(file.readAll()) != newText.toUtf8())`

Compare bytes with newlines normalized: a corrupt file then simply counts as changing (and gets snapshotted), and an identical save doesn't push real history out of the five slots.

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.cpp#L96)** · in `UserIni::backup`, above `QStringList existing = dir.entryList({kBackupPrefix + u'*'}, QDir::Files, QDir::Name);`

Names carry a fixed-width timestamp, so name order is age order.

**[Lines 176–177](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.cpp#L176-L177)** · in `migrateUserDataDir`, above `QStringList files;`

Snapshot first: when the new folder sits inside the old one, files copied into it must not be picked up again.

**[Line 188](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.cpp#L188)** · in `migrateUserDataDir`, on `continue;`

already inside the destination

**[Line 191](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.cpp#L191)** · in `migrateUserDataDir`, on `continue;`

never clobber data already in the new location

**[Line 201](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.cpp#L201)** · in `migrateUserDataDir`, above `QStringList dirs;`

Prune emptied folders, deepest first, then the old root itself.

## `UserIni.h`

**[Lines 15–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L15-L19)** · above `class UserIni`

The channel's user.ini: every hand-made edit, as key=value lines in UTF-8 (no BOM) with CRLF line ends and values kept verbatim. Before any write that changes it, the current file is snapshotted into the channel's backups folder as "user.ini.bak\_YYYYMMDD\_HHMMSS\_ffffff" (newest 5 kept), because it is the one file whose loss can't be regenerated (#172).

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L28)** · in `class UserIni`, on `QString backupsDir() const;`

&lt;channel>/backups, next to user.ini

**[Lines 32–33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L32-L33)** · in `class UserIni`, above `std::optional<int> save(const QList<StringEntry> &entries) const;`

Writes the entries whose custom value differs from the original, in list order. Returns the number written, or nothing on failure.

**[Lines 37–39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L37-L39)** · in `class UserIni`, above `bool shouldAutosave(const QList<StringEntry> &entries) const;`

The close-time autosave must not turn a populated user.ini into an empty one: with no edits in memory but content on disk, something went wrong at load (v1.3.0 data loss), so the write is refused.

In `class UserIni`:

| Line | Code | Note |
|---|---|---|
| [43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L43) | `QFileInfoList backups() const;` | newest first |
| [44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L44) | `bool restore(const QString &backupFile) const;` | snapshots the current file first |

**[Lines 46–48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L46-L48)** · in `class UserIni`, above `QString reset(bool keepBackup = true, const QDateTime &now = QDateTime::currentDateTime()) const;`

Renames user.ini to "user.ini.bak-YYYYMMDD-HHMMSS" (or deletes it when `keepBackup` is false). Returns the backup path; empty when nothing existed or no backup was kept.

**[Lines 51–52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L51-L52)** · in `class UserIni`, above `int generateFromDiff(const QString &referenceBaseIni, const QString &currentGameFile) const;`

First-run bootstrap: the keys where `currentGameFile` differs from `referenceBaseIni` become user.ini, if user.ini doesn't exist yet.

**[Lines 62–65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/user/UserIni.h#L62-L65)** · above `int migrateUserDataDir(const QString &oldRoot, const QString &newRoot, bool move = false);`

Copies (or, with `move`, moves) every file from `oldRoot` into `newRoot` after the user changes the data folder (#103). Files already present in the new location win; a new folder nested inside the old one is handled. Returns the number of files transferred.
