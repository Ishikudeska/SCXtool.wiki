# Notes: `src/app`

The comments that used to sit in the source files of `src/app`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/app`](Code-src-app).

## `app.manifest`

**[Line 6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/app.manifest#L6)** · above `<longPathAware xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">true</longPathAware>`

DataForge cache paths can exceed MAX\_PATH under a deep user folder.

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/app.manifest#L13)** · above `<supportedOS Id="{8e0f7a12-bfb3-4fe8-b9a5-48fd50a15a9a}"/>`

Windows 10 and 11

## `app.rc.in`

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/app.rc.in#L1-L2)** · above `1 24 "@SC_APP_MANIFEST@"`

Generated into the build tree by CMake (see src/app/CMakeLists.txt). 1 = CREATEPROCESS\_MANIFEST\_RESOURCE\_ID, 24 = RT\_MANIFEST

**[Line 5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/app.rc.in#L5)** · above `IDI_ICON1 ICON "@SC_APP_ICON@"`

Qt uses IDI\_ICON1 as the default window and taskbar icon.

## `AppController.cpp`

Sections: simple properties · channel, install and language · startup · loading · applying · extraction and generation · closing

### simple properties

**[Line 204](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L204)** · in `AppController::setFavoritePrefix`, above `for (StringEntry &e : strings_->mutableEntries())`

Re-prefix favourites in memory and on disk (#140).

### channel, install and language

**[Line 372](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L372)** · in `AppController::setChannel`, on `saveUserIni();`

the old channel's edits belong to the old user.ini

### loading

**[Line 611](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L611)** · in `AppController::loadEntries`, above `const auto repair =`

Names another localization editor left in the owned set (#372).

### applying

**[Line 772](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L772)** · in `AppController::applyToGame`, above `QList<std::pair<QString, int>> cats;`

Biggest category first, as Counter.most\_common orders them.

### extraction and generation

**[Line 1100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L1100)** · in `AppController::generateEnhancements`, above `tasks_->run<QString>(`

The generator writes beside its base.ini; a language's INIs go to its folder.

**[Lines 1134–1135](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L1134-L1135)** · in `AppController::simpleApply`, above `if (installRoot().isEmpty() || channelInstallDir().isEmpty()) {`

Applying needs the game folder, and Config (where it is set) is hidden in Simple mode, so send the user to Advanced rather than do nothing.

**[Lines 1147–1148](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L1147-L1148)** · in `AppController::simpleApply`, above `const QString base = p4kStatus();`

Without a current base.ini there is nothing to apply over: extract it first (which continues into DataForge and generation).

### closing

**[Lines 1162–1165](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L1162-L1165)** · in `AppController::requestClose`, above `if (tasks_->running()) {`

Quitting mid-job would hide the window but keep the process alive until the job ended (Qt waits for the thread pool on exit). Cancel it instead and close once idle; a job that cannot be cancelled (applying) finishes its writes first.

**[Line 1199](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L1199)** · in `AppController::onTasksRunningChanged`, on `tasks_->cancel();`

a job chained by the cancelled one's `done`

**[Lines 1202–1203](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.cpp#L1202-L1203)** · in `AppController::onTasksRunningChanged`, above `QTimer::singleShot(0, this, [this] {`

Deferred so the finished job's `done`, which runs after this signal, can chain another job first.

## `AppController.h`

**[Lines 21–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L21-L24)** · above `class AppController : public QObject`

The app's state and every top-level action, exposed to QML as the `App` singleton: startup checks, loading the strings table, applying to the game, backups, channel and language switches, extraction and enhancement generation. Pages call in here; nothing in QML touches files.

**[Lines 63–64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L63-L64)** · in `class AppController`, above `struct MainInstance`

Not default-constructible, so QML uses create() and gets main()'s instance instead of making its own.

**[Line 71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L71)** · in `class AppController`, above `static AppController *instance();`

The instance main() made; QML gets this one.

In `class AppController`:

| Line | Code | Note |
|---|---|---|
| [113](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L113) | `QString p4kStatus() const;` | "fresh", "stale", "missing" or "noarchive" |
| [114](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L114) | `QString dataForgeStatus() const;` | same values |

**[Lines 116–117](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L116-L117)** · in `class AppController`, above `Q_INVOKABLE void startup();`

Startup: install detection, OneDrive warning, base.ini freshness, then load; called once the window is up.

**[Lines 120–121](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L120-L121)** · in `class AppController`, above `void reloadFromDisk(const QString &message);`

Reload after user.ini was replaced on disk: in-memory edits are dropped instead of carried over.

**[Line 125](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L125)** · in `class AppController`, above `const QMap<QString, core::blueprints::BlueprintItem> &blueprintMeta() const { return blueprintMeta_; }`

Blueprint Tracker data, rebuilt on every load.

**[Lines 130–131](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L130-L131)** · in `class AppController`, above `void recomputeOwned();`

Weaves \[Owned\] into the loaded strings for the current owned set and refreshes the table's Owned column.

**[Line 134](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L134)** · in `class AppController`, on `Q_INVOKABLE QVariantList backups() const;`

\[{path, name, time}\], newest first

**[Lines 145–146](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L145-L146)** · in `class AppController`, above `Q_INVOKABLE void simpleApply();`

Simple mode's one button: refresh what is stale (base.ini, DataForge), generate enhancements, reload, then apply to the game.

**[Lines 156–158](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L156-L158)** · in `class AppController`, above `Q_INVOKABLE bool requestClose();`

Window close: false when a prompt about unapplied edits is showing; QML calls quit() after the user decides. While a job runs, it is cancelled (an apply finishes first) and the close resumes once idle.

**[Line 177](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L177)** · in `class AppController`, on `void navigateTo(const QString &page);`

ask the shell to show a page ("config", ...)

In `class AppController`:

| Line | Code | Note |
|---|---|---|
| [208](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L208) | `bool closeWhenIdle_ = false;` | the window was closed while a job ran |
| [209](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/AppController.h#L209) | `bool simpleRunActive_ = false;` | simpleApply() continues into applyToGame() |

## `BlueprintController.cpp`

Sections: log scan · import / export

**[Line 141](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/BlueprintController.cpp#L141)** · in `BlueprintController::rebuild`, above `if (!mission_.isEmpty() && !missions.contains(mission_))`

A selection that no longer exists falls back to Any.

## `BlueprintController.h`

**[Lines 12–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/BlueprintController.h#L12-L15)** · above `class BlueprintController : public QObject`

The Blueprint Tracker: blueprints the loaded missions can reward, split into available and owned, with search and facet filters; owning one weaves \[Owned\] into mission texts. Also scans the game's logs for received blueprints and imports/exports the owned list.

## `CMakeLists.txt`

Sections: install / deploy

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L1)** · above `qt_add_executable(scapp WIN32`

The executable: C++ view-models exposed to the QML frontend.

**[Lines 7–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L7-L9)** · above `set(SC_APP_MANIFEST "${CMAKE_CURRENT_SOURCE_DIR}/app.manifest")`

windres does not quote -I paths, so a space anywhere in the source path breaks it. Compile the resource in its own object library with no include directories and reference the manifest by absolute path.

**[Line 11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L11)** · above `set(SC_APP_ICON "${PROJECT_SOURCE_DIR}/resources/icon/app.ico")`

Built from the SVGs beside it by tools/icon/build\_ico.py.

**[Line 71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L71)** · above `file(GLOB_RECURSE SC_LANGUAGE_FILES CONFIGURE_DEPENDS ${PROJECT_SOURCE_DIR}/resources/languages/*)`

Bundled data: UI translations, DataForge patches, docs and the tour, read from qrc.

**[Lines 96–97](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L96-L97)** · above `set_target_properties(scapp PROPERTIES QT_QMLCACHEGEN_ARGUMENTS "--only-bytecode")`

QML compiles to bytecode only, not to C++ as well: each page's C++ took as long to build as the largest source files, for no difference this UI shows.

### install / deploy

**[Lines 102–103](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L102-L103)** · above `include(GNUInstallDirs)`

Linux and other Unix: a standard FHS layout against the system Qt, for distro packages (see packaging/aur/PKGBUILD).

**[Line 110](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L110)** · above `set(SC_ICON_DIR ${CMAKE_INSTALL_DATADIR}/icons/hicolor)`

The .desktop file's Icon= names this; app-small.svg is the 16-32 px design.

**[Line 118](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L118)** · above `set(SC_LICENSE_DIR ${CMAKE_INSTALL_DATADIR}/licenses/${APP_EXE_NAME}`

zstd, zlib and pugixml are linked in statically, so their licenses ship.

**[Lines 128–130](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L128-L130)** · above `install(TARGETS scapp RUNTIME DESTINATION .)`

Windows: `cmake --install <build> --prefix <dir>` produces a runnable folder: the exe, the Qt DLLs, plugins and QML modules windeployqt picks (Qt stays as DLLs, which keeps LGPL compliance simple), and the license files.

**[Line 137](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L137)** · above `DEPLOY_TOOL_OPTIONS --skip-plugin-types qmltooling`

The QML debugger plugins are only useful attached to Qt Creator.

**[Line 140](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L140)** · above `install(CODE [[set(QT_DEPLOY_BIN_DIR ".")]])`

The Qt DLLs go beside the exe, not in bin/ (Qt's default).

**[Line 148](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L148)** · above `get_filename_component(SC_QT_LICENSE "${QT6_INSTALL_PREFIX}/../../Licenses/LICENSE" ABSOLUTE)`

Qt's LGPLv3 text ships with the Qt installer, two levels above the kit.

**[Line 156](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/CMakeLists.txt#L156)** · above `install(DIRECTORY DESTINATION data)`

Portable builds keep settings and data in data/ beside the exe.

## `ConfigController.cpp`

Sections: folders · user.ini tools · Import INI · settings backups · language sources

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.cpp#L31)** · above `QString text(const char *key, const QVariantHash &args = {})`

QObject::tr would shadow the catalogue lookup inside members.

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.cpp#L66)** · in `ConfigController::dataForgeBase`, above `QString path = QDir::cleanPath(app().dataForgeDir());`

The folder holding &lt;channel>\\cache\\dataforge (which may not exist yet).

### folders

**[Line 123](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.cpp#L123)** · in `ConfigController::setDataDir`, above `Settings &settings = app().settings();`

Back at the default location: drop the override rather than pin it.

### Import INI

**[Line 494](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.cpp#L494)** · in `ConfigController::writeImport`, above `app().saveUserIni();`

dict(current); update(auto\_add); update(resolutions): current order first.

**[Line 495](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.cpp#L495)** · in `ConfigController::writeImport`, on `app().saveUserIni();`

table edits not yet saved go in first

### settings backups

**[Lines 589–590](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.cpp#L589-L590)** · in `ConfigController::importSettings`, above `QSaveFile f(ini.path());`

Written as-is (no newline conversion) and replaced only once complete, so a failed write never leaves a truncated file.

## `ConfigController.h`

**[Lines 10–11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.h#L10-L11)** · above `class ConfigController : public QObject`

The Config page: game install and data folders, user.ini tools (import, reset, restore a snapshot, preview), settings backups and preferences.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.h#L48)** · in `class ConfigController`, on `Q_INVOKABLE void restoreUserIni();`

picks a snapshot through a prompt

**[Lines 51–54](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.h#L51-L54)** · in `class ConfigController`, above `Q_INVOKABLE void importIni(const QString &source);`

Import INI from a file path or URL: new keys are added, conflicts are published in importConflicts for the QML dialog, which then calls finishImport with one resolution per conflict ("keep" / "use" / "append" / "prepend" / "custom:&lt;text>").

**[Line 63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.h#L63)** · in `class ConfigController`, above `Q_INVOKABLE QVariantList languageSources() const;`

Per-language base.ini URL overrides (Map Language File).

**[Line 64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.h#L64)** · in `class ConfigController`, on `Q_INVOKABLE QVariantList languageSources() const;`

\[{id, name, url, bundled}\]

**[Line 70](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ConfigController.h#L70)** · in `class ConfigController`, on `void importReady();`

conflicts to resolve: open the dialog

## `DocsController.cpp`

**[Line 12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/DocsController.cpp#L12)** · in `DocsController::markdown`, above `if (name == u"FAQ" || name == u"HELP")`

About and Legal describe this app and are English only; FAQ and Help have translations.

## `DocsController.h`

**[Lines 7–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/DocsController.h#L7-L8)** · above `class DocsController : public QObject`

The About, FAQ, Legal and Help pages: bundled Markdown in the selected language (FAQ and Help have translations), English otherwise.

**[Line 18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/DocsController.h#L18)** · in `class DocsController`, above `Q_INVOKABLE QString markdown(const QString &name, const QString &language) const;`

name: "ABOUT", "FAQ", "HELP" or "LEGAL".

## `EnhancementsController.cpp`

Sections: categories and options · Tag Builder

### categories and options

**[Line 285](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.cpp#L285)** · in `EnhancementsController::generate`, above `for (auto it = stagedCategories_.cbegin(); it != stagedCategories_.cend(); ++it)`

Unsaved category toggles count: generate what the page shows.

## `EnhancementsController.h`

Sections: Tag Builder

**[Lines 13–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.h#L13-L17)** · above `class EnhancementsController : public QObject`

The Enhancements page: which enhancement categories are generated and merged, the generator's options (mission body fields, stats placement, ship names, RS annotations, mission header texts) and the Tag Builder. Category toggles and Tag Builder edits are staged here and saved by Apply / Save Tag Changes, as on the Python page.

### Tag Builder

**[Line 70](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.h#L70)** · in `class EnhancementsController`, on `Q_INVOKABLE QVariantList tagCategories() const;`

\[{id, label}\]

**[Lines 75–76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.h#L75-L76)** · in `class EnhancementsController`, above `Q_INVOKABLE QString option(const QString &category, const QString &field) const;`

Field names: separator, enclosing, placement, usageSeparator, routeArrow, titleSeparator, locationDetail, rankSeparator.

In `class EnhancementsController`:

| Line | Code | Note |
|---|---|---|
| [79](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.h#L79) | `Q_INVOKABLE QVariantList choices(const QString &field) const;` | \[{key, label}\] |
| [80](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.h#L80) | `Q_INVOKABLE bool flag(const QString &category, const QString &field) const;` | standardizeHauling, route |

**[Line 82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.h#L82)** · in `class EnhancementsController`, on `Q_INVOKABLE QVariantList phraseOptions() const;`

\[{key, label}\] shorten + remove + underline

**[Line 90](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/EnhancementsController.h#L90)** · in `class EnhancementsController`, above `Q_INVOKABLE QVariantList mapping(const QString &category, const QString &kind) const;`

The Short/Medium/Long texts of a mapped element kind.

## `ExplorerController.cpp`

Sections: open · search · preview · extract · game data

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.cpp#L34)** · on `constexpr std::uint64_t kMaxPreviewBytes = 64ull << 20;`

read whole entries up to this size

**[Lines 63–64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.cpp#L63-L64)** · above `std::shared_ptr<ExplorerData> buildData(std::shared_ptr<const engine::p4k::Archive> archive,`

Builds the tree over the archive's entries and, when given, the database's records.

**[Line 144](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.cpp#L144)** · above `bool looksLikeText(std::span<const std::uint8_t> bytes)`

Text a person would read: valid UTF-8 with no NULs in the first 8 KB.

**[Line 163](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.cpp#L163)** · in `looksLikeText`, above `return !decoder.hasError() || n < bytes.size();`

A cut multi-byte sequence at the end of the sample is not an error.

### open

**[Line 402](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.cpp#L402)** · in `ExplorerController::open`, on `return;`

cancelled

### search

**[Line 489](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.cpp#L489)** · in `ExplorerController::search`, on `return;`

superseded

## `ExplorerController.h`

**[Lines 15–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.h#L15-L18)** · above `class ExplorerController : public QObject`

The P4K Explorer: browse a Data.p4k (any channel's, or another file), search it, preview entries (CryXML as XML, text, or hex), extract a selection, browse the DataForge records as XML, and export game data. The unp4k features the Python app only used behind the scenes.

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.h#L66)** · in `class ExplorerController`, above `Q_INVOKABLE void open(const QString &path = {});`

Opens `path`, or the current channel's Data.p4k when empty.

**[Line 75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.h#L75)** · in `class ExplorerController`, above `Q_INVOKABLE int findNode(const QString &path) const;`

The node at an archive path (case-insensitive), or -1.

**[Lines 77–78](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.h#L77-L78)** · in `class ExplorerController`, above `Q_INVOKABLE void extract(const QVariantList &nodes, const QUrl &outputDir, bool convertCryXml,`

Writes the files at or beneath `nodes` under `outputDir`, keeping their archive paths. CryXML can be converted to text XML on the way.

**[Line 105](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/ExplorerController.h#L105)** · in `class ExplorerController`, above `std::shared_ptr<std::atomic<quint64>> searchSerial_ = std::make_shared<std::atomic<quint64>>(0);`

Shared with the search worker, which stops once a newer search starts.

## `LoadoutController.cpp`

Sections: saved loadouts

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L34)** · above `QString num(double v, int decimals = 0)`

1234.5 -> "1,235"; with decimals, trailing zeros go: "4.6", "11".

**[Line 72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L72)** · above `QString signedPercent(double multiplier)`

1.1 -> "+10%", 0.9 -> "-10%".

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L87)** · above `QString portLabel(const Port &p)`

"hardpoint\_weapon\_class2\_nose" -> "Weapon Class2 Nose".

**[Line 119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L119)** · above `QString sectionOfType(const QString &t)`

The page section an item type shows in; "" for the ones it doesn't.

**[Line 156](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L156)** · in `sectionOf`, above `if (own == u"armament" && s.item->type != u"WeaponGun") {`

A turret is armament when it holds guns, utility when it holds tools.

**[Line 194](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L194)** · in `LoadoutController::LoadoutController`, on `loadSaved();`

the user data folder may have moved

**[Line 286](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L286)** · in `LoadoutController::build`, on `if (!catalog) {`

cancelled, or the build threw

**[Line 312](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L312)** · in `LoadoutController::build`, on `sourcesChanged();`

changed while building

**[Line 345](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L345)** · in `LoadoutController::setNav`, on `plan_.pips.clear();`

the modes split power differently

**[Line 385](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L385)** · in `LoadoutController::refresh`, above `const std::vector<Consumer> consumers = core::loadout::consumers(loadout_, plan_);`

Pips for consumers the loadout no longer has go.

**[Line 423](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L423)** · in `LoadoutController::refresh`, above `QHash<QString, QVariantList> cards;`

Sections of cards, in page order.

**[Line 451](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L451)** · in `LoadoutController::refresh`, above `QVariantList groups;`

Damage.

**[Line 479](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L479)** · in `LoadoutController::refresh`, above `const auto three = [](const Damage &d, auto fmt) {`

Defense.

**[Lines 565–566](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.cpp#L565-L566)** · in `LoadoutController::card`, above `QVariantList rows;`

The slot, then what its item holds (a gimbal's gun, a rack's missiles, a turret's guns), flattened with their depth.

## `LoadoutController.h`

**[Lines 18–22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L18-L22)** · above `class LoadoutController : public QObject`

The Loadout page: pick a ship, see its stock loadout and what it adds up to, swap items for ones that fit, split the power, save loadouts. The catalog is built off the GUI thread the first time the page shows, and again when the game data or the language changes. Figures reach QML formatted.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L29)** · in `class LoadoutController`, above `Q_PROPERTY(QString status READ status NOTIFY statusChanged)`

"nodata" (no DataForge cache), "loading", "ready" or "idle".

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L31)** · in `class LoadoutController`, above `Q_PROPERTY(bool hasVehicles READ hasVehicles NOTIFY catalogChanged)`

The cache has the vehicle definitions (caches from before the loadouts don't).

**[Line 33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L33)** · in `class LoadoutController`, above `Q_PROPERTY(QVariantList ships READ ships NOTIFY catalogChanged)`

\[{id, name, manufacturer, size, career, role, ground}\], by name.

**[Lines 37–40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L37-L40)** · in `class LoadoutController`, above `Q_PROPERTY(QVariantList sections READ sections NOTIFY loadoutChanged)`

\[{key, title, cards: \[card\]}\]; a card: {path, rows: \[row\]}, its slot first and then what the item holds; a row: {path, label, size, editable, depth, item: {id, name, maker, size, grade, cls, stats: \[{label, value}\]} or null}.

**[Line 43](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L43)** · in `class LoadoutController`, above `Q_PROPERTY(QVariantList power READ power NOTIFY loadoutChanged)`

\[{key, label, category, min, max, pips}\].

**[Line 47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L47)** · in `class LoadoutController`, above `Q_PROPERTY(QStringList saved READ saved NOTIFY savedChanged)`

Names of this ship's saved loadouts.

**[Line 69](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L69)** · in `class LoadoutController`, above `Q_INVOKABLE QVariantList compatibleItems(const QString &path) const;`

Items that fit the slot: \[{id, name, maker, size, grade, cls, summary, current}\].

**[Line 78](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L78)** · in `class LoadoutController`, above `Q_INVOKABLE QString travelTime(double gigametres) const;`

Quantum travel time over `gigametres`, spool included: "2 min 5 s".

**[Lines 80–81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L80-L81)** · in `class LoadoutController`, above `Q_INVOKABLE QVariantMap engage(const QString &targetShipId) const;`

This loadout's sustained fire against another ship's stock loadout: {target, shieldTime, killTime, deflected}.

**[Line 84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LoadoutController.h#L84)** · in `class LoadoutController`, above `Q_INVOKABLE void extractGameData();`

Re-extracts the DataForge cache (for a missing or pre-loadout one).

## `LogModel.h`

**[Lines 8–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LogModel.h#L8-L9)** · above `class LogModel : public QAbstractListModel`

The Log page: the session's log lines (the last 2,000 at or above the chosen level), live as they are logged.

In `class LogModel`:

| Line | Code | Note |
|---|---|---|
| [49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LogModel.h#L49) | `QList<Line> all_;` | everything since the last clear (bounded) |
| [50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/LogModel.h#L50) | `QList<Line> visible_;` | at or above minLevel\_ |

## `main.cpp`

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/main.cpp#L22)** · in `main`, above `QGuiApplication::setDesktopFileName(QString::fromLatin1(core::identity::kExeName));`

Matches the installed .desktop file, so Wayland shells pair the window with it.

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/main.cpp#L28)** · in `main`, above `QString screenshot, screenshotPage;`

--screenshot &lt;file.png> \[page\]: render the window and exit (docs, checks).

**[Lines 36–37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/main.cpp#L36-L37)** · in `main`, above `QStringList migrated;`

Before anything reads settings. Not under the smoke test, which runs against the real folders.

**[Line 56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/main.cpp#L56)** · in `main`, above `const bool loadOnly = args.contains(QStringLiteral("--load"));`

--load: read the cached strings without the startup prompts (with --screenshot).

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/main.cpp#L60)** · in `main`, above `QString explorerPath;`

--explorer &lt;archive path>: open the P4K Explorer at that file or folder.

**[Line 67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/main.cpp#L67)** · in `main`, above `int tourStep = -1;`

--tour \[n\]: start the guided tour, n steps in (with --screenshot).

**[Line 93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/main.cpp#L93)** · in `main`, above `auto *poll = new QTimer(&app);`

Shoot once no job has run for a second (at most two minutes in).

## `MissionsController.cpp`

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.cpp#L27)** · above `QString slotLabel(const QString &name)`

"PickupLocation" -> "Pickup Location", "Destination1" -> "Destination 1".

**[Line 47](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.cpp#L47)** · above `QString currencyName(const QString &currency)`

What the game shows for a record's currencyType.

**[Line 53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.cpp#L53)** · above `constexpr int kPlacesShown = 300;`

Places listed per location in the details; the rest are counted.

**[Line 140](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.cpp#L140)** · in `MissionsController::build`, on `if (!catalog) {`

cancelled, or the build threw

**[Line 151](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.cpp#L151)** · in `MissionsController::build`, on `sourcesChanged();`

changed while building

**[Line 304](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.cpp#L304)** · in `MissionsController::details`, above `const QString label = p.address.isEmpty() || p.address == p.name ? p.name`

The address usually says more ("Gundo" -> "Gundo around Daymar").

**[Line 318](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.cpp#L318)** · in `MissionsController::details`, above `const QLocale locale;`

"+1,000  Covalex · Courier", success and the rest apart.

## `MissionsController.h`

**[Lines 15–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L15-L19)** · above `class MissionsController : public QObject`

The Missions page: every mission and contract in the DataForge cache with its description, contractor, payout and possible locations, searchable and filtered by type, system and payout. The catalog is built off the GUI thread the first time the page shows, and again when the game data or the language changes.

**[Line 26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L26)** · in `class MissionsController`, above `Q_PROPERTY(QString status READ status NOTIFY statusChanged)`

"nodata" (no DataForge cache), "loading" or "ready".

**[Line 36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L36)** · in `class MissionsController`, above `Q_PROPERTY(QString payout READ payout WRITE setPayout NOTIFY filtersChanged)`

"", "fixed" or "calculated".

**[Line 38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L38)** · in `class MissionsController`, above `Q_PROPERTY(QString sort READ sort WRITE setSort NOTIFY filtersChanged)`

"title", "payout\_high" or "payout\_low".

**[Line 66](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L66)** · in `class MissionsController`, above `Q_INVOKABLE QVariantMap details(int mission) const;`

One mission's details for the side panel (`mission` is a row's index).

**[Line 69](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L69)** · in `class MissionsController`, above `Q_INVOKABLE void extractGameData();`

Re-extracts the DataForge cache (for a missing or pre-catalog one).

**[Line 81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L81)** · in `class MissionsController`, above `QString sourceKey() const;`

What the catalog is built from; a change means a rebuild.

**[Line 93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/MissionsController.h#L93)** · in `class MissionsController`, on `QString builtKey_;`

sourceKey() of catalog\_ or of the build under way

## `P4kTreeModel.cpp`

**[Line 93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/P4kTreeModel.cpp#L93)** · in `P4kTreeModel::data`, above `if (folder ? n.size == 0 && n.files > 0 : data_->isRecord(n.item))`

Records (and folders holding only records) have no stored size.

## `P4kTreeModel.h`

**[Lines 14–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/P4kTreeModel.h#L14-L18)** · above `struct ExplorerData`

What the P4K Explorer browses: an open archive, optionally its DataForge database, and the tree over both. Items \[0, archiveItems) are archive entries; the rest are DataForge records, listed as a virtual "&lt;dcb> (records)/libs/foundry/records/..." folder beside the .dcb. Immutable once built, so worker threads can share it.

In `struct ExplorerData`:

| Line | Code | Note |
|---|---|---|
| [23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/P4kTreeModel.h#L23) | `std::string dcbName;` | "Data/Game2.dcb" |
| [24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/P4kTreeModel.h#L24) | `std::vector<std::string> recordPaths;` | full virtual paths (the tree views into these) |
| [25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/P4kTreeModel.h#L25) | `std::vector<std::uint32_t> records;` | record index per virtual item |

**[Line 31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/P4kTreeModel.h#L31)** · in `struct ExplorerData`, above `std::string_view recordPath(std::uint32_t item) const;`

The record's own path ("libs/foundry/records/...").

**[Lines 35–36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/P4kTreeModel.h#L35-L36)** · above `class P4kTreeModel : public QAbstractItemModel`

The explorer's tree for QML's TreeView: name, size, compressed size and method/encryption per node. The node id is the index's internal id.

## `PromptService.cpp`

**[Line 80](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.cpp#L80)** · in `PromptService::answer`, above `QTimer::singleShot(0, this, [this] {`

Let QML close the dialog before the next one opens.

## `PromptService.h`

**[Lines 12–14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L12-L14)** · above `class PromptService : public QObject`

Message boxes for C++ flows. A flow calls ask() with a callback and carries on there; QML's PromptHost shows `current` and calls answer(). Prompts queue, so two flows never stack dialogs on each other.

In `struct Prompt`:

| Line | Code | Note |
|---|---|---|
| [32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L32) | `QString detail;` | optional monospace block (paths, error text) |
| [33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L33) | `QStringList buttons;` | empty: a single OK |

In `struct Prompt`:

| Line | Code | Note |
|---|---|---|
| [35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L35) | `QString checkbox;` | optional "don't ask again" style checkbox |
| [36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L36) | `QStringList choices;` | optional list to pick from (answered as `choice`) |

**[Lines 39–40](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L39-L40)** · in `class PromptService`, above `using Answer = std::function<void(int button, bool checked, int choice)>;`

button: the index pressed (-1 when dismissed); checked: the checkbox; choice: index into `choices`, or -1.

**[Line 46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L46)** · in `class PromptService`, above `void info(const QString &title, const QString &text, const QString &detail = {});`

Shorthands.

**[Line 50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/PromptService.h#L50)** · in `class PromptService`, above `void confirm(const QString &title, const QString &text, std::function<void()> yes,`

Yes / No; `yes` runs on Yes only.

## `StringTableModel.h`

**[Lines 9–12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L9-L12)** · above `class StringTableModel : public QAbstractTableModel`

The String Editor's table: every entry, filtered and sorted into rows. Owns the entries; App reads them back for saving and applying. Filters are properties the QML filter row binds to; any change re-filters and keeps the current row selected by key when it survives.

**[Line 44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L44)** · in `enum Roles`, on `KindRole,`

"star", "order", "owned", "status" or "text"

**[Lines 49–50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L49-L50)** · in `class StringTableModel`, above `void setEntries(QList<core::StringEntry> entries, core::IniMap defaults);`

Replaces everything (after a load). Entry order is the table's natural order.

**[Line 59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L59)** · in `class StringTableModel`, above `void refreshAll();`

Re-reads every row after entries changed in place.

**[Line 99](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L99)** · in `class StringTableModel`, on `Q_INVOKABLE void sortBy(int column);`

a header click: toggles the direction on the same column

**[Line 103](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L103)** · in `class StringTableModel`, on `Q_INVOKABLE QString effectiveValue(int row) const;`

custom, else current

**[Line 109](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L109)** · in `class StringTableModel`, on `Q_INVOKABLE void resetRow(int row);`

back to the merged baseline

In `class StringTableModel`:

| Line | Code | Note |
|---|---|---|
| [119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L119) | `void edited();` | a user change: the Apply button lights up |
| [120](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L120) | `void rowsRelaid(int keepRow);` | after a filter/sort; keepRow is the selected key's new row or -1 |

In `class StringTableModel`:

| Line | Code | Note |
|---|---|---|
| [135](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L135) | `QList<int> rows_;` | entry indices, in display order |
| [136](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/StringTableModel.h#L136) | `QHash<int, int> rowOf_;` | entry index -> row |

## `TaskRunner.cpp`

**[Lines 64–65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TaskRunner.cpp#L64-L65)** · in `TaskRunner::startNext`, above `if (current_ || pending_.empty())`

A `done` that queues two jobs starts the first itself; the call after `done` must not start the second alongside it.

**[Lines 71–72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TaskRunner.cpp#L71-L72)** · in `TaskRunner::startNext`, above `QPointer<TaskRunner> self(this);`

Results are posted to the application object, not to `self`: reading a QPointer on the worker races this object's destruction.

## `TaskRunner.h`

**[Lines 14–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TaskRunner.h#L14-L18)** · above `class TaskRunner : public QObject`

Runs long jobs (extraction, generation, loading, applying) on the thread pool, one at a time in submission order, and publishes their progress for the single progress overlay in QML. Replaces the Python app's eight QThread workers: a job is a plain function, cancellation is a flag it polls, and its result comes back on the GUI thread.

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TaskRunner.h#L35)** · in `class TaskRunner`, above `class Job`

What a job sees: progress reporting and the cancel flag.

**[Lines 54–55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TaskRunner.h#L54-L55)** · in `class TaskRunner`, above `template <class Result>`

Queues `work` to run off the GUI thread; `done` then gets its result on the GUI thread (not called if this object is gone).

**[Line 80](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TaskRunner.h#L80)** · in `class TaskRunner`, above `void cancelAll();`

Drops the queued jobs and cancels the current one (if it can be).

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TaskRunner.h#L87)** · in `class TaskRunner`, above `void failed(const QString &title, const QString &message);`

The job threw; `done` still ran, with a default-constructed result.

## `TutorialController.cpp`

**[Line 68](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TutorialController.cpp#L68)** · in `TutorialController::start`, on `load();`

re-read, so a language switch shows in a replay

## `TutorialController.h`

**[Lines 7–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TutorialController.h#L7-L10)** · above `class TutorialController : public QObject`

The guided tour's steps and progress. Steps come from :/tutorial.json (page, spotlight target, side, copy), with a language's tutorial.&lt;id>.title / .description overriding the copy. QML draws the coach marks; this only sequences them.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TutorialController.h#L29)** · in `class TutorialController`, above `Q_INVOKABLE bool shouldAutoStart() const;`

On a version's first launch, unless disabled or in Simple mode.

**[Line 38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/TutorialController.h#L38)** · in `class TutorialController`, above `void finished(bool completed);`

Finish or Skip; either way the tour counts as seen for this version.

## `UpdateController.cpp`

**[Line 92](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/UpdateController.cpp#L92)** · in `UpdateController::onCheck`, above `const bool canInstall = check.installer.has_value() && !identity::kPortable;`

Installers are for installed builds; a portable build updates by hand.

**[Line 149](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/UpdateController.cpp#L149)** · in `UpdateController::downloadAndInstall`, above `const QStringList args{QStringLiteral("/SILENT"), QStringLiteral("/NORESTART"),`

/AUTOUPDATE=1 makes the installer relaunch the app when it is done.

## `UpdateController.h`

**[Lines 10–12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/UpdateController.h#L10-L12)** · above `class UpdateController : public QObject`

The in-app update check against the configured GitHub repository, and the download and silent run of a newer release's installer. Owned by App; QML reaches it as App.updates.

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/UpdateController.h#L24)** · in `class UpdateController`, above `bool enabled() const;`

False when this build has no update repository configured.

**[Lines 26–27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/UpdateController.h#L26-L27)** · in `class UpdateController`, above `Q_INVOKABLE void check(bool interactive);`

`interactive` reports "up to date" and failures too; the startup check only speaks up when a newer release exists.

## `WindowLayout.cpp`

**[Lines 33–34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/WindowLayout.cpp#L33-L34)** · in `WindowLayout::windowGeometry`, above `const QStringList parts = app().settings().value(kWindowGeometryKey).toString().split(u',');`

"x,y,width,height,maximized"; anything else (e.g. Smart Citizen's saveGeometry() bytes) reads as never saved.

**[Line 67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/WindowLayout.cpp#L67)** · in `WindowLayout::columnWidths`, above `const QJsonDocument doc =`

A JSON list, as Smart Citizen stores it; malformed reads as never set.

## `WindowLayout.h`

**[Lines 10–11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/WindowLayout.h#L10-L11)** · above `class WindowLayout : public QObject`

Machine-local sizes: the window's geometry and the String Editor's column widths. Owned by App; QML reaches it as App.windowLayout.

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/WindowLayout.h#L21)** · in `class WindowLayout`, above `Q_INVOKABLE QVariantMap windowGeometry() const;`

{x, y, width, height, maximized}, empty if never saved.

**[Line 24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/WindowLayout.h#L24)** · in `class WindowLayout`, above `Q_INVOKABLE QVariantList columnWidths() const;`

-1 = the default for that column; empty if never resized.

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/WindowLayout.h#L27)** · in `class WindowLayout`, above `Q_INVOKABLE void resetWindowProportions();`

Asks, then forgets both and signals windowProportionsReset().
