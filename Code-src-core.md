# `src/core`

Notes moved out of the source files in `src/core`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`AppIdentity.h.in`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/AppIdentity.h.in)

**[Line 3](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/AppIdentity.h.in#L3)** · `namespace core::identity {`

> Generated from cmake/AppIdentity.cmake. Do not edit.

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/AppIdentity.h.in#L13)** · `inline constexpr const char *kUpdateRepo = "@APP_UPDATE_REPO@"; // GitHub owner/repo; empty = no update check`

> GitHub owner/repo; empty = no update check

## [`AppInfo.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/AppInfo.h)

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/AppInfo.h#L7-L8)** · `void applyIdentity();`

> Stamps name, organization and version onto the running application.
> Call after the Q*Application is constructed.

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/AppInfo.h#L11)** · `QString buildDescription();`

> One-line description of the build, for the log header and About page.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/CMakeLists.txt#L1)** · `configure_file(AppIdentity.h.in ${CMAKE_CURRENT_BINARY_DIR}/generated/core/AppIdentity.h @ONLY)`

> Application logic: settings, INI pipeline, enhancements generator, blueprints, i18n.

**[Line 135](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/CMakeLists.txt#L135)** · `target_link_libraries(sccore PRIVATE dbghelp) # minidumps`

> minidumps

## [`EnginePaths.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/EnginePaths.h)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/EnginePaths.h#L9)** · `namespace core {`

> Glue between Qt strings and the Qt-free engine.

## [`Paths.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.cpp)

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.cpp#L24)** · `QString out = path;`

> %VAR% references, as os.path.expandvars accepts on Windows.

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.cpp#L96)** · `return QFileInfo(baseIni(requested)).path();`

> Enhancements sit next to the base.ini they were generated from.

## [`Paths.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.h)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.h#L9-L10)** · `struct PathRoots`

> Machine locations the paths are built from. defaults() reads them from
> the environment; tests substitute temporary folders.

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.h#L14)** · `QString portableRoot; // <exe dir>/data`

> &lt;exe dir&gt;/data

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.h#L15)** · `QString documentsDir; // shell Documents (honours OneDrive redirection)`

> shell Documents (honours OneDrive redirection)

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.h#L16)** · `QString localAppData; // %LOCALAPPDATA%`

> %LOCALAPPDATA%

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.h#L21-L31)** · `class Paths`

> Where everything lives for the active channel and language.
>
>   user data      Documents\&lt;app&gt;\                 (or override, or &lt;exe&gt;\data\)
>     &lt;channel&gt;\user.ini, backups\, cache\base.ini, cache\*_enhancements.ini
>     &lt;channel&gt;\cache\lang\&lt;language&gt;\base.ini      non-English languages
>     logs\                                         not per-channel
>   DataForge      %LOCALAPPDATA%\&lt;app&gt;\&lt;channel&gt;\cache\dataforge\   (or override)
>   game           &lt;install root&gt;\&lt;channel&gt;\Data.p4k, \user.cfg,
>                  \data\Localization\&lt;sc language id&gt;\global.ini
>
> Getters only compute; whoever writes a file creates its folder.

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Paths.h#L47)** · `QString channelInstallDir() const;`

> Empty when no install root is configured.

## [`ScInstall.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h)

**[Line 8](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h#L8)** · `bool isScInstallRoot(const QString &path);`

> A Star Citizen install root holds at least one channel folder.

**[Line 11](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h#L11)** · `bool endsInChannel(const QString &path);`

> True for "...\LIVE", "...\PTU" etc. (case-insensitive).

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h#L14)** · `QString normalizeInstallRoot(const QString &path);`

> Accepts a root or a channel folder and returns the root, or empty.

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h#L17)** · `QStringList installedChannels(const QString &root);`

> Channels under `root` that have a Data.p4k.

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h#L20)** · `QStringList scanCommonInstallLocations();`

> Every install found at the usual RSI Launcher locations on every drive.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h#L23-L26)** · `QString pickLiveInstall(const QStringList &candidates);`

> The install the launcher is actually maintaining: the one whose newest
> Data.p4k (across its channels) is most recent. An abandoned install keeps
> an old archive, and reading it made every later step fail (#370). Ties
> keep the given order.

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/ScInstall.h#L29)** · `QString locateScInstall();`

> scanCommonInstallLocations + pickLiveInstall; empty when nothing found.

## [`Settings.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp)

**[Line 68](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp#L68)** · `if (const QString file = qEnvironmentVariable("SCX_SETTINGS_FILE"); !file.isEmpty())`

> A separate profile for development and screenshots.

**[Line 234](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp#L234-L236)** · `if (category == u"commodities") {`

> 1.5.0 gave commodities a second flag; an old single-flag config with
> separator "none" would now mash them together ("[CFCollection]").
> Upgrade once, so a later deliberate "none" sticks.

**[Line 304](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp#L304)** · `const QString tag = settings_->value(QStringLiteral("mission_header/em_tag")).toString();`

> EM1/EM2 never rendered in-game; a stored one reads as the default.

**[Line 347](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp#L347)** · `settings_->setValue(QStringLiteral("mission_title_tag/blueprint"),`

> Only an explicit earlier "off" carries forward.

**[Line 387](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp#L387)** · `const QString t = settings_->value(QStringLiteral("theme")).toString();`

> Anything else, including the retired "scle" and "odw", reads as dark.

**[Line 460](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp#L460)** · `QStringList sorted(names.cbegin(), names.cend());`

> json.dumps(sorted(names)), so the stored text matches Smart Citizen's.

**[Line 506](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.cpp#L506)** · `static const QRegularExpression iso(QStringLiteral(`

> datetime.isoformat(): "2026-03-26T17:15:41.684000+00:00".

## [`Settings.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h)

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L17-L18)** · `QStringList channels();`

> Star Citizen's release channels, in display order. Each is a folder under
> the install root (LIVE\, PTU\, ...).

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L23-L24)** · `QString scLanguageId(const QString &language);`

> Our language folder name -&gt; the id SC uses for its Localization folder and
> user.cfg's g_language ("portuguese_br" -&gt; "portuguese_(brazil)").

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L39-L41)** · `QString languageBaseUrl(const Settings &settings, const QString &language, const QString &languagesDir);`

> Where a language's global.ini downloads from: the user's override, else
> the bundled &lt;languagesDir&gt;/sources.json map; empty for English (it comes
> from the local Data.p4k) and for unmapped languages.

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L44-L47)** · `class Settings`

> Typed access to the app's settings file: %APPDATA%\&lt;org&gt;\settings.ini, or
> data\settings.ini next to the executable in portable builds. QSettings is
> thread-safe; one instance per thread is fine. Keys keep Smart Citizen's
> names where the setting is the same.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L51)** · `Settings();                                // the app's settings file`

> the app's settings file

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L52)** · `explicit Settings(const QString &iniPath); // a specific file (tests, tools)`

> a specific file (tests, tools)

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L58)** · `QVariant value(const QString &key, const QVariant &fallback = {}) const;`

> Generic access for settings without a typed accessor.

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L64)** · `QString scInstallRoot() const;`

> Install and channel.

**[Line 67](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L67)** · `QString activeChannel() const; // falls back to LIVE for unknown values`

> falls back to LIVE for unknown values

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L72-L73)** · `QString languageSourceOverride(const QString &language) const;`

> A user-mapped download URL for a language's global.ini ("Map Language
> File"); empty clears it.

**[Line 77](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L77)** · `QString userDataDirOverride() const;`

> Folder overrides; empty means the default location.

**[Line 83](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L83)** · `QString favoritePrefix() const; // default "*"`

> Strings table.

**[Line 84](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L84)** · `QString favoritePrefix() const; // default "*"`

> default "*"

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L87)** · `bool enhancementCategoryEnabled(const QString &categoryId) const;`

> Enhancements: one toggle per enhancements::categories() id, default on.

**[Line 92](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L92-L95)** · `tags::TagConfig tagConfig(const QString &category);`

> Tag Builder: one JSON blob per category under tag_builder/&lt;cat&gt;/config.
> Loading falls back to the default on a missing or malformed blob and
> applies the version upgrades (renamed damage keys, newly added
> elements, the one-time commodities separator fix).

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L99)** · `bool annotateMissionDescs() const; // weave tags into POTENTIAL BLUEPRINTS lists; default on`

> weave tags into POTENTIAL BLUEPRINTS lists; default on

**[Line 102](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L102-L103)** · `QString missionHeader(const QString &key) const;`

> Mission section headers the generator writes: "details",
> "blueprints", "items", "blueprint_data". Unknown keys read empty.

**[Line 106](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L106)** · `QString repXpLabel() const; // default "Rep"`

> default "Rep"

**[Line 108](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L108)** · `QString missionHeaderEmTag() const; // "EM3" (default) or "EM4"; anything else reads as the default`

> "EM3" (default) or "EM4"; anything else reads as the default

**[Line 110](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L110-L111)** · `bool missionDetailField(const QString &field) const;`

> DETAILS body lines (kMissionFieldKeys), all default on; title tags
> (kMissionTitleTagKeys), all default on except "rep_track".

**[Line 113](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L113)** · `void setMissionDetailField(const QString &field, bool enabled); // unknown fields are ignored`

> unknown fields are ignored

**[Line 117](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L117)** · `void migrateTitleTagSettings();`

> One-time copy of the pre-2.2 blueprint_tag/ace toggles into the title tags.

**[Line 119](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L119)** · `bool statsPrepend() const; // stats above the description; default off`

> stats above the description; default off

**[Line 121](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L121)** · `bool standardizeEarnableShipNames() const; // PYX/WIK names; default off`

> PYX/WIK names; default off

**[Line 123](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L123)** · `bool rsOreNameAnnotations() const; // " (RS ####)" on ore names; default on`

> " (RS ####)" on ore names; default on

**[Line 126](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L126)** · `QString theme() const; // "dark" (default) or "light"`

> Appearance and UI state.

**[Line 127](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L127)** · `QString theme() const; // "dark" (default) or "light"`

> "dark" (default) or "light"

**[Line 129](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L129)** · `QString uiMode() const; // "advanced" (default) or "simple"`

> "advanced" (default) or "simple"

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L131)** · `bool includeNewLines() const; // apply "New" (not in stock) enhancement lines; default off`

> apply "New" (not in stock) enhancement lines; default off

**[Line 140](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L140-L141)** · `QSet<QString> ownedItems() const;`

> Blueprint Tracker. The owned set is a JSON list of names, as Smart
> Citizen stored it.

**[Line 144](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L144)** · `bool toggleOwnedItem(const QString &name); // the new owned state`

> the new owned state

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L145)** · `bool blueprintShowTags() const;            // default off`

> default off

**[Line 147](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L147)** · `bool scanOtherChannels() const; // also scan LIVE/HOTFIX's partner; default on`

> also scan LIVE/HOTFIX's partner; default on

**[Line 149](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/Settings.h#L149-L150)** · `QDateTime blueprintLogWatermark(const QString &channel = {}) const;`

> Newest "Received Blueprint" event a scan consumed, per channel (the
> active one when `channel` is empty); invalid when unset or unreadable.
