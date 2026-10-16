# Notes: `src/core/apply`

The comments that used to sit in the source files of `src/core/apply`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/apply`](Code-src-core-apply).

## `ApplyService.h`

In `struct ApplyInputs`:

| Line | Code | Note |
|---|---|---|
| [18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L18) | `LoadedSources sources;` | reloaded from disk just before applying |
| [19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L19) | `IniMap userOverrides;` | see userOverridesFrom() |
| [20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L20) | `QString baseIniPath;` | stock base.ini: line structure and validation keys |
| [21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L21) | `QString gameFile;` | &lt;channel>\\data\\Localization\\&lt;lang>\\global.ini |

**[Line 23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L23)** · in `struct ApplyInputs`, on `QString channelInstallDir;`

for user.cfg; empty skips it

**[Lines 27–28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L27-L28)** · in `struct ApplyInputs`, above `QSet<QString> excludeEnhancementKeys;`

Enhancement keys left out of the merge: the "New" lines (not in the stock base.ini) unless the user opted to include them.

**[Lines 30–31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L30-L31)** · in `struct ApplyInputs`, above `QString languagesIniSource;`

languages.ini shipped for the selected language, copied to &lt;channel>\\data\\languages.ini when both are set.

**[Lines 34–35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L34-L35)** · in `struct ApplyInputs`, above `std::function<void(IniMap &)> beforeStamps;`

Runs on the merged strings before the stamps (e.g. weaving \[Owned\] into blueprint lists).

In `struct ApplyOutcome`:

| Line | Code | Note |
|---|---|---|
| [42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L42) | `QString error;` | backup or write failure |
| [43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L43) | `QString validation;` | why the written file was rejected (then rolled back) |
| [44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L44) | `QString backupPath;` | the backup taken this run, if any |

**[Line 49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L49)** · above `IniMap userOverridesFrom(const QList<StringEntry> &entries);`

Every entry with a custom value, in table order.

**[Lines 52–58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/ApplyService.h#L52-L58)** · above `ApplyOutcome applyToGame(const ApplyInputs &in);`

Writes the game's global.ini: back up the current file (5 kept), merge the sources with the user's overrides on top, stamp journals and the main-menu version line, write in base.ini's line order with a BOM, and validate the result. A file that fails validation is removed and the backup put back. Finally user.cfg is pointed at the selected language. The caller saves user.ini first, so a failed game write never loses edits.

## `Backups.cpp`

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Backups.cpp#L15)** · in `byAge`, above `return QDir(dir).entryInfoList({kPrefix + u'*'}, QDir::Files, QDir::Time | QDir::Reversed);`

Oldest first.

**[Line 37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Backups.cpp#L37)** · in `GameFileBackups::backup`, on `QFile::remove(target);`

a second apply in the same second replaces the first copy

**[Lines 43–44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Backups.cpp#L43-L44)** · in `GameFileBackups::backup`, above `QFile copy(target);`

QFile::copy keeps the modification time on Windows but not elsewhere; byAge() and list() rely on it.

## `Backups.h`

**[Lines 11–14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Backups.h#L11-L14)** · above `class GameFileBackups`

Copies of the game's global.ini taken before each apply, in the channel's backups folder as "global.ini.bak\_YYYYMMDD\_HHMMSS". At most `keep` are kept; the oldest (by modification time, which the copy preserves from the original) is deleted first.

**[Lines 22–23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Backups.h#L22-L23)** · in `class GameFileBackups`, above `QString backup(const QString &gameFile, QString *error = nullptr,`

Backs up `gameFile` if it exists. Returns the backup's path, empty when there was nothing to back up, or an error via `error`.

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Backups.h#L27)** · in `class GameFileBackups`, above `QFileInfoList list() const;`

Newest first.

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Backups.h#L30)** · in `class GameFileBackups`, above `static QString restore(const QString &backupFile, const QString &gameFile);`

Copies `backupFile` over `gameFile`. Returns an error message or empty.

## `GameFile.cpp`

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/GameFile.cpp#L22)** · in `sortedSample`, on `std::sort(sorted.begin(), sorted.end());`

Python sorts by code point; so does QString's operator&lt;

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/GameFile.cpp#L34)** · in `renderGameFile`, above `const bool trailingNewline = !lines.isEmpty() && lines.last().isEmpty();`

A trailing newline yields one empty last element, which is not a line.

**[Line 86](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/GameFile.cpp#L86)** · in `validateGameFile`, on `return {};`

can't check; the caller already wrote it successfully

## `GameFile.h`

**[Lines 10–14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/GameFile.h#L10-L14)** · above `QByteArray renderGameFile(const QString &baseIniText, const IniMap &merged);`

Builds the global.ini the game reads: base.ini's lines in base.ini's order, each key's value replaced from `merged` when present, ",metadata" key suffixes dropped, comments and blank lines kept. UTF-8 with a BOM (the game's loader needs it, #261) and CRLF. Keys absent from base.ini are never written.

**[Lines 17–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/GameFile.h#L17-L18)** · above `QString writeGameFile(const QString &baseIniPath, const IniMap &merged, const QString &outputPath);`

renderGameFile over `baseIniPath`, written atomically to `outputPath`. Returns an error message, empty on success.

**[Lines 21–23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/GameFile.h#L21-L23)** · above `QString validateGameFile(const QString &writtenPath, const QSet<QString> &stockKeys);`

Checks a written global.ini: it must start with the UTF-8 BOM and hold exactly base.ini's keys (values may differ). Returns a readable problem report, empty when valid.

## `LocPack.cpp`

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/LocPack.cpp#L34)** · in `writeLocPackZip`, above `if (auto r = zip->add("global.ini", std::string_view(bytes.constData(), bytes.size()), 9, modified); !r)`

Deflate 9: loc files are repetitive text and shrink about 85%.

## `LocPack.h`

**[Lines 8–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/LocPack.h#L8-L10)** · above `namespace core {`

"Export Loc-Pack": the applied global.ini, zipped on its own at the root, for sharing; recipients drop it into their Localization folder whether or not they use this app.

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/LocPack.h#L13)** · above `QString defaultLocPackFilename(const QString &channel, QDate today = QDate::currentDate());`

"&lt;App>-LocPack-&lt;channel>-YYYYMMDD.zip": loc files are channel-specific.

**[Lines 16–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/LocPack.h#L16-L18)** · above `std::expected<qint64, QString> writeLocPackZip(const QString &sourceGlobalIni, const QString &outputZip);`

Deflates `sourceGlobalIni` into `outputZip` as "global.ini". Returns the source size; an error when the game file is missing (apply first) or the write fails.

## `Stamps.cpp`

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Stamps.cpp#L15)** · above `QString stampedBy(const QString &appName)`

Earlier stamps from this app, from it under its former name, or from Smart Citizen.

**[Line 46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Stamps.cpp#L46)** · in `stampJournalEntries`, on `out.insert(key, unstamped);`

stock content; nothing of ours to mark

**[Lines 58–59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Stamps.cpp#L58-L59)** · in `stampFrontendVersion`, above `const QRegularExpression stampRe(`

Matches today's "\\n"-separated form, the older " | " form and the legacy phrasings, with or without a "v" before the version.

## `Stamps.h`

**[Lines 9–11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Stamps.h#L9-L11)** · above `void stampJournalEntries(IniMap &merged, const IniMap &stock, const QString &appName, const QString &version);`

Apply-time watermarks. Both are idempotent: an earlier stamp (including one Smart Citizen wrote) is stripped before the current one is added, so re-applying or upgrading never stacks them.

**[Lines 13–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Stamps.h#L13-L17)** · above `void stampJournalEntries(IniMap &merged, const IniMap &stock, const QString &appName, const QString &version);`

Appends "\\n\\n\[Edited with &lt;app> v&lt;version>\]" (literal backslash-n, the loc-string line break) to every Journal entry whose value differs from stock or is absent from it. Title-like keys (\_Title, \_ShortTitle, \_SubTitle, \_SubHeading, \_From) are left alone. With an empty `stock`, every Journal entry is stamped.

**[Lines 20–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/Stamps.h#L20-L21)** · above `void stampFrontendVersion(IniMap &merged, const QString &appName, const QString &version);`

Puts "\\nLocalizations Enhanced with &lt;app> v&lt;version>" on its own line of the main menu's Frontend\_PU\_Version string. Skipped when the key is absent.

## `UserCfg.cpp`

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.cpp#L24)** · in `valueRe`, above `static const QRegularExpression re(`

The pattern contains `)"`, so the raw string needs its own delimiter.

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.cpp#L31)** · above `QStringList splitLines(const QString &text)`

str.splitlines() for the line breaks a .cfg realistically contains.

## `UserCfg.h`

In `enum class UserCfgResult`:

| Line | Code | Note |
|---|---|---|
| [8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.h#L8) | `Created,` | no user.cfg existed; written with just the language line |
| [9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.h#L9) | `Added,` | the language line was appended |
| [10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.h#L10) | `Updated,` | an existing g\_language line was changed |
| [11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.h#L11) | `Unchanged,` | already set to this language |
| [12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.h#L12) | `Failed,` | channel folder missing or the file couldn't be written |

**[Lines 15–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/apply/UserCfg.h#L15-L18)** · above `UserCfgResult ensureUserCfgLanguage(const QString &channelDir, const QString &scLanguageId);`

Makes Star Citizen's user.cfg in `channelDir` select `scLanguageId` (e.g. "english", "german\_(germany)"). SC's parser is lenient about spacing, case and quotes, so any existing g\_language line is recognised and rewritten in place rather than duplicated.
