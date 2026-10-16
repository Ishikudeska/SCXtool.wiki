# How-to recipes

Step-by-step guides for the most common changes. Each one names the files to touch; follow the existing code in them for the details.

## Add a UI string

Every visible string is looked up by a dotted key in `resources/languages/english/ui.json`.

1. Put the new keys and their English text in a JSON file:

   ```json
   { "missions.empty_hint": "No missions match these filters." }
   ```

2. Add them to the English catalog:

   ```sh
   python tools/i18n/add_keys.py new_strings.json
   ```

   This writes `{"ht": "<text>", "at": ""}` leaves in the right sections. Existing keys are left alone unless you pass `--replace`.
3. Use the key: `qsTr("missions.empty_hint")` in QML, `text("missions.empty_hint")` in an `app` controller, `i18n::tr("missions.empty_hint")` elsewhere in C++. Named arguments are passed as a hash and written `{name}` in the text.
4. Check nothing is missing:

   ```sh
   python tools/i18n/check_keys.py
   ```

   It scans `src/` for every `qsTr`/`tr`/`text` call with a dotted key and exits with status 1 if the English catalog lacks one.

Other languages show the English text until someone translates the key. In each `ui.json` leaf, `ht` is a human translation and `at` a machine one; `resources/languages/TRANSLATIONS.md` explains how that's tracked.

For a file dialog's filters, give each filter as its own list entry (`["INI Files (*.ini)", "All Files (*)"]`). The `;;`-joined form some strings use is QFileDialog's; QML's `FileDialog` needs it split, or Linux dialogs show no files.

## Add a setting

1. **`src/core/Settings.h` and `.cpp`.** Add a getter and setter. The getter reads `settings_->value(QStringLiteral("snake_case_key"), <default>)`; the setter writes it. Keys used in more than one place go in the `key` namespace at the top of `Settings.cpp`.
2. **Decide if it's machine-local.** Settings backups carry every setting except machine-local ones such as the install, data and cache paths and the window geometry. A path or anything else tied to this PC belongs in the `excluded` set in `isProfileExcludedKey()` (`core/profile/SettingsProfile.cpp`).
3. **Expose it to a page.** Add a `Q_PROPERTY` to the page's controller (for example `EnhancementsController`) whose getter and setter call `app().settings()`, and bind a control to it in the page's QML.
4. **Test it** in `tests/core/tst_settings.cpp`: the default, and a round trip through the INI file.

## Add an enhancement option

A worked example is `statsPrepend` (stats above or below the description). Follow it through:

1. `Settings::statsPrepend()` / `setStatsPrepend()`: the stored value.
2. `core/enhancements/Generator.h`, `GeneratorOptions::statsPrepend`: the generator's input.
3. `Generator.cpp`: copied from the settings in `optionsFromSettings`, read from the `stats_prepend` key when options come from JSON (`scxgen --options`), and passed to the generator's `Context`.
4. `core/enhancements/Categories.cpp`: where the passes use it.
5. `EnhancementsController`: a `Q_PROPERTY` whose setter also calls `markGenerateDirty()`, so the app knows the enhancements need regenerating.
6. `qml/pages/EnhancementsPage.qml`: the checkbox, with its text and tooltip keys in `ui.json`.

An option that changes ported output must keep the original's output at its default value; the generator parity test runs with the app's default options and a customized set.

## Add a page

1. Create `src/app/qml/pages/<Name>Page.qml`.
2. List it under `QML_FILES` in `qt_add_qml_module(scapp ...)` in `src/app/CMakeLists.txt`.
3. If it needs C++ (most do), add `<Name>Controller.h/.cpp` to `SOURCES` in the same call: a `QObject` with `QML_ELEMENT`, which the page instantiates. Take the existing controllers as a template; reach app state through `AppController::instance()` (`app()`).
4. In `src/app/qml/Main.qml`, add `{ id: "<name>", title: qsTr("tabs.<name>") }` to the `pages` array **and** the page to the `StackLayout`, at the same position: the stack shows the page whose index matches the entry's index in `pages`.
5. If the page loads a lot, give it an `active` property bound to `window.page === "<name>"` and load on the first activation, as `MissionsPage` and `LoadoutPage` do.
6. Add the `tabs.<name>` title and the page's strings to `ui.json`.
7. Optionally, add steps to the guided tour in `resources/tutorial.json`.

## Fix a CIG data bug with a patch

When the game's own data is wrong (a mission pointing at another mission's description, an item using another item's name), fix it in the DataForge cache rather than special-casing the generator.

1. Find the record: `scxtool record <Data.p4k> <name-substring>`, or the P4K Explorer's records view.
2. Write `resources/patches/<path under libs/foundry/records>/<file>.patch.json`, mirroring the record's own path:

   ```json
   {
     "target": "entities/scitem/ships/weapons/example.xml",
     "description": "Why this is wrong and what the fix does.",
     "edits": [
       {
         "xpath": ".//AttachDef/Localization",
         "attribute": "Name",
         "expected": "@item_NameWrongKey",
         "set": "@item_NameRightKey"
       }
     ]
   }
   ```

3. Rebuild (patches are picked up by a glob and compiled into the app as `:/patches`), then extract again.

An edit only applies while the value still equals `expected`, so when CIG fixes the bug the patch quietly does nothing; delete it then. The extraction log reports how many edits applied, were already applied, or no longer matched. `Patcher.h` documents the format, including `locstring_workarounds`.

## Read another part of DataForge

The cache only keeps the record subtrees listed in `dataForgeKeepSubpaths()` in `core/pipeline/Extraction.cpp`.

1. Add the subtree, relative to `libs/foundry/records/`.
2. Use it in the generator or a catalog through the cache folder, as the existing readers do.

Caveat: a cache counts as fresh when it came from the same `Data.p4k`, so existing caches won't contain the new subtree until they're extracted again (the next game patch, or a manual re-extract). Code reading a new subtree has to handle it being absent.

## Add or curate a game setting

The Game Settings tab shows every option in the game's defaults even without curation (under "Other settings"). Curating one gives it its real place, label and control. Edit `resources/gamesettings/settings.json`; the format is described in [`core/gamesettings`](Code-src-core-gamesettings#resourcesgamesettingssettingsjson).

1. **Find the name** in the game's defaults, `<DataForge cache>/config/attributes.xml`. Only names there are shown, so a renamed option needs its new name.
2. **Find the label.** The menu's labels are in `base.ini`, mostly as `pause_Options…`, `pause_options_…` or `hmd_Options…` keys. Reference one as `@key`. If the game has no key for it, add an app string (see [Add a UI string](#add-a-ui-string)) and reference that.
3. **Place it** in the right section, in the game's menu order.
4. **Pick a type.** Use `toggle` for on/off values. Use `slider` only when you know the range the game accepts. Use `choice` only when you know what each number means. Otherwise use `number`; a wrong label on a dropdown is worse than a plain field.
5. **Check it.** Run `tst_core_gamesettings` with `SCX_GAME_CONFIG_DIR` pointing at the cached definitions (see [Testing](Dev-Testing)): it fails if a curated name isn't in the game's defaults.

When the game's own label describes the opposite of the stored value (for example "Decoupled On" stored as `…CoupledEnabled`), add `"invert": true`.

## Add a test

See [Testing](Dev-Testing#adding-a-test).

## Change the app's name or version

Everything comes from `cmake/AppIdentity.cmake`. See [Packaging and releases](Dev-Packaging#app-identity).
