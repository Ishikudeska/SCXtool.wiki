# `src/core/user`

Notes moved out of the source files in `src/core/user`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`UserIni.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp)

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp#L36)** · `return loadIni(path_, /*stripValues=*/false);`

> stripValues=

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp#L54-L56)** · `if (normalizedNewlines(file.readAll()) != newText.toUtf8())`

> Compare bytes with newlines normalized: a corrupt file then simply
> counts as changing (and gets snapshotted), and an identical save
> doesn't push real history out of the five slots.

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp#L96)** · `QStringList existing = dir.entryList({kBackupPrefix + u'*'}, QDir::Files, QDir::Name);`

> Names carry a fixed-width timestamp, so name order is age order.

**[Line 176](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp#L176-L177)** · `QStringList files;`

> Snapshot first: when the new folder sits inside the old one, files
> copied into it must not be picked up again.

**[Line 188](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp#L188)** · `continue; // already inside the destination`

> already inside the destination

**[Line 191](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp#L191)** · `continue; // never clobber data already in the new location`

> never clobber data already in the new location

**[Line 201](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.cpp#L201)** · `QStringList dirs;`

> Prune emptied folders, deepest first, then the old root itself.

## [`UserIni.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L15-L20)** · `class UserIni`

> The channel's user.ini: every hand-made edit, as key=value lines in UTF-8
> (no BOM) with CRLF line ends and values kept verbatim. Before any write
> that changes it, the current file is snapshotted into the channel's
> backups folder as "user.ini.bak_YYYYMMDD_HHMMSS_ffffff" (newest 5 kept),
> because it is the one file whose loss can't be regenerated (#172). Ports
> user_ini_manager.py.

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L29)** · `QString backupsDir() const; // <channel>/backups, next to user.ini`

> &lt;channel&gt;/backups, next to user.ini

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L33-L34)** · `std::optional<int> save(const QList<StringEntry> &entries) const;`

> Writes the entries whose custom value differs from the original, in
> list order. Returns the number written, or nothing on failure.

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L38-L40)** · `bool shouldAutosave(const QList<StringEntry> &entries) const;`

> The close-time autosave must not turn a populated user.ini into an
> empty one: with no edits in memory but content on disk, something
> went wrong at load (v1.3.0 data loss), so the write is refused.

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L43)** · `QString backup(const QDateTime &now = QDateTime::currentDateTime()) const;`

> Snapshot management.

**[Line 45](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L45)** · `QFileInfoList backups() const;                 // newest first`

> newest first

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L46)** · `bool restore(const QString &backupFile) const; // snapshots the current file first`

> snapshots the current file first

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L48-L50)** · `QString reset(bool keepBackup = true, const QDateTime &now = QDateTime::currentDateTime()) const;`

> Renames user.ini to "user.ini.bak-YYYYMMDD-HHMMSS" (or deletes it when
> `keepBackup` is false). Returns the backup path; empty when nothing
> existed or no backup was kept.

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L53-L54)** · `int generateFromDiff(const QString &referenceBaseIni, const QString &currentGameFile) const;`

> First-run bootstrap: the keys where `currentGameFile` differs from
> `referenceBaseIni` become user.ini, if user.ini doesn't exist yet.

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/user/UserIni.h#L64-L67)** · `int migrateUserDataDir(const QString &oldRoot, const QString &newRoot, bool move = false);`

> Copies (or, with `move`, moves) every file from `oldRoot` into `newRoot`
> after the user changes the data folder (#103). Files already present in
> the new location win; a new folder nested inside the old one is handled.
> Returns the number of files transferred.
