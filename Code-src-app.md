# `src/app`

Notes moved out of the source files in `src/app`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`AppController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp)

**[Line 111](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L111)** · `QString AppController::appName() const`

> ── simple properties ─────────────────────────────────────────────────────

**[Line 204](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L204)** · `for (StringEntry &e : strings_->mutableEntries())`

> Re-prefix favourites in memory and on disk (#140).

**[Line 333](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L333)** · `void AppController::setInstallRoot(const QString &root)`

> ── channel, install and language ────────────────────────────────────────

**[Line 372](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L372)** · `saveUserIni(); // the old channel's edits belong to the old user.ini`

> the old channel's edits belong to the old user.ini

**[Line 439](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L439)** · `void AppController::startup()`

> ── startup ───────────────────────────────────────────────────────────────

**[Line 558](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L558)** · `void AppController::reload()`

> ── loading ───────────────────────────────────────────────────────────────

**[Line 611](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L611)** · `const auto repair =`

> Names another localization editor left in the owned set (#372).

**[Line 685](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L685)** · `void AppController::applyToGame()`

> ── applying ──────────────────────────────────────────────────────────────

**[Line 772](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L772)** · `QList<std::pair<QString, int>> cats;`

> Biggest category first, as Counter.most_common orders them.

**[Line 978](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L978)** · `void AppController::extractFromP4k(bool thenGenerate)`

> ── extraction and generation ─────────────────────────────────────────────

**[Line 1100](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L1100)** · `tasks_->run<QString>(`

> The generator writes beside its base.ini; a language's INIs go to its folder.

**[Line 1134](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L1134-L1135)** · `if (installRoot().isEmpty() || channelInstallDir().isEmpty()) {`

> Applying needs the game folder, and Config (where it is set) is hidden
> in Simple mode, so send the user to Advanced rather than do nothing.

**[Line 1147](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L1147-L1148)** · `const QString base = p4kStatus();`

> Without a current base.ini there is nothing to apply over:
> extract it first (which continues into DataForge and generation).

**[Line 1158](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L1158)** · `bool AppController::requestClose()`

> ── closing ───────────────────────────────────────────────────────────────

**[Line 1162](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L1162-L1165)** · `if (tasks_->running()) {`

> Quitting mid-job would hide the window but keep the process alive
> until the job ended (Qt waits for the thread pool on exit). Cancel it
> instead and close once idle; a job that cannot be cancelled (applying)
> finishes its writes first.

**[Line 1199](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L1199)** · `tasks_->cancel(); // a job chained by the cancelled one's 'done'`

> a job chained by the cancelled one's `done`

**[Line 1202](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.cpp#L1202-L1203)** · `QTimer::singleShot(0, this, [this] {`

> Deferred so the finished job's `done`, which runs after this signal,
> can chain another job first.

## [`AppController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h)

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L21-L25)** · `class AppController : public QObject`

> The app's state and every top-level action, exposed to QML as the `App`
> singleton. Ports the orchestration in main_window.py: startup checks,
> loading the strings table, applying to the game, backups, channel and
> language switches, extraction and enhancement generation. Pages call in
> here; nothing in QML touches files.

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L64-L65)** · `struct MainInstance`

> Not default-constructible, so QML uses create() and gets main()'s
> instance instead of making its own.

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L72)** · `static AppController *instance();`

> The instance main() made; QML gets this one.

**[Line 114](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L114)** · `QString p4kStatus() const;       // "fresh", "stale", "missing" or "noarchive"`

> "fresh", "stale", "missing" or "noarchive"

**[Line 115](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L115)** · `QString dataForgeStatus() const; // same values`

> same values

**[Line 117](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L117-L118)** · `Q_INVOKABLE void startup();`

> Startup: install detection, OneDrive warning, base.ini freshness,
> then load; called once the window is up.

**[Line 121](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L121-L122)** · `void reloadFromDisk(const QString &message);`

> Reload after user.ini was replaced on disk: in-memory edits are
> dropped instead of carried over.

**[Line 126](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L126)** · `const QMap<QString, core::blueprints::BlueprintItem> &blueprintMeta() const { return blueprintMeta_; }`

> Blueprint Tracker data, rebuilt on every load.

**[Line 131](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L131-L132)** · `void recomputeOwned();`

> Weaves [Owned] into the loaded strings for the current owned set and
> refreshes the table's Owned column.

**[Line 135](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L135)** · `Q_INVOKABLE QVariantList backups() const; // [{path, name, time}], newest first`

> [{path, name, time}], newest first

**[Line 146](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L146-L147)** · `Q_INVOKABLE void simpleApply();`

> Simple mode's one button: refresh what is stale (base.ini, DataForge),
> generate enhancements, reload, then apply to the game.

**[Line 157](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L157-L159)** · `Q_INVOKABLE bool requestClose();`

> Window close: false when a prompt about unapplied edits is showing;
> QML calls quit() after the user decides. While a job runs, it is
> cancelled (an apply finishes first) and the close resumes once idle.

**[Line 178](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L178)** · `void navigateTo(const QString &page); // ask the shell to show a page ("config", ...)`

> ask the shell to show a page ("config", ...)

**[Line 209](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L209)** · `bool closeWhenIdle_ = false;   // the window was closed while a job ran`

> the window was closed while a job ran

**[Line 210](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/AppController.h#L210)** · `bool simpleRunActive_ = false; // simpleApply() continues into applyToGame()`

> simpleApply() continues into applyToGame()

## [`BlueprintController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/BlueprintController.cpp)

**[Line 141](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/BlueprintController.cpp#L141)** · `if (!mission_.isEmpty() && !missions.contains(mission_))`

> A selection that no longer exists falls back to Any.

**[Line 255](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/BlueprintController.cpp#L255)** · `void BlueprintController::scanLogs()`

> ── log scan ──────────────────────────────────────────────────────────────

**[Line 349](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/BlueprintController.cpp#L349)** · `QString BlueprintController::defaultExportPath(bool csv) const`

> ── import / export ───────────────────────────────────────────────────────

## [`BlueprintController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/BlueprintController.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/BlueprintController.h#L12-L16)** · `class BlueprintController : public QObject`

> The Blueprint Tracker: blueprints the loaded missions can reward, split
> into available and owned, with search and facet filters; owning one
> weaves [Owned] into mission texts. Also scans the game's logs for
> received blueprints and imports/exports the owned list. Ports
> blueprint_tracker_tab.py and its main_window.py handlers.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L1)** · `qt_add_executable(scapp WIN32`

> The executable: C++ view-models exposed to the QML frontend.

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L7-L9)** · `set(SC_APP_MANIFEST "${CMAKE_CURRENT_SOURCE_DIR}/app.manifest")`

> windres does not quote -I paths, so a space anywhere in the source path
> breaks it. Compile the resource in its own object library with no include
> directories and reference the manifest by absolute path.

**[Line 67](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L67)** · `file(GLOB_RECURSE SC_LANGUAGE_FILES CONFIGURE_DEPENDS ${PROJECT_SOURCE_DIR}/resources/languages/*)`

> Bundled data: UI translations, DataForge patches, docs and the tour, read from qrc.

**[Line 92](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L92-L93)** · `set_target_properties(scapp PROPERTIES QT_QMLCACHEGEN_ARGUMENTS "--only-bytecode")`

> QML compiles to bytecode only, not to C++ as well: each page's C++ took as
> long to build as the largest source files, for no difference this UI shows.

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L96)** · `if(NOT WIN32)`

> ── install / deploy ──────────────────────────────────────────────────────

**[Line 98](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L98-L99)** · `include(GNUInstallDirs)`

> Linux and other Unix: a standard FHS layout against the system Qt, for
> distro packages (see packaging/aur/PKGBUILD).

**[Line 106](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L106)** · `set(SC_LICENSE_DIR ${CMAKE_INSTALL_DATADIR}/licenses/${APP_EXE_NAME}`

> zstd, zlib and pugixml are linked in statically, so their licenses ship.

**[Line 116](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L116-L118)** · `install(TARGETS scapp RUNTIME DESTINATION .)`

> Windows: `cmake --install &lt;build&gt; --prefix &lt;dir&gt;` produces a runnable folder: the
> exe, the Qt DLLs, plugins and QML modules windeployqt picks (Qt stays as
> DLLs, which keeps LGPL compliance simple), and the license files.

**[Line 125](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L125)** · `DEPLOY_TOOL_OPTIONS --skip-plugin-types qmltooling`

> The QML debugger plugins are only useful attached to Qt Creator.

**[Line 128](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L128)** · `install(CODE [[set(QT_DEPLOY_BIN_DIR ".")]])`

> The Qt DLLs go beside the exe, not in bin/ (Qt's default).

**[Line 136](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L136)** · `get_filename_component(SC_QT_LICENSE "${QT6_INSTALL_PREFIX}/../../Licenses/LICENSE" ABSOLUTE)`

> Qt's LGPLv3 text ships with the Qt installer, two levels above the kit.

**[Line 144](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/CMakeLists.txt#L144)** · `install(DIRECTORY DESTINATION data)`

> Portable builds keep settings and data in data/ beside the exe.

## [`ConfigController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp)

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L31)** · `QString text(const char *key, const QVariantHash &args = {})`

> QObject::tr would shadow the catalogue lookup inside members.

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L66)** · `QString path = QDir::cleanPath(app().dataForgeDir());`

> The folder holding &lt;channel&gt;\cache\dataforge (which may not exist yet).

**[Line 100](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L100)** · `void ConfigController::setDataDir(const QString &path)`

> ── folders ───────────────────────────────────────────────────────────────

**[Line 123](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L123)** · `Settings &settings = app().settings();`

> Back at the default location: drop the override rather than pin it.

**[Line 199](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L199)** · `void ConfigController::resetUserIni()`

> ── user.ini tools ────────────────────────────────────────────────────────

**[Line 345](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L345)** · `void ConfigController::importIni(const QString &sourceText)`

> ── Import INI ────────────────────────────────────────────────────────────

**[Line 494](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L494)** · `app().saveUserIni(); // table edits not yet saved go in first`

> dict(current); update(auto_add); update(resolutions): current order first.

**[Line 495](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L495)** · `app().saveUserIni(); // table edits not yet saved go in first`

> table edits not yet saved go in first

**[Line 519](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L519)** · `QString ConfigController::defaultSettingsBackupPath() const`

> ── settings backups ──────────────────────────────────────────────────────

**[Line 589](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L589-L590)** · `QSaveFile f(ini.path());`

> Written as-is (no newline conversion) and replaced only once
> complete, so a failed write never leaves a truncated file.

**[Line 627](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.cpp#L627)** · `QVariantList ConfigController::languageSources() const`

> ── language sources ──────────────────────────────────────────────────────

## [`ConfigController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.h#L10-L12)** · `class ConfigController : public QObject`

> The Config page: game install and data folders, user.ini tools (import,
> reset, restore a snapshot, preview), settings backups and preferences.
> Ports config_tab.py plus the matching handlers in main_window.py.

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.h#L49)** · `Q_INVOKABLE void restoreUserIni(); // picks a snapshot through a prompt`

> picks a snapshot through a prompt

**[Line 52](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.h#L52-L55)** · `Q_INVOKABLE void importIni(const QString &source);`

> Import INI from a file path or URL: new keys are added, conflicts are
> published in importConflicts for the QML dialog, which then calls
> finishImport with one resolution per conflict
> ("keep" / "use" / "append" / "prepend" / "custom:&lt;text&gt;").

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.h#L64)** · `Q_INVOKABLE QVariantList languageSources() const; // [{id, name, url, bundled}]`

> Per-language base.ini URL overrides (Map Language File).

**[Line 65](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.h#L65)** · `Q_INVOKABLE QVariantList languageSources() const; // [{id, name, url, bundled}]`

> [{id, name, url, bundled}]

**[Line 71](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ConfigController.h#L71)** · `void importReady(); // conflicts to resolve: open the dialog`

> conflicts to resolve: open the dialog

## [`DocsController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/DocsController.cpp)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/DocsController.cpp#L12)** · `if (name == u"FAQ" || name == u"HELP")`

> About and Legal describe this app and are English only; FAQ and Help have translations.

## [`DocsController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/DocsController.h)

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/DocsController.h#L7-L8)** · `class DocsController : public QObject`

> The About, FAQ, Legal and Help pages: bundled Markdown in the selected
> language (FAQ and Help have translations), English otherwise.

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/DocsController.h#L18)** · `Q_INVOKABLE QString markdown(const QString &name, const QString &language) const;`

> name: "ABOUT", "FAQ", "HELP" or "LEGAL".

## [`EnhancementsController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.cpp)

**[Line 120](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.cpp#L120)** · `QVariantList EnhancementsController::categories() const`

> ── categories and options ────────────────────────────────────────────────

**[Line 285](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.cpp#L285)** · `for (auto it = stagedCategories_.cbegin(); it != stagedCategories_.cend(); ++it)`

> Unsaved category toggles count: generate what the page shows.

**[Line 291](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.cpp#L291)** · `tg::TagConfig &EnhancementsController::config(const QString &category)`

> ── Tag Builder ───────────────────────────────────────────────────────────

## [`EnhancementsController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L13-L17)** · `class EnhancementsController : public QObject`

> The Enhancements page: which enhancement categories are generated and
> merged, the generator's options (mission body fields, stats placement,
> ship names, RS annotations, mission header texts) and the Tag Builder.
> Category toggles and Tag Builder edits are staged here and saved by
> Apply / Save Tag Changes, as on the Python page.

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L69)** · `Q_INVOKABLE QVariantList tagCategories() const; // [{id, label}]`

> ── Tag Builder ──

**[Line 70](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L70)** · `Q_INVOKABLE QVariantList tagCategories() const; // [{id, label}]`

> [{id, label}]

**[Line 75](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L75-L76)** · `Q_INVOKABLE QString option(const QString &category, const QString &field) const;`

> Field names: separator, enclosing, placement, usageSeparator,
> routeArrow, titleSeparator, locationDetail, rankSeparator.

**[Line 79](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L79)** · `Q_INVOKABLE QVariantList choices(const QString &field) const;               // [{key, label}]`

> [{key, label}]

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L80)** · `Q_INVOKABLE bool flag(const QString &category, const QString &field) const; // standardizeHauling, route`

> standardizeHauling, route

**[Line 82](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L82)** · `Q_INVOKABLE QVariantList phraseOptions() const; // [{key, label}] shorten + remove + underline`

> [{key, label}] shorten + remove + underline

**[Line 90](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/EnhancementsController.h#L90)** · `Q_INVOKABLE QVariantList mapping(const QString &category, const QString &kind) const;`

> The Short/Medium/Long texts of a mapped element kind.

## [`ExplorerController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp)

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L34)** · `constexpr std::uint64_t kMaxPreviewBytes = 64ull << 20; // read whole entries up to this size`

> read whole entries up to this size

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L63-L64)** · `std::shared_ptr<ExplorerData> buildData(std::shared_ptr<const engine::p4k::Archive> archive,`

> Builds the tree over the archive's entries and, when given, the
> database's records.

**[Line 144](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L144)** · `bool looksLikeText(std::span<const std::uint8_t> bytes)`

> Text a person would read: valid UTF-8 with no NULs in the first 8 KB.

**[Line 163](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L163)** · `return !decoder.hasError() || n < bytes.size();`

> A cut multi-byte sequence at the end of the sample is not an error.

**[Line 354](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L354)** · `void ExplorerController::openUrl(const QUrl &url)`

> ── open ──────────────────────────────────────────────────────────────────

**[Line 402](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L402)** · `return; // cancelled`

> cancelled

**[Line 464](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L464)** · `void ExplorerController::search(const QString &pattern)`

> ── search ────────────────────────────────────────────────────────────────

**[Line 489](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L489)** · `return; // superseded`

> superseded

**[Line 525](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L525)** · `QString ExplorerController::nodePath(int node) const`

> ── preview ───────────────────────────────────────────────────────────────

**[Line 595](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L595)** · `QString ExplorerController::defaultExtractDir() const`

> ── extract ───────────────────────────────────────────────────────────────

**[Line 738](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.cpp#L738)** · `QString ExplorerController::defaultGameDataPath() const`

> ── game data ─────────────────────────────────────────────────────────────

## [`ExplorerController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.h#L15-L18)** · `class ExplorerController : public QObject`

> The P4K Explorer: browse a Data.p4k (any channel's, or another file),
> search it, preview entries (CryXML as XML, text, or hex), extract a
> selection, browse the DataForge records as XML, and export game data.
> The unp4k features the Python app only used behind the scenes.

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.h#L66)** · `Q_INVOKABLE void open(const QString &path = {});`

> Opens `path`, or the current channel's Data.p4k when empty.

**[Line 75](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.h#L75)** · `Q_INVOKABLE int findNode(const QString &path) const;`

> The node at an archive path (case-insensitive), or -1.

**[Line 77](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.h#L77-L78)** · `Q_INVOKABLE void extract(const QVariantList &nodes, const QUrl &outputDir, bool convertCryXml,`

> Writes the files at or beneath `nodes` under `outputDir`, keeping
> their archive paths. CryXML can be converted to text XML on the way.

**[Line 105](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/ExplorerController.h#L105)** · `std::shared_ptr<std::atomic<quint64>> searchSerial_ = std::make_shared<std::atomic<quint64>>(0);`

> Shared with the search worker, which stops once a newer search starts.

## [`LoadoutController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp)

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L34)** · `QString num(double v, int decimals = 0)`

> 1234.5 -&gt; "1,235"; with decimals, trailing zeros go: "4.6", "11".

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L72)** · `QString signedPercent(double multiplier)`

> 1.1 -&gt; "+10%", 0.9 -&gt; "-10%".

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L87)** · `QString portLabel(const Port &p)`

> "hardpoint_weapon_class2_nose" -&gt; "Weapon Class2 Nose".

**[Line 119](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L119)** · `QString sectionOfType(const QString &t)`

> The page section an item type shows in; "" for the ones it doesn't.

**[Line 156](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L156)** · `if (own == u"armament" && s.item->type != u"WeaponGun") {`

> A turret is armament when it holds guns, utility when it holds tools.

**[Line 194](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L194)** · `loadSaved(); // the user data folder may have moved`

> the user data folder may have moved

**[Line 286](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L286)** · `if (!catalog) { // cancelled, or the build threw`

> cancelled, or the build threw

**[Line 312](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L312)** · `sourcesChanged(); // changed while building`

> changed while building

**[Line 345](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L345)** · `plan_.pips.clear(); // the modes split power differently`

> the modes split power differently

**[Line 385](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L385)** · `const std::vector<Consumer> consumers = core::loadout::consumers(loadout_, plan_);`

> Pips for consumers the loadout no longer has go.

**[Line 423](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L423)** · `QHash<QString, QVariantList> cards;`

> Sections of cards, in page order.

**[Line 451](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L451)** · `QVariantList groups;`

> Damage.

**[Line 479](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L479)** · `const auto three = [](const Damage &d, auto fmt) {`

> Defense.

**[Line 565](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L565-L566)** · `QVariantList rows;`

> The slot, then what its item holds (a gimbal's gun, a rack's missiles,
> a turret's guns), flattened with their depth.

**[Line 701](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.cpp#L701)** · `QString LoadoutController::savedFile() const`

> ── saved loadouts ──────────────────────────────────────────────────────────

## [`LoadoutController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h)

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L18-L22)** · `class LoadoutController : public QObject`

> The Loadout page: pick a ship, see its stock loadout and what it adds up
> to, swap items for ones that fit, split the power, save loadouts. The
> catalog is built off the GUI thread the first time the page shows, and
> again when the game data or the language changes. Figures reach QML
> formatted.

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L29)** · `Q_PROPERTY(QString status READ status NOTIFY statusChanged)`

> "nodata" (no DataForge cache), "loading", "ready" or "idle".

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L31)** · `Q_PROPERTY(bool hasVehicles READ hasVehicles NOTIFY catalogChanged)`

> The cache has the vehicle definitions (caches from before the loadouts don't).

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L33)** · `Q_PROPERTY(QVariantList ships READ ships NOTIFY catalogChanged)`

> [{id, name, manufacturer, size, career, role, ground}], by name.

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L37-L40)** · `Q_PROPERTY(QVariantList sections READ sections NOTIFY loadoutChanged)`

> [{key, title, cards: [card]}]; a card: {path, rows: [row]}, its slot
> first and then what the item holds; a row: {path, label, size, editable,
> depth, item: {id, name, maker, size, grade, cls, stats: [{label, value}]}
> or null}.

**[Line 43](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L43)** · `Q_PROPERTY(QVariantList power READ power NOTIFY loadoutChanged)`

> [{key, label, category, min, max, pips}].

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L47)** · `Q_PROPERTY(QStringList saved READ saved NOTIFY savedChanged)`

> Names of this ship's saved loadouts.

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L69)** · `Q_INVOKABLE QVariantList compatibleItems(const QString &path) const;`

> Items that fit the slot: [{id, name, maker, size, grade, cls, summary, current}].

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L78)** · `Q_INVOKABLE QString travelTime(double gigametres) const;`

> Quantum travel time over `gigametres`, spool included: "2 min 5 s".

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L80-L81)** · `Q_INVOKABLE QVariantMap engage(const QString &targetShipId) const;`

> This loadout's sustained fire against another ship's stock loadout:
> {target, shieldTime, killTime, deflected}.

**[Line 84](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LoadoutController.h#L84)** · `Q_INVOKABLE void extractGameData();`

> Re-extracts the DataForge cache (for a missing or pre-loadout one).

## [`LogModel.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LogModel.h)

**[Line 8](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LogModel.h#L8-L9)** · `class LogModel : public QAbstractListModel`

> The Log page: the session's log lines (the last 2,000 at or above the
> chosen level), live as they are logged. Ports log_tab.py.

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LogModel.h#L49)** · `QList<Line> all_;     // everything since the last clear (bounded)`

> everything since the last clear (bounded)

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/LogModel.h#L50)** · `QList<Line> visible_; // at or above minLevel_`

> at or above minLevel_

## [`MissionsController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp)

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp#L27)** · `QString slotLabel(const QString &name)`

> "PickupLocation" -&gt; "Pickup Location", "Destination1" -&gt; "Destination 1".

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp#L47)** · `QString currencyName(const QString &currency)`

> What the game shows for a record's currencyType.

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp#L53)** · `constexpr int kPlacesShown = 300;`

> Places listed per location in the details; the rest are counted.

**[Line 140](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp#L140)** · `if (!catalog) { // cancelled, or the build threw`

> cancelled, or the build threw

**[Line 151](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp#L151)** · `sourcesChanged(); // changed while building`

> changed while building

**[Line 304](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp#L304)** · `const QString label = p.address.isEmpty() || p.address == p.name ? p.name`

> The address usually says more ("Gundo" -&gt; "Gundo around Daymar").

**[Line 318](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.cpp#L318)** · `const QLocale locale;`

> "+1,000  Covalex · Courier", success and the rest apart.

## [`MissionsController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L15-L19)** · `class MissionsController : public QObject`

> The Missions page: every mission and contract in the DataForge cache with
> its description, contractor, payout and possible locations, searchable and
> filtered by type, system and payout. The catalog is built off the GUI
> thread the first time the page shows, and again when the game data or the
> language changes.

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L26)** · `Q_PROPERTY(QString status READ status NOTIFY statusChanged)`

> "nodata" (no DataForge cache), "loading" or "ready".

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L36)** · `Q_PROPERTY(QString payout READ payout WRITE setPayout NOTIFY filtersChanged)`

> "", "fixed" or "calculated".

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L38)** · `Q_PROPERTY(QString sort READ sort WRITE setSort NOTIFY filtersChanged)`

> "title", "payout_high" or "payout_low".

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L66)** · `Q_INVOKABLE QVariantMap details(int mission) const;`

> One mission's details for the side panel (`mission` is a row's index).

**[Line 69](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L69)** · `Q_INVOKABLE void extractGameData();`

> Re-extracts the DataForge cache (for a missing or pre-catalog one).

**[Line 81](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L81)** · `QString sourceKey() const;`

> What the catalog is built from; a change means a rebuild.

**[Line 93](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/MissionsController.h#L93)** · `QString builtKey_; // sourceKey() of catalog_ or of the build under way`

> sourceKey() of catalog_ or of the build under way

## [`P4kTreeModel.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.cpp)

**[Line 93](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.cpp#L93)** · `if (folder ? n.size == 0 && n.files > 0 : data_->isRecord(n.item))`

> Records (and folders holding only records) have no stored size.

## [`P4kTreeModel.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.h)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.h#L14-L18)** · `struct ExplorerData`

> What the P4K Explorer browses: an open archive, optionally its DataForge
> database, and the tree over both. Items [0, archiveItems) are archive
> entries; the rest are DataForge records, listed as a virtual
> "&lt;dcb&gt; (records)/libs/foundry/records/..." folder beside the .dcb.
> Immutable once built, so worker threads can share it.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.h#L23)** · `std::string dcbName;                  // "Data/Game2.dcb"`

> "Data/Game2.dcb"

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.h#L24)** · `std::vector<std::string> recordPaths; // full virtual paths (the tree views into these)`

> full virtual paths (the tree views into these)

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.h#L25)** · `std::vector<std::uint32_t> records;   // record index per virtual item`

> record index per virtual item

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.h#L31)** · `std::string_view recordPath(std::uint32_t item) const;`

> The record's own path ("libs/foundry/records/...").

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/P4kTreeModel.h#L35-L36)** · `class P4kTreeModel : public QAbstractItemModel`

> The explorer's tree for QML's TreeView: name, size, compressed size and
> method/encryption per node. The node id is the index's internal id.

## [`PromptService.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.cpp)

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.cpp#L80)** · `QTimer::singleShot(0, this, [this] {`

> Let QML close the dialog before the next one opens.

## [`PromptService.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h)

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L12-L14)** · `class PromptService : public QObject`

> Message boxes for C++ flows. A flow calls ask() with a callback and
> carries on there; QML's PromptHost shows `current` and calls answer().
> Prompts queue, so two flows never stack dialogs on each other.

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L32)** · `QString detail;      // optional monospace block (paths, error text)`

> optional monospace block (paths, error text)

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L33)** · `QStringList buttons; // empty: a single OK`

> empty: a single OK

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L35)** · `QString checkbox;    // optional "don't ask again" style checkbox`

> optional "don't ask again" style checkbox

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L36)** · `QStringList choices; // optional list to pick from (answered as 'choice')`

> optional list to pick from (answered as `choice`)

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L39-L40)** · `using Answer = std::function<void(int button, bool checked, int choice)>;`

> button: the index pressed (-1 when dismissed); checked: the checkbox;
> choice: index into `choices`, or -1.

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L46)** · `void info(const QString &title, const QString &text, const QString &detail = {});`

> Shorthands.

**[Line 50](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/PromptService.h#L50)** · `void confirm(const QString &title, const QString &text, std::function<void()> yes,`

> Yes / No; `yes` runs on Yes only.

## [`StringTableModel.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L9-L12)** · `class StringTableModel : public QAbstractTableModel`

> The String Editor's table: every entry, filtered and sorted into rows.
> Owns the entries; App reads them back for saving and applying. Filters
> are properties the QML filter row binds to; any change re-filters and
> keeps the current row selected by key when it survives.

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L44)** · `KindRole, // "star", "order", "owned", "status" or "text"`

> "star", "order", "owned", "status" or "text"

**[Line 49](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L49-L50)** · `void setEntries(QList<core::StringEntry> entries, core::IniMap defaults);`

> Replaces everything (after a load). Entry order is the table's
> natural order.

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L59)** · `void refreshAll();`

> Re-reads every row after entries changed in place.

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L99)** · `Q_INVOKABLE void sortBy(int column); // a header click: toggles the direction on the same column`

> a header click: toggles the direction on the same column

**[Line 103](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L103)** · `Q_INVOKABLE QString effectiveValue(int row) const; // custom, else current`

> custom, else current

**[Line 109](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L109)** · `Q_INVOKABLE void resetRow(int row); // back to the merged baseline`

> back to the merged baseline

**[Line 119](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L119)** · `void edited();                // a user change: the Apply button lights up`

> a user change: the Apply button lights up

**[Line 120](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L120)** · `void rowsRelaid(int keepRow); // after a filter/sort; keepRow is the selected key's new row or -1`

> after a filter/sort; keepRow is the selected key's new row or -1

**[Line 135](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L135)** · `QList<int> rows_;       // entry indices, in display order`

> entry indices, in display order

**[Line 136](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/StringTableModel.h#L136)** · `QHash<int, int> rowOf_; // entry index -> row`

> entry index -&gt; row

## [`TaskRunner.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.cpp)

**[Line 64](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.cpp#L64-L65)** · `if (current_ || pending_.empty())`

> A `done` that queues two jobs starts the first itself; the call after
> `done` must not start the second alongside it.

**[Line 71](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.cpp#L71-L72)** · `QPointer<TaskRunner> self(this);`

> Results are posted to the application object, not to `self`: reading a
> QPointer on the worker races this object's destruction.

## [`TaskRunner.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.h)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.h#L14-L18)** · `class TaskRunner : public QObject`

> Runs long jobs (extraction, generation, loading, applying) on the thread
> pool, one at a time in submission order, and publishes their progress
> for the single progress overlay in QML. Replaces the Python app's eight
> QThread workers: a job is a plain function, cancellation is a flag it
> polls, and its result comes back on the GUI thread.

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.h#L35)** · `class Job`

> What a job sees: progress reporting and the cancel flag.

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.h#L54-L55)** · `template <class Result>`

> Queues `work` to run off the GUI thread; `done` then gets its result on
> the GUI thread (not called if this object is gone).

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.h#L80)** · `void cancelAll();`

> Drops the queued jobs and cancels the current one (if it can be).

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TaskRunner.h#L87)** · `void failed(const QString &title, const QString &message);`

> The job threw; `done` still ran, with a default-constructed result.

## [`TutorialController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TutorialController.cpp)

**[Line 68](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TutorialController.cpp#L68)** · `load(); // re-read, so a language switch shows in a replay`

> re-read, so a language switch shows in a replay

## [`TutorialController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TutorialController.h)

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TutorialController.h#L7-L11)** · `class TutorialController : public QObject`

> The guided tour's steps and progress. Steps come from :/tutorial.json
> (page, spotlight target, side, copy), with a language's
> tutorial.&lt;id&gt;.title / .description overriding the copy. QML draws the
> coach marks; this only sequences them. Ports TutorialTour and
> MainWindow's tutorial bookkeeping.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TutorialController.h#L30)** · `Q_INVOKABLE bool shouldAutoStart() const;`

> On a version's first launch, unless disabled or in Simple mode.

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/TutorialController.h#L39)** · `void finished(bool completed);`

> Finish or Skip; either way the tour counts as seen for this version.

## [`UpdateController.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/UpdateController.cpp)

**[Line 92](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/UpdateController.cpp#L92)** · `const bool canInstall = check.installer.has_value() && !identity::kPortable;`

> Installers are for installed builds; a portable build updates by hand.

**[Line 149](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/UpdateController.cpp#L149)** · `const QStringList args{QStringLiteral("/SILENT"), QStringLiteral("/NORESTART"),`

> /AUTOUPDATE=1 makes the installer relaunch the app when it is done.

## [`UpdateController.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/UpdateController.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/UpdateController.h#L10-L12)** · `class UpdateController : public QObject`

> The in-app update check against the configured GitHub repository, and
> the download and silent run of a newer release's installer. Owned by
> App; QML reaches it as App.updates.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/UpdateController.h#L24)** · `bool enabled() const;`

> False when this build has no update repository configured.

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/UpdateController.h#L26-L27)** · `Q_INVOKABLE void check(bool interactive);`

> `interactive` reports "up to date" and failures too; the startup check
> only speaks up when a newer release exists.

## [`WindowLayout.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.cpp)

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.cpp#L33-L34)** · `const QStringList parts = app().settings().value(kWindowGeometryKey).toString().split(u',');`

> "x,y,width,height,maximized"; anything else (e.g. Smart Citizen's
> saveGeometry() bytes) reads as never saved.

**[Line 67](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.cpp#L67)** · `const QJsonDocument doc =`

> A JSON list, as Smart Citizen stores it; malformed reads as never set.

## [`WindowLayout.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.h#L10-L11)** · `class WindowLayout : public QObject`

> Machine-local sizes: the window's geometry and the String Editor's column
> widths. Owned by App; QML reaches it as App.windowLayout.

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.h#L21)** · `Q_INVOKABLE QVariantMap windowGeometry() const;`

> {x, y, width, height, maximized}, empty if never saved.

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.h#L24)** · `Q_INVOKABLE QVariantList columnWidths() const;`

> -1 = the default for that column; empty if never resized.

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/WindowLayout.h#L27)** · `Q_INVOKABLE void resetWindowProportions();`

> Asks, then forgets both and signals windowProportionsReset().

## [`app.rc.in`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/app.rc.in)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/app.rc.in#L1-L2)** · `1 24 "@SC_APP_MANIFEST@"`

> Generated into the build tree by CMake (see src/app/CMakeLists.txt).
> 1 = CREATEPROCESS_MANIFEST_RESOURCE_ID, 24 = RT_MANIFEST

## [`main.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/main.cpp)

**[Line 21](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/main.cpp#L21)** · `QGuiApplication::setDesktopFileName(QString::fromLatin1(core::identity::kExeName));`

> Matches the installed .desktop file, so Wayland shells pair the window with it.

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/main.cpp#L27)** · `QString screenshot, screenshotPage;`

> --screenshot &lt;file.png&gt; [page]: render the window and exit (docs, checks).

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/main.cpp#L47)** · `const bool loadOnly = args.contains(QStringLiteral("--load"));`

> --load: read the cached strings without the startup prompts (with --screenshot).

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/main.cpp#L51)** · `QString explorerPath;`

> --explorer &lt;archive path&gt;: open the P4K Explorer at that file or folder.

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/main.cpp#L58)** · `int tourStep = -1;`

> --tour [n]: start the guided tour, n steps in (with --screenshot).

**[Line 84](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/main.cpp#L84)** · `auto *poll = new QTimer(&app);`

> Shoot once no job has run for a second (at most two minutes in).
