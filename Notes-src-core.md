# Notes: `src/core`

The comments that used to sit in the source files of `src/core`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core`](Code-src-core).

## `AppIdentity.h.in`

**[Line 3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/AppIdentity.h.in#L3)** · above `namespace core::identity {`

Generated from cmake/AppIdentity.cmake. Do not edit.

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/AppIdentity.h.in#L14)** · on `inline constexpr const char *kUpdateRepo = "@APP_UPDATE_REPO@";`

GitHub owner/repo; empty = no update check

## `AppInfo.h`

**[Lines 7–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/AppInfo.h#L7-L8)** · above `void applyIdentity();`

Stamps name, organization and version onto the running application. Call after the Q\*Application is constructed.

**[Line 11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/AppInfo.h#L11)** · above `QString buildDescription();`

One-line description of the build, for the log header and About page.

## `CMakeLists.txt`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/CMakeLists.txt#L1)** · above `configure_file(AppIdentity.h.in ${CMAKE_CURRENT_BINARY_DIR}/generated/core/AppIdentity.h @ONLY)`

Application logic: settings, INI pipeline, enhancements generator, blueprints, i18n.

**[Line 137](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/CMakeLists.txt#L137)** · on `target_link_libraries(sccore PRIVATE dbghelp)`

minidumps

## `EnginePaths.h`

**[Line 9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/EnginePaths.h#L9)** · above `namespace core {`

Glue between Qt strings and the Qt-free engine.

## `LegacyData.cpp`

**[Lines 24–26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.cpp#L24-L26)** · above `int mergeInto(const QString &from, const QString &to, QStringList &log)`

Moves what `to` lacks from `from` into it, recursing into folders both have, and removes `from` once it is empty. Returns how many entries were left behind because `to` already had them.

**[Lines 50–52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.cpp#L50-L52)** · above `void moveDir(const QString &from, const QString &to, QStringList &log)`

Moves `from` to `to`. When `to` already exists (a run of the new build before this one, such as the test suite's smoke test, creates logs\\), the two are merged; nothing in `to` is ever overwritten.

**[Line 75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.cpp#L75)** · above `QString renamedPath(const QString &path)`

"&lt;parent>/&lt;old name>" becomes "&lt;parent>/&lt;new name>"; anything else, empty.

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.cpp#L96)** · in `legacyDataLocations`, above `where.settingsDirFrom = QDir(QStandardPaths::writableLocation(QStandardPaths::GenericConfigLocation))`

QSettings' AppConfigLocation: &lt;config>/&lt;org>/&lt;app>, both the app name.

**[Line 110](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.cpp#L110)** · in `migrateLegacyData`, above `if (const QString parent = QFileInfo(where.settingsDirFrom).path();`

On Linux the old folder sat inside an &lt;old> organization folder.

## `LegacyData.h`

**[Line 10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.h#L10)** · above `struct LegacyDataLocations`

Where the app's folders were under its former name and where they go now.

In `struct LegacyDataLocations`:

| Line | Code | Note |
|---|---|---|
| [13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.h#L13) | `QString settingsDirFrom;` | folder that held settings.ini under the old name |
| [14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.h#L14) | `QString settingsDirTo;` | folder holding it now |
| [15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.h#L15) | `QString settingsFile;` | settings.ini in settingsDirTo |

**[Line 19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.h#L19)** · above `LegacyDataLocations legacyDataLocations();`

The locations this install uses. Call after applyIdentity().

**[Lines 22–28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/LegacyData.h#L22-L28)** · above `QStringList migrateLegacyData(const LegacyDataLocations &where);`

The app was called Smart Citizen++ (identity::kLegacyAppName) before it became SCXtool. Moves the old settings folder, Documents\\&lt;old> and %LOCALAPPDATA%\\&lt;old> to the current name, and repoints the user\_data\_dir and cache\_dir settings when they name an "&lt;old>" folder. When the new folder already exists, whatever it lacks is moved into it; nothing in it is overwritten. Portable builds are skipped. Returns one line per folder moved or not movable, for the log.

## `Paths.cpp`

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.cpp#L24)** · in `expand`, above `QString out = path;`

%VAR% references, as os.path.expandvars accepts on Windows.

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.cpp#L96)** · in `Paths::enhancementsDir`, above `return QFileInfo(baseIni(requested)).path();`

Enhancements sit next to the base.ini they were generated from.

## `Paths.h`

**[Lines 9–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.h#L9-L10)** · above `struct PathRoots`

Machine locations the paths are built from. defaults() reads them from the environment; tests substitute temporary folders.

In `struct PathRoots`:

| Line | Code | Note |
|---|---|---|
| [14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.h#L14) | `QString portableRoot;` | &lt;exe dir>/data |
| [15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.h#L15) | `QString documentsDir;` | shell Documents (honours OneDrive redirection) |
| [16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.h#L16) | `QString localAppData;` | %LOCALAPPDATA% |

**[Lines 21–31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.h#L21-L31)** · above `class Paths`

Where everything lives for the active channel and language.

```
user data      Documents\<app>\                 (or override, or <exe>\data\)
  <channel>\user.ini, backups\, cache\base.ini, cache\*_enhancements.ini
  <channel>\cache\lang\<language>\base.ini      non-English languages
  logs\                                         not per-channel
DataForge      %LOCALAPPDATA%\<app>\<channel>\cache\dataforge\   (or override)
game           <install root>\<channel>\Data.p4k, \user.cfg,
               \data\Localization\<sc language id>\global.ini
```

Getters only compute; whoever writes a file creates its folder.

**[Line 47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Paths.h#L47)** · in `class Paths`, above `QString channelInstallDir() const;`

Empty when no install root is configured.

## `ScInstall.h`

**[Line 8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/ScInstall.h#L8)** · above `bool isScInstallRoot(const QString &path);`

A Star Citizen install root holds at least one channel folder.

**[Line 11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/ScInstall.h#L11)** · above `bool endsInChannel(const QString &path);`

True for "...\\LIVE", "...\\PTU" etc. (case-insensitive).

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/ScInstall.h#L14)** · above `QString normalizeInstallRoot(const QString &path);`

Accepts a root or a channel folder and returns the root, or empty.

**[Line 17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/ScInstall.h#L17)** · above `QStringList installedChannels(const QString &root);`

Channels under `root` that have a Data.p4k.

**[Line 20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/ScInstall.h#L20)** · above `QStringList scanCommonInstallLocations();`

Every install found at the usual RSI Launcher locations on every drive.

**[Lines 23–26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/ScInstall.h#L23-L26)** · above `QString pickLiveInstall(const QStringList &candidates);`

The install the launcher is actually maintaining: the one whose newest Data.p4k (across its channels) is most recent. An abandoned install keeps an old archive, and reading it made every later step fail (#370). Ties keep the given order.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/ScInstall.h#L29)** · above `QString locateScInstall();`

scanCommonInstallLocations + pickLiveInstall; empty when nothing found.

## `Settings.cpp`

**[Line 68](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.cpp#L68)** · in `Settings::defaultFilePath`, above `if (const QString file = qEnvironmentVariable("SCX_SETTINGS_FILE"); !file.isEmpty())`

A separate profile for development and screenshots.

**[Lines 234–236](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.cpp#L234-L236)** · in `Settings::tagConfig`, above `if (category == u"commodities") {`

1.5.0 gave commodities a second flag; an old single-flag config with separator "none" would now mash them together ("\[CFCollection\]"). Upgrade once, so a later deliberate "none" sticks.

**[Line 304](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.cpp#L304)** · in `Settings::missionHeaderEmTag`, above `const QString tag = settings_->value(QStringLiteral("mission_header/em_tag")).toString();`

EM1/EM2 never rendered in-game; a stored one reads as the default.

**[Line 347](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.cpp#L347)** · in `Settings::migrateTitleTagSettings`, above `settings_->setValue(QStringLiteral("mission_title_tag/blueprint"),`

Only an explicit earlier "off" carries forward.

**[Line 387](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.cpp#L387)** · in `Settings::theme`, above `const QString t = settings_->value(QStringLiteral("theme")).toString();`

Anything else, including the retired "scle" and "odw", reads as dark.

**[Line 460](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.cpp#L460)** · in `Settings::setOwnedItems`, above `QStringList sorted(names.cbegin(), names.cend());`

json.dumps(sorted(names)), so the stored text matches Smart Citizen's.

**[Line 506](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.cpp#L506)** · in `Settings::blueprintLogWatermark`, above `static const QRegularExpression iso(QStringLiteral(`

datetime.isoformat(): "2026-03-26T17:15:41.684000+00:00".

## `Settings.h`

**[Lines 17–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L17-L18)** · above `QStringList channels();`

Star Citizen's release channels, in display order. Each is a folder under the install root (LIVE\\, PTU\\, ...).

**[Lines 23–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L23-L24)** · above `QString scLanguageId(const QString &language);`

Our language folder name -> the id SC uses for its Localization folder and user.cfg's g\_language ("portuguese\_br" -> "portuguese\_(brazil)").

**[Lines 39–41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L39-L41)** · above `QString languageBaseUrl(const Settings &settings, const QString &language, const QString &languagesDir);`

Where a language's global.ini downloads from: the user's override, else the bundled &lt;languagesDir>/sources.json map; empty for English (it comes from the local Data.p4k) and for unmapped languages.

**[Lines 44–47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L44-L47)** · above `class Settings`

Typed access to the app's settings file: %APPDATA%\\&lt;org>\\settings.ini, or data\\settings.ini next to the executable in portable builds. QSettings is thread-safe; one instance per thread is fine. Keys keep Smart Citizen's names where the setting is the same.

In `class Settings`:

| Line | Code | Note |
|---|---|---|
| [51](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L51) | `Settings();` | the app's settings file |
| [52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L52) | `explicit Settings(const QString &iniPath);` | a specific file (tests, tools) |

**[Line 58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L58)** · in `class Settings`, above `QVariant value(const QString &key, const QVariant &fallback = {}) const;`

Generic access for settings without a typed accessor.

**[Line 64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L64)** · in `class Settings`, above `QString scInstallRoot() const;`

Install and channel.

**[Line 67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L67)** · in `class Settings`, on `QString activeChannel() const;`

falls back to LIVE for unknown values

**[Lines 72–73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L72-L73)** · in `class Settings`, above `QString languageSourceOverride(const QString &language) const;`

A user-mapped download URL for a language's global.ini ("Map Language File"); empty clears it.

**[Line 77](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L77)** · in `class Settings`, above `QString userDataDirOverride() const;`

Folder overrides; empty means the default location.

**[Line 83](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L83)** · in `class Settings`, above `QString favoritePrefix() const;`

Strings table.

**[Line 84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L84)** · in `class Settings`, on `QString favoritePrefix() const;`

default "\*"

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L87)** · in `class Settings`, above `bool enhancementCategoryEnabled(const QString &categoryId) const;`

Enhancements: one toggle per enhancements::categories() id, default on.

**[Lines 92–95](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L92-L95)** · in `class Settings`, above `tags::TagConfig tagConfig(const QString &category);`

Tag Builder: one JSON blob per category under tag\_builder/&lt;cat>/config. Loading falls back to the default on a missing or malformed blob and applies the version upgrades (renamed damage keys, newly added elements, the one-time commodities separator fix).

**[Line 99](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L99)** · in `class Settings`, on `bool annotateMissionDescs() const;`

weave tags into POTENTIAL BLUEPRINTS lists; default on

**[Lines 102–103](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L102-L103)** · in `class Settings`, above `QString missionHeader(const QString &key) const;`

Mission section headers the generator writes: "details", "blueprints", "items", "blueprint\_data". Unknown keys read empty.

**[Line 106](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L106)** · in `class Settings`, on `QString repXpLabel() const;`

default "Rep"

**[Line 108](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L108)** · in `class Settings`, on `QString missionHeaderEmTag() const;`

"EM3" (default) or "EM4"; anything else reads as the default

**[Lines 110–111](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L110-L111)** · in `class Settings`, above `bool missionDetailField(const QString &field) const;`

DETAILS body lines (kMissionFieldKeys), all default on; title tags (kMissionTitleTagKeys), all default on except "rep\_track".

**[Line 113](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L113)** · in `class Settings`, on `void setMissionDetailField(const QString &field, bool enabled);`

unknown fields are ignored

**[Line 117](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L117)** · in `class Settings`, above `void migrateTitleTagSettings();`

One-time copy of the pre-2.2 blueprint\_tag/ace toggles into the title tags.

**[Line 119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L119)** · in `class Settings`, on `bool statsPrepend() const;`

stats above the description; default off

**[Line 121](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L121)** · in `class Settings`, on `bool standardizeEarnableShipNames() const;`

PYX/WIK names; default off

**[Line 123](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L123)** · in `class Settings`, on `bool rsOreNameAnnotations() const;`

" (RS ####)" on ore names; default on

**[Line 126](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L126)** · in `class Settings`, above `QString theme() const;`

Appearance and UI state.

**[Line 127](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L127)** · in `class Settings`, on `QString theme() const;`

"dark" (default) or "light"

**[Line 129](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L129)** · in `class Settings`, on `QString uiMode() const;`

"advanced" (default) or "simple"

**[Line 131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L131)** · in `class Settings`, on `bool includeNewLines() const;`

apply "New" (not in stock) enhancement lines; default off

**[Lines 140–141](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L140-L141)** · in `class Settings`, above `QSet<QString> ownedItems() const;`

Blueprint Tracker. The owned set is a JSON list of names, as Smart Citizen stored it.

In `class Settings`:

| Line | Code | Note |
|---|---|---|
| [144](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L144) | `bool toggleOwnedItem(const QString &name);` | the new owned state |
| [145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L145) | `bool blueprintShowTags() const;` | default off |

**[Line 147](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L147)** · in `class Settings`, on `bool scanOtherChannels() const;`

also scan LIVE/HOTFIX's partner; default on

**[Lines 149–150](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/Settings.h#L149-L150)** · in `class Settings`, above `QDateTime blueprintLogWatermark(const QString &channel = {}) const;`

Newest "Received Blueprint" event a scan consumed, per channel (the active one when `channel` is empty); invalid when unset or unreadable.
