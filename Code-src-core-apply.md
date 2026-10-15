# `src/core/apply`

Notes moved out of the source files in `src/core/apply`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`ApplyService.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h)

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L18)** · `LoadedSources sources; // reloaded from disk just before applying`

> reloaded from disk just before applying

**[Line 19](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L19)** · `IniMap userOverrides;  // see userOverridesFrom()`

> see userOverridesFrom()

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L20)** · `QString baseIniPath;   // stock base.ini: line structure and validation keys`

> stock base.ini: line structure and validation keys

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L21)** · `QString gameFile;      // <channel>\data\Localization\<lang>\global.ini`

> &lt;channel&gt;\data\Localization\&lt;lang&gt;\global.ini

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L23)** · `QString channelInstallDir; // for user.cfg; empty skips it`

> for user.cfg; empty skips it

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L27-L28)** · `QSet<QString> excludeEnhancementKeys;`

> Enhancement keys left out of the merge: the "New" lines (not in the
> stock base.ini) unless the user opted to include them.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L30-L31)** · `QString languagesIniSource;`

> languages.ini shipped for the selected language, copied to
> &lt;channel&gt;\data\languages.ini when both are set.

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L34-L35)** · `std::function<void(IniMap &)> beforeStamps;`

> Runs on the merged strings before the stamps (e.g. weaving [Owned]
> into blueprint lists).

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L42)** · `QString error;      // backup or write failure`

> backup or write failure

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L43)** · `QString validation; // why the written file was rejected (then rolled back)`

> why the written file was rejected (then rolled back)

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L44)** · `QString backupPath; // the backup taken this run, if any`

> the backup taken this run, if any

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L49)** · `IniMap userOverridesFrom(const QList<StringEntry> &entries);`

> Every entry with a custom value, in table order.

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/ApplyService.h#L52-L58)** · `ApplyOutcome applyToGame(const ApplyInputs &in);`

> Writes the game's global.ini. Ports MainWindow.apply_to_game without the
> UI: back up the current file (5 kept), merge the sources with the user's
> overrides on top, stamp journals and the main-menu version line, write in
> base.ini's line order with a BOM, and validate the result. A file that
> fails validation is removed and the backup put back. Finally user.cfg is
> pointed at the selected language. The caller saves user.ini first, so a
> failed game write never loses edits.

## [`Backups.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.cpp)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.cpp#L15)** · `return QDir(dir).entryInfoList({kPrefix + u'*'}, QDir::Files, QDir::Time | QDir::Reversed);`

> Oldest first.

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.cpp#L37)** · `QFile::remove(target); // a second apply in the same second replaces the first copy`

> a second apply in the same second replaces the first copy

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.cpp#L43-L44)** · `QFile copy(target);`

> QFile::copy keeps the modification time on Windows but not elsewhere;
> byAge() and list() rely on it.

## [`Backups.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.h)

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.h#L11-L14)** · `class GameFileBackups`

> Copies of the game's global.ini taken before each apply, in the channel's
> backups folder as "global.ini.bak_YYYYMMDD_HHMMSS". At most `keep` are
> kept; the oldest (by modification time, which the copy preserves from the
> original) is deleted first.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.h#L22-L23)** · `QString backup(const QString &gameFile, QString *error = nullptr,`

> Backs up `gameFile` if it exists. Returns the backup's path, empty when
> there was nothing to back up, or an error via `error`.

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.h#L27)** · `QFileInfoList list() const;`

> Newest first.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Backups.h#L30)** · `static QString restore(const QString &backupFile, const QString &gameFile);`

> Copies `backupFile` over `gameFile`. Returns an error message or empty.

## [`GameFile.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.cpp)

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.cpp#L22)** · `std::sort(sorted.begin(), sorted.end()); // Python sorts by code point; so does QString's operator<`

> Python sorts by code point; so does QString's operator&lt;

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.cpp#L34)** · `const bool trailingNewline = !lines.isEmpty() && lines.last().isEmpty();`

> A trailing newline yields one empty last element, which is not a line.

**[Line 86](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.cpp#L86)** · `return {}; // can't check; the caller already wrote it successfully`

> can't check; the caller already wrote it successfully

## [`GameFile.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.h#L10-L14)** · `QByteArray renderGameFile(const QString &baseIniText, const IniMap &merged);`

> Builds the global.ini the game reads: base.ini's lines in base.ini's order,
> each key's value replaced from `merged` when present, ",metadata" key
> suffixes dropped, comments and blank lines kept. UTF-8 with a BOM (the
> game's loader needs it, #261) and CRLF. Keys absent from base.ini are
> never written. Ports merge_ini_files.

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.h#L17-L18)** · `QString writeGameFile(const QString &baseIniPath, const IniMap &merged, const QString &outputPath);`

> renderGameFile over `baseIniPath`, written atomically to `outputPath`.
> Returns an error message, empty on success.

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/GameFile.h#L21-L23)** · `QString validateGameFile(const QString &writtenPath, const QSet<QString> &stockKeys);`

> Checks a written global.ini: it must start with the UTF-8 BOM and hold
> exactly base.ini's keys (values may differ). Returns a readable problem
> report, empty when valid. Ports validate_applied_file.

## [`LocPack.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/LocPack.cpp)

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/LocPack.cpp#L34)** · `if (auto r = zip->add("global.ini", std::string_view(bytes.constData(), bytes.size()), 9, modified); !r)`

> Deflate 9: loc files are repetitive text and shrink about 85%.

## [`LocPack.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/LocPack.h)

**[Line 8](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/LocPack.h#L8-L10)** · `namespace core {`

> "Export Loc-Pack": the applied global.ini, zipped on its own at the root,
> for sharing; recipients drop it into their Localization folder whether or
> not they use this app. Ports locpack_exporter.py.

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/LocPack.h#L13)** · `QString defaultLocPackFilename(const QString &channel, QDate today = QDate::currentDate());`

> "&lt;App&gt;-LocPack-&lt;channel&gt;-YYYYMMDD.zip": loc files are channel-specific.

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/LocPack.h#L16-L18)** · `std::expected<qint64, QString> writeLocPackZip(const QString &sourceGlobalIni, const QString &outputZip);`

> Deflates `sourceGlobalIni` into `outputZip` as "global.ini". Returns the
> source size; an error when the game file is missing (apply first) or the
> write fails.

## [`Stamps.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.cpp)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.cpp#L14)** · `QString stampedBy(const QString &appName)`

> Earlier stamps from this app or from Smart Citizen.

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.cpp#L43)** · `out.insert(key, unstamped); // stock content; nothing of ours to mark`

> stock content; nothing of ours to mark

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.cpp#L55-L56)** · `const QRegularExpression stampRe(`

> Matches today's "\n"-separated form, the older " | " form and the
> legacy phrasings, with or without a "v" before the version.

## [`Stamps.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.h)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.h#L9-L11)** · `void stampJournalEntries(IniMap &merged, const IniMap &stock, const QString &appName, const QString &version);`

> Apply-time watermarks. Both are idempotent: an earlier stamp (including
> one Smart Citizen wrote) is stripped before the current one is added, so
> re-applying or upgrading never stacks them.

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.h#L13-L17)** · `void stampJournalEntries(IniMap &merged, const IniMap &stock, const QString &appName, const QString &version);`

> Appends "\n\n[Edited with &lt;app&gt; v&lt;version&gt;]" (literal backslash-n, the
> loc-string line break) to every Journal entry whose value differs from
> stock or is absent from it. Title-like keys (_Title, _ShortTitle,
> _SubTitle, _SubHeading, _From) are left alone. With an empty `stock`, every
> Journal entry is stamped.

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/Stamps.h#L20-L21)** · `void stampFrontendVersion(IniMap &merged, const QString &appName, const QString &version);`

> Puts "\nLocalizations Enhanced with &lt;app&gt; v&lt;version&gt;" on its own line of
> the main menu's Frontend_PU_Version string. Skipped when the key is absent.

## [`UserCfg.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.cpp)

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.cpp#L24)** · `static const QRegularExpression re(`

> The pattern contains `)"`, so the raw string needs its own delimiter.

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.cpp#L31)** · `QStringList splitLines(const QString &text)`

> str.splitlines() for the line breaks a .cfg realistically contains.

## [`UserCfg.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.h)

**[Line 8](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.h#L8)** · `Created,   // no user.cfg existed; written with just the language line`

> no user.cfg existed; written with just the language line

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.h#L9)** · `Added,     // the language line was appended`

> the language line was appended

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.h#L10)** · `Updated,   // an existing g_language line was changed`

> an existing g_language line was changed

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.h#L11)** · `Unchanged, // already set to this language`

> already set to this language

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.h#L12)** · `Failed,    // channel folder missing or the file couldn't be written`

> channel folder missing or the file couldn't be written

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/apply/UserCfg.h#L15-L18)** · `UserCfgResult ensureUserCfgLanguage(const QString &channelDir, const QString &scLanguageId);`

> Makes Star Citizen's user.cfg in `channelDir` select `scLanguageId`
> (e.g. "english", "german_(germany)"). SC's parser is lenient about spacing,
> case and quotes, so any existing g_language line is recognised and
> rewritten in place rather than duplicated. Ports ensure_user_cfg_language.
