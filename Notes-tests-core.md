# Notes: `tests/core`

The comments that used to sit in the source files of `tests/core`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`tests/core`](Code-tests-core).

## `CMakeLists.txt`

**[Line 44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/CMakeLists.txt#L44)** · above `sc_add_test(tst_core_pipeline`

Builds P4K/DCB fixtures with the engine tests' builders.

**[Line 71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/CMakeLists.txt#L71)** · above `sc_add_test(tst_core_blueprints`

The Kraken parity case reads Smart Citizen's own test fixture.

**[Line 93](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/CMakeLists.txt#L93)** · above `sc_add_test(tst_core_generator`

Replays tests/fixtures/generator\_calls.json (tools/parity/gen\_generator\_fixtures.py).

## `tst_apply.cpp`

Sections: game file · stamps · validator · backups · user.cfg · the whole apply

**[Lines 1–4](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L1-L4)** · above `#include "core/apply/ApplyService.h"`

Ports the merge\_ini\_files cases from test\_ini\_merger.py /test\_ini\_encoding\_fallback.py, test\_frontend\_version\_stamp.py, test\_applied\_file\_validator.py, test\_user\_cfg.py and the apply pipeline (MainWindow.apply\_to\_game) against a fake Star Citizen folder.

### game file

**[Line 80](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L80)** · in `TestApply::gameFileStripsKeyMetadataAndKeepsRawValues`, above `const QByteArray out = renderGameFile(`

Keys lose ",P" and their padding; unmatched values stay byte-for-byte.

### stamps

**[Line 114](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L114)** · in `TestApply::frontendStamp`, on `QCOMPARE(frontend(m), once);`

idempotent

In `TestApply::journalStamp`:

| Line | Code | Note |
|---|---|---|
| [165](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L165) | `IniMap m = ini({{"Journal_A_Content", "Stock text"},` | unchanged: no stamp |
| [166](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L166) | `{"Journal_B_Content", "Edited B"},` | changed: stamped |
| [167](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L167) | `{"Journal_New_Content", "Added"},` | not in stock: stamped |
| [168](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L168) | `{"Journal_A_Title", "Edited title"},` | title keys never stamped |
| [169](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L169) | `{"Journal_C_From,P", "Sender"},` | nor "From" lines |

**[Line 180](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L180)** · in `TestApply::journalStamp`, above `stampJournalEntries(m, stock, kApp, QStringLiteral("2.3.1"));`

Idempotent, and a version bump rolls the stamp forward.

**[Line 187](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L187)** · in `TestApply::journalStamp`, above `IniMap back = ini({{"Journal_A_Content", R"(Stock text\n\n[Edited with Smart Citizen v1.0])"}});`

A stamped value that matches stock once unstamped loses the stamp.

### backups

**[Line 230](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L230)** · in `TestApply::backupsRotateAtFive`, on `QVERIFY(backups.backup(game).isEmpty());`

nothing to back up yet

**[Line 236](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L236)** · in `TestApply::backupsRotateAtFive`, above `QFile f(game);`

Distinct mtimes so "oldest" is well defined.

### user.cfg

**[Line 295](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L295)** · in `TestApply::userCfgRecognisesExistingLine`, on `QCOMPARE(readAll(dir.filePath(QStringLiteral("user.cfg"))), original);`

untouched

### the whole apply

**[Line 365](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L365)** · in `TestApply::rejectedFileRollsBack`, above `in.sources.sources[kSourceGlobal] = ini({{"a", "1"}, {"b", "2"}, {"c", "3"}});`

Stock claims a key base.ini lacks, so validation must fail.

**[Line 386](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L386)** · in `TestApply::overridesFromEntries`, on `entries[1].key = QStringLiteral("a");`

no custom value

**[Line 389](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_apply.cpp#L389)** · in `TestApply::overridesFromEntries`, on `entries[2].originalValue = QStringLiteral("same");`

still an override, like the Python

## `tst_appupdater.cpp`

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_appupdater.cpp#L15)** · above `class TestAppUpdater : public QObject`

Mirrors tests/test\_app\_updater.py's cases for the pure helpers.

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_appupdater.cpp#L39)** · in `TestAppUpdater::comparesVersions`, above `QVERIFY(!isNewer(QStringLiteral("nightly"), QStringLiteral("2.3.1")));`

Garbage on either side never prompts.

**[Line 71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_appupdater.cpp#L71)** · in `TestAppUpdater::picksInstallerAsset`, above `QVERIFY(!pickInstallerAsset(QJsonArray{asset("SCX-1.0-Setup.exe", "http://x/s.exe", 1)},`

Never an installer that cannot be verified, or one fetched in the clear.

**[Line 84](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_appupdater.cpp#L84)** · in `class TestAppUpdater`, above `void verifiesDownloadedInstaller()`

The download is kept only when its size and SHA-256 match the release.

**[Line 116](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_appupdater.cpp#L116)** · in `TestAppUpdater::verifiesDownloadedInstaller`, on `QFile::copy(source, target);`

restore for the next case

**[Lines 137–138](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_appupdater.cpp#L137-L138)** · in `class TestAppUpdater`, above `void liveRepository()`

Opt-in (SCX\_NETWORK\_TESTS=1): the configured repository answers. A repo with no release yet counts as up to date.

## `tst_blueprints.cpp`

Sections: log scanner · normalizeItemName · sections and \[Owned\] · foreign editors (#372) · metadata · export / import · settings · parity with the Python over the Kraken global.ini

**[Lines 1–6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L1-L6)** · above `#include "core/Settings.h"`

Blueprint Tracker core: the log scanner, owned-item matching, metadata and export. Ports test\_blueprint\_log\_scanner.py, test\_owned\_items.py, test\_blueprint\_meta.py, test\_blueprint\_export.py, test\_foreign\_editor\_blueprint\_names.py and test\_blueprint\_scan\_channels.py, and replays tools/parity/gen\_blueprint\_fixtures.py over the Kraken global.ini (tests/fixtures/blueprints.json).

**[Line 59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L59)** · above `QString logEvent(const char *ts, const QString &name, int id = 1)`

One authoritative received-blueprint line, as the game writes it.

**[Line 94](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L94)** · above `const QString kDesc = s("POSTING: salvage run.\\n\\n<EM3>POTENTIAL BLUEPRINTS</EM3>"`

A blueprint-bearing mission body (literal \\n separators).

**[Lines 99–100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L99-L100)** · above `const QString kDescWithFalsePositives = s("Handle this right and I'll give the main contractor Council Scrip."`

A stray prose bullet before the header, region sub-headers inside the section, and a later section's bullet.

### log scanner

**[Line 194](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L194)** · in `TestBlueprints::scanFilters`, above `const QString b =`

The watermark is exclusive, and the latest timestamp ignores it.

### normalizeItemName

**[Line 357](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L357)** · in `TestBlueprints::normalizeNoneStyle`, above `QCOMPARE(normalizeItemName(s("F-4 Blaster")), s("F-4 Blaster"));`

Off unless the None style is configured.

### sections and \[Owned\]

**[Line 427](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L427)** · in `TestBlueprints::renamedHeaders`, above `QCOMPARE(extractBpItemNames(s("Grab that stuff for me.\\n- Ed\\n- H\\n- Wallace"`

Anchored to the &lt;EM> wrapper: the word in prose does not count.

**[Line 483](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L483)** · in `TestBlueprints::applyOwned`, above `QCOMPARE(applyOwnedToValue(out, set({"Antium Core"})), out);`

Idempotent, and un-owning restores the original.

### foreign editors (#372)

**[Line 547](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L547)** · in `TestBlueprints::repairOwned`, above `r = repairForeignOwnedNames(set({"Cascade", "Fierell Cascade"}), set({"Cascade"}));`

A narrower catalogue reproduces the data loss the wide one avoids.

### metadata

**[Line 702](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L702)** · in `TestBlueprints::buildMetadata`, above `const auto commodity = buildBlueprintMetadata(`

Only mission descriptions are scanned (#354).

**[Line 783](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L783)** · in `TestBlueprints::bulletFallbacks`, above `meta = buildBlueprintMetadata(`

CIG's de-slugified key in place of the name.

**[Line 798](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L798)** · in `TestBlueprints::bulletFallbacks`, above `meta = buildBlueprintMetadata(`

A raw blueprint filename in place of the name.

### settings

**[Line 950](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_blueprints.cpp#L950)** · in `TestBlueprints::watermarkSettings`, above `st.setValue(s("blueprint_log_watermark/PTU"), s("2026-04-01T02:00:00+02:00"));`

Python wrote other offsets too; garbage reads as unset.

## `tst_generator.cpp`

Sections: decoding the recorder's encoding · encoding results the same way · the replay table

**[Lines 1–5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_generator.cpp#L1-L5)** · above `#include "core/enhancements/Crafting.h"`

The enhancements generator's helpers against the original Python: every call Smart Citizen's own generator tests made (tests/fixtures/generator\_calls.json, recorded by tools/parity/gen\_generator\_fixtures.py) is replayed here and must return the same value. Whole-file output is checked against real data by tests/parity/tst\_parity\_generator.

### decoding the recorder's encoding

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_generator.cpp#L30)** · in `struct Decoder`, on `std::vector<XmlDoc> docs;`

keep parsed elements alive

**[Line 63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_generator.cpp#L63)** · above `QList<std::pair<QString, QJsonValue>> items(const QJsonValue &v)`

(key, value) pairs of a recorded str-keyed dict.

### encoding results the same way

**[Line 165](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_generator.cpp#L165)** · above `QJsonValue sortDicts(const QJsonValue &v)`

Python dict order the C++ side doesn't keep (QHash/QMap): compare sorted.

### the replay table

**[Line 245](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_generator.cpp#L245)** · in `QStringLiteral`, on `RouteExpandCache cache;`

some tests seed it instead of a loc

**[Lines 470–471](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_generator.cpp#L470-L471)** · in `class TestGenerator`, above `void raisesPyErrors()`

PyError is raised like Python's exception, caught by reference, and still a std::exception for the task runner's last-resort handler.

## `tst_i18n.cpp`

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_i18n.cpp#L1-L2)** · above `#include "core/i18n/Translator.h"`

UI text lookup. Ports test\_i18n.py and test\_available\_languages.py, and loads every shipped ui.json.

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_i18n.cpp#L61)** · in `TestI18n::lookups`, on `QVERIFY(en.lookup(s("toolbar")).isNull());`

a section is not text

**[Line 145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_i18n.cpp#L145)** · in `TestI18n::translatorServesQCoreApplication`, above `QCOMPARE(QCoreApplication::translate("QPlatformTheme", "Cancel"), s("Cancel"));`

Qt's own English source strings pass through.

**[Line 168](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_i18n.cpp#L168)** · in `class TestI18n`, above `void shippedLanguages()`

Every shipped language parses and resolves.

## `tst_legacydata.cpp`

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_legacydata.cpp#L32)** · above `LegacyDataLocations locationsIn(const QTemporaryDir &tmp)`

A layout like Linux's: &lt;config>/&lt;org>/&lt;app>/settings.ini.

**[Line 69](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_legacydata.cpp#L69)** · in `TestLegacyData::movesEveryFolderToTheNewName`, above `QVERIFY(!QFileInfo::exists(tmp.filePath(QStringLiteral("config/") + kOld)));`

The emptied &lt;old> organization folder goes too.

**[Line 94](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_legacydata.cpp#L94)** · in `TestLegacyData::repointsOverridesNamedAfterTheOldName`, above `QCOMPARE(settings.cacheDirOverride(), customCache);`

A folder the user named themselves keeps its name.

**[Line 116](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_legacydata.cpp#L116)** · in `TestLegacyData::mergesIntoAnExistingFolderWithoutOverwriting`, above `QCOMPARE(readAll(oldRoot + QStringLiteral("/LIVE/user.ini")), QByteArray("old"));`

The one clash stays behind; everything else has gone.

## `tst_loadout.cpp`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L1-L3)** · above `#include "core/loadout/Catalog.h"`

The ship loadout catalog over a small DataForge cache and vehicle XMLs written by the test: a ship with variants, the items it carries, and what the loadout adds up to.

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L39)** · above `QByteArray item(const char *id, int ref, const char *type, const char *subType, int size,`

An item record: AttachDef, then `components`.

**[Lines 190–192](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L190-L192)** · above `QByteArray stockLoadout(const char *wingGun = "GUN_S3")`

The stock loadout: the nose entry names a gun but references the gimbal that holds its child entry; the wing entry names a gun and references a missile, which doesn't fit; the rack overrides one of its missiles.

**[Line 362](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L362)** · in `Fixture::Fixture`, above `writeFile(spaceships + QStringLiteral("acme_dart_showroom.xml"),`

Same name and loadout: a copy that goes. Same name, other loadout: a variant that stays.

**[Line 405](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L405)** · in `Fixture::Fixture`, above `writeFile(vehicles + QStringLiteral("/modifications/acme_dart_rebuilt.xml"),`

Replaces the whole &lt;Vehicle>, as the Vanguard Sentinel's patch does.

**[Line 463](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L463)** · in `TestLoadout::readsShipsAndVariants`, above `QCOMPARE(names,`

The AI copy is filtered, the showroom copy merged, the ballistic one kept apart.

**[Line 479](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L479)** · in `TestLoadout::readsShipsAndVariants`, on `QCOMPARE(base.vitalHp(), 3000.0);`

the nose and body, not the wing under the body

**[Line 491](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L491)** · in `TestLoadout::readsShipsAndVariants`, on `QVERIFY(hasPort(base, "hardpoint_lifesupport"));`

declared in the record, not the vehicle XML

In `TestLoadout::readsShipsAndVariants`:

| Line | Code | Note |
|---|---|---|
| [494](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L494) | `QCOMPARE(variant.mass, 25000.0);` | an Elem set the main part's mass |
| [495](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L495) | `QVERIFY(!hasPort(variant, "hardpoint_extra"));` | and skipped a port |

In `TestLoadout::readsShipsAndVariants`:

| Line | Code | Note |
|---|---|---|
| [498](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L498) | `QCOMPARE(rebuilt.size, 4);` | its patch file replaced the whole &lt;Vehicle> |
| [499](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L499) | `QCOMPARE(rebuilt.mass, 1500.0);` | then its Elem applied to the new part |

**[Line 508](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L508)** · in `TestLoadout::readsItems`, on `QVERIFY(!f.catalog.item(QStringLiteral("SEAT")));`

not a loadout item type

In `TestLoadout::readsItems`:

| Line | Code | Note |
|---|---|---|
| [525](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L525) | `QCOMPARE(w.timeToOverheat(), 5.0);` | 50 heat at 10 shots of 1 a second |
| [526](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L526) | `QCOMPARE(w.sustainedDps(), 100.0);` | 5 s firing, 5 s locked out |

**[Line 529](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L529)** · in `TestLoadout::readsItems`, on `QCOMPARE(laser.fireRate, 120.0);`

from the sequence's fire action

**[Line 533](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L533)** · in `TestLoadout::readsItems`, above `QVERIFY(near(laser.sustainedDps(), 500.0 / 11));`

10 shots of 50 over 5 s emptying + 1 s delay + 5 s refilling at 2 a second.

**[Line 535](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L535)** · in `TestLoadout::readsItems`, on `QVERIFY(near(laser.sustainedDps(0.5), 500.0 / 16));`

refilling at half power

**[Line 551](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L551)** · in `TestLoadout::readsItems`, on `QCOMPARE(qd.fuelPerGm, 0.005);`

the travelling state's 5 micro units: 5 mSCU a gigametre

**[Lines 576–577](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L576-L577)** · in `TestLoadout::stockLoadout`, above `QCOMPARE(itemAt(l, "hardpoint_nose"), QStringLiteral("GIMBAL_S3"));`

The nose entry's reference holds its child entry: the gimbal wins over the named gun, and the child replaces the gimbal's own gun.

**[Line 580](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L580)** · in `TestLoadout::stockLoadout`, above `QCOMPARE(itemAt(l, "hardpoint_wing"), QStringLiteral("GUN_S3"));`

The wing's reference is a missile, which doesn't fit: the named gun.

**[Line 582](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L582)** · in `TestLoadout::stockLoadout`, above `QCOMPARE(itemAt(l, "hardpoint_rack/missile_01_attach"), QStringLiteral("MISSILE_S2"));`

The rack keeps its own first missile and takes the ship's second.

**[Line 587](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L587)** · in `TestLoadout::stockLoadout`, on `QVERIFY(!l.find(QStringLiteral("hardpoint_seat")));`

its item isn't in the catalog

**[Line 601](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L601)** · in `TestLoadout::editing`, above `QCOMPARE(ids, QStringList({QStringLiteral("GUN_S3"), QStringLiteral("GIMBAL_S3"),`

Size 3 guns and gimbals by name; not the size 2 gun, missiles or racks.

**[Line 607](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L607)** · in `TestLoadout::editing`, on `QCOMPARE(ids, QStringList({QStringLiteral("QD_S1")}));`

an UNDEFINED subtype goes in a QDrive port

In `TestLoadout::editing`:

| Line | Code | Note |
|---|---|---|
| [609](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L609) | `QVERIFY(!l.setItem(QStringLiteral("hardpoint_nose"), QStringLiteral("GUN_S2")));` | too small |
| [610](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L610) | `QVERIFY(!l.setItem(QStringLiteral("hardpoint_armor"), QString()));` | not editable |

**[Line 615](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L615)** · in `TestLoadout::editing`, on `QCOMPARE(itemAt(l, "hardpoint_nose/hardpoint_class_2"), QStringLiteral("GUN_S3"));`

the gimbal's own

**[Line 619](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L619)** · in `TestLoadout::editing`, above `const auto saved = l.entries();`

A saved loadout comes back the same on the stock ship.

**[Line 627](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L627)** · in `TestLoadout::editing`, above `QCOMPARE(restored.apply({{QStringLiteral("hardpoint_gone"), QStringLiteral("GUN_S3")}}), 1);`

Entries for slots that are gone are skipped.

**[Lines 642–643](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L642-L643)** · in `TestLoadout::power`, above `QCOMPARE(find(cs, QStringLiteral("weapons")).max, 4);`

12 pips: cooler 1, shields 1 + 1, life support 1, weapons 2 of 4, engines 2 of 4; then weapons to 4 and engines to 4 (12).

**[Line 649](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L649)** · in `TestLoadout::power`, on `QCOMPARE(find(cs, QStringLiteral("hardpoint_quantum_drive")).pips, 0);`

SCM mode

**[Line 666](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L666)** · in `TestLoadout::power`, on `QCOMPARE(t.shieldHp, 1000.0);`

an unpowered generator holds nothing

In `TestLoadout::totals`:

| Line | Code | Note |
|---|---|---|
| [684](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L684) | `QCOMPARE(t.alpha, 70.0);` | laser 50 + gun 20 |
| [685](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L685) | `QCOMPARE(t.burstDps, 300.0);` | 100 + 200 |

**[Line 700](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L700)** · in `TestLoadout::totals`, on `QCOMPARE(t.quantumRange, 100.0);`

0.5 SCU at 5 mSCU a gigametre

**[Lines 712–713](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L712-L713)** · in `TestLoadout::quantumTravel`, above `QVERIFY(near(quantumTravelTime(qd, 6.25e9), 150.0));`

Ramp: 50 s to half speed (1.25e9 m), 25 s more to full (1.875e9 m), each way: 150 s and 6.25e9 m; the rest at full speed.

**[Line 716](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L716)** · in `TestLoadout::quantumTravel`, above `QVERIFY(near(quantumTravelTime(qd, 2e9), 2 * std::sqrt(2 * 1e9 / 1e6)));`

Too short to reach half speed: accelerate and brake at stage one.

**[Line 727](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L727)** · in `TestLoadout::engagement`, above `QCOMPARE(e.deflected, 1);`

The gun's 20 physical glances off 25 deflection; the laser doesn't.

**[Lines 729–730](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L729-L730)** · in `TestLoadout::engagement`, above `const double laser = 500.0 / 11;`

Shields: the laser's energy is fully absorbed and not resisted, the gun's physical 40% absorbed, 20% of that resisted.

**[Lines 734–735](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_loadout.cpp#L734-L735)** · in `TestLoadout::engagement`, above `QVERIFY(near(e.killTime, e.shieldTime + 3000 / (laser * 0.5)));`

Nothing bleeds through while they're up (the laser is all absorbed, the gun deflected); then the laser at half through armor.

## `tst_merge.cpp`

Sections: categories · sync\_key\_variants · merge\_sources\_by\_hierarchy · status · load\_source\_files

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L1-L2)** · above `#include "core/merge/Merger.h"`

Ports test\_ini\_merger.py, test\_status\_classification.py and the category cases from test\_core.py / string\_model.py, plus load\_source\_files.

### sync\_key\_variants

**[Line 109](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L109)** · in `class TestMerge`, above `void shortUntaggedSiblingLoses()`

The 7SA pair: the short untagged sibling must not win.

**[Line 119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L119)** · in `class TestMerge`, above `void scitemVariantCanWin()`

The Taiga pair: the \_SCItem variant can be the right one.

**[Line 149](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L149)** · in `class TestMerge`, above `void tieKeepsFirstInOrder()`

Python's max() keeps the first of equal-length candidates.

**[Line 157](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L157)** · in `class TestMerge`, above `void scopeGuards_data()`

\#255: only item\_Name\*/item\_Desc\* keys take part.

**[Line 200](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L200)** · in `TestMerge::canonicalKeys`, above `QCOMPARE(canonicalItemKey(QStringLiteral("item_Name_QDRV_RSI_S02_Hemera")),`

Expected values computed with the original Python \_get\_canonical\_key.

**[Line 205](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L205)** · in `TestMerge::canonicalKeys`, above `QCOMPARE(canonicalItemKey(QStringLiteral("item_Name_GMISL_X")), QStringLiteral("itemnameg_mislx"));`

"gmisl" is replaced after "misl", which has already split it.

### merge\_sources\_by\_hierarchy

**[Line 225](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L225)** · in `TestMerge::laterSourcesWinUserLast`, on `QCOMPARE(r.entries().first().first, QStringLiteral("key1"));`

first source's order leads

### load\_source\_files

**[Line 271](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L271)** · in `TestMerge::buildsEntriesWithStatusAndCategory`, on `QVERIFY(!findEntry(entries, QStringLiteral("vehicle_NameANVL_Carrack_short")));`

short names skipped

**[Line 316](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_merge.cpp#L316)** · in `TestMerge::loadsSourcesFromDisk`, on `files.enhancementFileIds = {QStringLiteral("component_descs")};`

ships disabled

## `tst_missions.cpp`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L1-L3)** · above `#include "core/missions/Catalog.h"`

The mission catalog over a small DataForge cache written by the test: tags, places, organizations, a mission type, mission broker entries and a contract generator with a template.

**[Line 34](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L34)** · above `const QByteArray kTags = "root\tLocationType\t\n"`

guid, name, parent. Tag ids need not look like GUIDs.

**[Line 88](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L88)** · above `QByteArray locationValue(const char *positive, const char *negative = "", const char *produces = "")`

A location search property: positive and negative General tags.

**[Line 122](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L122)** · in `writeCache`, above `writeFile(r + s("missiondata/pu_locations/outposts/outpost_stanton1_bravo.xml"),`

No system tags: placed by its record name, on Stanton 1.

**[Line 145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L145)** · in `writeCache`, above `writeFile(r + s("reputation/rewards/missionrewards_reputation/gain.xml"),`

Reputation: amounts, a faction, a track and a rank.

**[Line 160](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L160)** · in `writeCache`, above `writeFile(`

A blueprint pool: its item named from the item record its file matches.

In `TestMissions::locText`:

| Line | Code | Note |
|---|---|---|
| [310](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L310) | `QCOMPARE(text(u"loc_charlie"), s("Charlie Outpost"));` | the key's case differs |
| [311](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L311) | `QCOMPARE(text(u"@loc_nope"), QString());` | CIG's placeholder |

**[Line 319](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L319)** · in `TestMissions::places`, on `QCOMPARE(catalog_.places.size(), std::size_t(3));`

the disabled one is left out

**[Line 321](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L321)** · in `TestMissions::places`, on `QCOMPARE(catalog_.places[0].system, s("Stanton"));`

from its record name

**[Line 325](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L325)** · in `TestMissions::places`, on `QCOMPARE(catalog_.missions.size(), std::size_t(4));`

not-for-release entries are left out

**[Line 333](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L333)** · in `TestMissions::brokerEntry`, on `QCOMPARE(m->titleVariants, 2);`

the missing option doesn't count

**[Line 343](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L343)** · in `TestMissions::brokerEntry`, above `QCOMPARE(m->locations.size(), std::size_t(2));`

The combined value and the property inside it are one place to go.

**[Line 348](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L348)** · in `TestMissions::brokerEntry`, above `QCOMPARE(placeNames(catalog_, m->locations[1]), QStringList{s("Bravo Outpost")});`

A search for Stanton finds a place on Stanton 1; Charlie is on Pyro.

**[Line 350](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L350)** · in `TestMissions::brokerEntry`, above `QCOMPARE(m->reputation.size(), std::size_t(2));`

The first outcome is success; failing and abandoning lose the same, listed once.

**[Line 363](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L363)** · in `TestMissions::negativeTagsAndFolderCategory`, on `QStringList{s("Bravo Outpost")});`

not the lawless one

**[Line 375](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L375)** · in `TestMissions::contractOverridesTemplate`, above `QCOMPARE(m->description, s("Pick up at Charlie Outpost."));`

The contract's search replaces the template's: an outpost that produces hydrogen.

In `TestMissions::contractOverridesTemplate`:

| Line | Code | Note |
|---|---|---|
| [378](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L378) | `QCOMPARE(m->locations[0].token, s("Location"));` | kept from the template |
| [379](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L379) | `QCOMPARE(m->giver, s("Contract Co"));` | the generator's string param |
| [380](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L380) | `QCOMPARE(m->category, s("Delivery"));` | the template's type |

**[Line 384](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L384)** · in `TestMissions::contractOverridesTemplate`, above `QCOMPARE(m->reputation.size(), std::size_t(2));`

Reputation by its outcome flags; the rank from minStanding.

**[Line 389](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L389)** · in `TestMissions::contractOverridesTemplate`, above `QCOMPARE(m->blueprints.size(), std::size_t(1));`

The pool's item is named from its item record; an unknown pool is skipped.

**[Line 404](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L404)** · in `TestMissions::contractWithFixedRewardAndOrganizations`, above `QCOMPARE(m->giver, s("Couriers Guild / Second Couriers"));`

Found by tag: either organization, so both names.

**[Line 406](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L406)** · in `TestMissions::contractWithFixedRewardAndOrganizations`, on `QCOMPARE(m->category, s("Guild"));`

no type: the generator's folder

**[Line 415](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L415)** · in `TestMissions::filtering`, on `f.search = s("charlie");`

a place name only

**[Line 435](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L435)** · in `TestMissions::filtering`, on `f.search = s("test rifle");`

a blueprint

**[Line 437](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L437)** · in `TestMissions::filtering`, on `f.search = s("covalex shipping");`

a reputation faction

**[Line 450](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_missions.cpp#L450)** · in `class TestMissions`, above `void oldCacheHasNoPlaces()`

A cache from before the catalog: missions, but no places.

## `tst_pipeline.cpp`

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L1-L2)** · above `#include "../engine/DcbBuilder.h"`

Extraction (base.ini + DataForge cache) and the DataForge patcher. Ports test\_dataforge\_patcher.py and the freshness cases of test\_pak\_extraction.py.

**[Line 41](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L41)** · above `std::vector<std::uint8_t> buildDcb()`

Two records in a kept subtree, one outside it.

**[Line 110](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L110)** · in `TestPipeline::extractsBaseIniAndStamps`, on `QCOMPARE(readAll(base), QByteArray("\xEF\xBB\xBFkey=Value\r\n"));`

byte for byte, BOM included

**[Lines 113–114](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L113-L114)** · in `TestPipeline::extractsBaseIniAndStamps`, above `archive.reset();`

A patched (resized) Data.p4k makes it stale. The open archive refuses writers, as the launcher would be refused, so close it.

**[Line 145](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L145)** · in `TestPipeline::buildsDataForgeCacheFromKeptSubtrees`, on `!QFileInfo::exists(records + QStringLiteral("/tagdatabase/dropped.xml")));`

not a kept subtree

**[Line 150](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L150)** · in `TestPipeline::buildsDataForgeCacheFromKeptSubtrees`, above `writeFile(records + QStringLiteral("/entities/scitem/stale.xml"), "old build");`

A rebuild replaces the tree (stale files from an older build go).

**[Line 155](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L155)** · in `TestPipeline::buildsDataForgeCacheFromKeptSubtrees`, above `QVERIFY(QDir(cache + QStringLiteral("/raw")).removeRecursively());`

A stamp without content is not fresh.

**[Lines 160–161](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L160-L161)** · in `class TestPipeline`, above `void writesTagTable()`

Tags share the tag database's file, so the table is how they reach the cache: one line per tag, with the parent its children list implies.

**[Line 200](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L200)** · in `TestPipeline::dataForgeCacheHasTagTable`, on `QVERIFY(QFileInfo::exists(dataForgeTagTablePath(cache)));`

empty here: the fixture has no tags

**[Line 203](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L203)** · in `TestPipeline::dataForgeCacheHasTagTable`, on `QVERIFY(QFileInfo(dataForgeVehiclesDir(cache)).isDir());`

empty: the fixture has no vehicles

**[Line 227](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L227)** · in `TestPipeline::writesVehicleDefinitions`, above `QCOMPARE(readAll(out + QStringLiteral("/aegs_test.xml")),`

Names lower-cased, so ship records' lower-case paths find them.

**[Line 272](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L272)** · in `TestPipeline::patchesAreAppliedAndIdempotent`, on `QCOMPARE(report.editsMismatched, 1);`

"new" is neither expected nor set: left alone

**[Line 275](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L275)** · in `TestPipeline::patchesAreAppliedAndIdempotent`, above `QByteArray expected = kKeptXml;`

Rewritten in unforge's format, only the value changed.

**[Line 300](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L300)** · in `TestPipeline::bundledPatchesParse`, above `const QString root = QStringLiteral(SC_SOURCE_DIR "/resources/patches");`

The real patch files shipped in resources/patches.

**[Line 330](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L330)** · in `TestPipeline::locstringWorkarounds`, on `QCOMPARE(applyLocstringWorkarounds(entries, workarounds), 0);`

already applied

**[Line 334](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_pipeline.cpp#L334)** · in `TestPipeline::locstringWorkarounds`, on `QCOMPARE(applyLocstringWorkarounds(other, workarounds), 0);`

source key not here

## `tst_services.cpp`

Sections: settings backups · loc-packs · downloads · logging and crash reports · progress

**[Lines 1–4](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L1-L4)** · above `#include "core/EnginePaths.h"`

Settings backups, loc-packs, downloads, logging, crash reports and progress. Ports test\_settings\_profile.py, test\_locpack\_exporter.py and test\_progress\_sink.py; tests/fixtures/smartcitizen\_settings\_backup.zip was written by Smart Citizen's own write\_profile\_zip.

**[Line 55](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L55)** · above `QMap<QString, QByteArray> zipEntries(const QString &path)`

name -> content of every entry in a zip.

**[Lines 85–86](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L85-L86)** · above `class TinyHttp : public QObject`

A one-request-per-connection HTTP server driven by the test's event loop (downloadIfChanged spins a nested one).

**[Line 104](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L104)** · in `TinyHttp::TinyHttp`, on `return;`

hang: never answer

### settings backups

**[Line 258](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L258)** · in `TestServices::exportAndImportValues`, on `QCOMPARE(target.favoritePrefix(), s("*"));`

layered, not replaced

### downloads

**[Line 375](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L375)** · in `TestServices::downloadCancels`, on `TinyHttp http([](const QByteArray &) { return QByteArray(); });`

never answers

### logging and crash reports

**[Line 395](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L395)** · in `TestServices::logRingAndFile`, on `hub.install(file, true);`

`/*debug=*/` labelled the argument after it.

**[Line 412](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_services.cpp#L412)** · in `TestServices::logRingAndFile`, on `hub.install({}, false);`

detach the file before the temp dir goes

## `tst_settings.cpp`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L1-L3)** · above `#include "core/AppIdentity.h"`

Settings, path layout and install discovery. Ports the relevant cases of test\_language\_paths.py, test\_cache\_dir.py, test\_sc\_install\_root.py and test\_sc\_install\_scan\_picks\_live.py.

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L28)** · on `f.flush();`

or closing would write after, and reset, the timestamp

**[Line 63](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L63)** · in `TestSettings::defaultsAndRoundTrip`, on `s.setActiveChannel(QStringLiteral("NOT-A-CHANNEL"));`

ignored

**[Line 77](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L77)** · in `TestSettings::defaultsAndRoundTrip`, above `s.setValue(QStringLiteral("tag_builder/components/config"), QStringLiteral("{\"a\":1}"));`

Slash keys round-trip (the reason Smart Citizen avoided INI files).

**[Line 100](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L100)** · in `TestSettings::tagConfigs`, above `tags::TagConfig com = tags::defaultConfig(QStringLiteral("commodities"));`

Commodities' "none" separator is upgraded once, then left alone.

**[Line 133](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L133)** · in `TestSettings::generatorOptions`, on `s.setMissionHeaderEmTag(QStringLiteral("EM1"));`

removed in 1.5.0: reads as the default

**[Line 135](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L135)** · in `TestSettings::generatorOptions`, on `s.setMissionDetailField(QStringLiteral("nonsense"), false);`

ignored

**[Line 153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L153)** · in `TestSettings::generatorOptions`, above `s.setValue(QStringLiteral("mission_field/blueprint_tag"), false);`

The pre-2.2 blueprint\_tag/ace toggles carry into the title tags once.

**[Line 236](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L236)** · in `TestSettings::overridesAndPortable`, on `QVERIFY(p.p4kPath().isEmpty());`

no install configured

**[Line 262](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L262)** · in `TestSettings::installRoots`, on `QVERIFY(installedChannels(root).isEmpty());`

no Data.p4k yet

**[Line 268](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L268)** · in `class TestSettings`, above `void picksTheLiveInstall()`

\#370: an abandoned install must not beat the one the launcher patches.

**[Line 277](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_settings.cpp#L277)** · in `TestSettings::picksTheLiveInstall`, on `touch(live + QStringLiteral("/PTU/Data.p4k"), old.addDays(400));`

any channel counts

## `tst_stringtable.cpp`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L1-L3)** · above `#include "core/model/StringTable.h"`

The String Editor's table logic. Ports test\_ship\_sort\_prefix.py, test\_entry\_filter.py, test\_favorite\_toggle\_stranded.py and test\_onedrive.py.

**[Line 97](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L97)** · in `TestStringTable::togglesFavorites`, above `StringEntry desc =`

A description can't be starred, but a stranded prefix comes off.

**[Line 111](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L111)** · in `TestStringTable::togglesFavorites`, above `StringEntry plain = entry(QStringLiteral("ui_y"), category::kOther, QStringLiteral("y"));`

An empty prefix never touches non-name rows.

**[Line 153](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L153)** · in `TestStringTable::filters`, on `fav.favoritesOnly = true;`

the starred description row doesn't count

**[Line 169](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L169)** · in `TestStringTable::filters`, on `FilterCriteria search;`

key, default, current and custom values

**[Line 172](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L172)** · in `TestStringTable::filters`, on `search.searchText = QStringLiteral("AVENGER");`

matching ignores case either way

**[Line 180](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L180)** · in `TestStringTable::filters`, on `search.category = category::kShips;`

combines with the other filters

**[Line 187](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L187)** · in `TestStringTable::filters`, on `bp.bpDescsOnly = true;`

the commodity's colliding header is not a mission

**[Line 227](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L227)** · in `TestStringTable::sortsStably`, on `sortIndices(rows, entries, {}, ColCurrent, true, false, kFav, {});`

ties keep their order

**[Line 261](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L261)** · in `TestStringTable::keepsPendingEdits`, on `QCOMPARE(after[0].status, EntryStatus::Unmodified);`

the new original already says "y"

**[Line 285](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_stringtable.cpp#L285)** · in `TestStringTable::detectsOneDrive`, above `const auto profile = env({{"USERPROFILE", "C:/Users/aabou"}});`

'/' so the path splits on every platform; the result uses native separators.

## `tst_tags.cpp`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_tags.cpp#L1-L3)** · above `#include "core/tags/TagBuilder.h"`

TagBuilder against values produced by the original tag\_builder.py (tests/fixtures/tag\_builder.json, from tools/parity/gen\_tag\_fixtures.py; the cases here mirror that script's), plus the settings-load migrations.

In `TestTags::shipWeaponDamageKeysAreRenamed`:

| Line | Code | Note |
|---|---|---|
| [210](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_tags.cpp#L210) | `QCOMPARE(c.classMapping.value(QStringLiteral("Physical"))[0], QStringLiteral("X"));` | renamed |
| [211](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_tags.cpp#L211) | `QVERIFY(!c.classMapping.contains(QStringLiteral("Bio")));` | orphan dropped |

**[Line 217](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_tags.cpp#L217)** · in `TestTags::newElementsAreBackfilledInPlace`, above `TagConfig c;`

A pre-2.1 commodities config: no "usage" between label and collection.

**[Line 224](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_tags.cpp#L224)** · in `TestTags::newElementsAreBackfilledInPlace`, on `QVERIFY(!c.elements[1].enabled);`

inherits the default (off)

**[Line 227](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_tags.cpp#L227)** · in `TestTags::newElementsAreBackfilledInPlace`, above `TagConfig comp = defaultConfig(QStringLiteral("components"));`

A pre-1.4.2 components config gains "type", disabled, at the end.

## `tst_text.cpp`

**[Lines 1–2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_text.cpp#L1-L2)** · above `#include "core/text/IniFile.h"`

Ports test\_ini\_encoding\_fallback.py (#251) and the INI parsing cases from test\_core.py / test\_favorite\_prefix\_whitespace.py.

**[Lines 16–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_text.cpp#L16-L17)** · above `QByteArray corruptedUtf8()`

Valid UTF-8 with plenty of multi-byte characters and ONE bare corrupt byte, with keys after it that a truncating parser would lose.

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_text.cpp#L29)** · above `QByteArray cp1252File()`

A whole file in Windows-1252: every high byte is invalid UTF-8 on its own.

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_text.cpp#L60)** · in `TestText::pythonStrip`, on `QStringLiteral("x"));`

Python counts these as whitespace

**[Line 136](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_text.cpp#L136)** · in `TestText::parseRules`, above `QCOMPARE(m.entries().last().first, QStringLiteral("dup"));`

Re-assigning keeps the original position, like a Python dict.

**[Line 141](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_text.cpp#L141)** · in `class TestText`, above `void unstrippedValuesKeepSpaces()`

\#100: a single-space favourite prefix must survive user.ini.

**[Line 144](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_text.cpp#L144)** · in `TestText::unstrippedValuesKeepSpaces`, on `const IniMap m = parseIni(QStringLiteral("vehicle_NameX= Cutlass\n"), false);`

`/*stripValues=*/` labelled the argument after it.

## `tst_userini.cpp`

**[Lines 1–3](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L1-L3)** · above `#include "core/user/UserIni.h"`

Ports test\_user\_ini\_backups.py, test\_user\_ini\_reset.py, test\_user\_ini\_autosave\_guard.py, test\_user\_data\_dir\_migration.py and test\_favorite\_prefix\_whitespace.py.

In `TestUserIni::savesOnlyModifiedEntriesVerbatim`:

| Line | Code | Note |
|---|---|---|
| [56](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L56) | `entry("same", "Same", "Same"),` | not an edit |
| [57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L57) | `entry("none", "Value", ""),` | not an edit |
| [58](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L58) | `entry("vehicle_NameX", "Cutlass", " Cutlass"),` | space favourite prefix (#100) |

**[Line 73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L73)** · in `TestUserIni::noBackupOnFirstSaveOrIdenticalSave`, on `QVERIFY(ini.save(m));`

same content, CRLF on disk vs LF in memory

**[Line 106](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L106)** · in `TestUserIni::backupRotationAndOrder`, on `QVERIFY(ini.backup().isEmpty());`

missing

**[Line 108](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L108)** · in `TestUserIni::backupRotationAndOrder`, on `QVERIFY(ini.backup().isEmpty());`

empty

**[Line 119](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L119)** · in `TestUserIni::backupRotationAndOrder`, above `const QString again1 = ini.backup(t0.addSecs(6));`

Same timestamp twice: the second gets a suffix instead of clobbering.

**[Line 133](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L133)** · in `TestUserIni::restoreIsReversible`, above `bool found = false;`

The pre-restore state was snapshotted.

**[Line 144](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L144)** · in `TestUserIni::resetRenamesOrDeletes`, on `QVERIFY(ini.reset().isEmpty());`

absent

**[Line 168](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L168)** · in `TestUserIni::autosaveGuard`, on `QVERIFY(ini.shouldAutosave(untouched));`

nothing on disk

**[Line 170](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L170)** · in `TestUserIni::autosaveGuard`, on `QVERIFY(ini.shouldAutosave(untouched));`

empty on disk

**[Line 172](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L172)** · in `TestUserIni::autosaveGuard`, on `QVERIFY(!ini.shouldAutosave(untouched));`

would truncate real edits

**[Line 188](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L188)** · in `TestUserIni::generatesFromDiff`, above `QCOMPARE(ini.generateFromDiff(dir.filePath(QStringLiteral("base.ini")),`

Never over an existing user.ini.

**[Line 206](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L206)** · in `TestUserIni::migrationCopiesWithoutOverwriting`, on `QVERIFY(QFileInfo::exists(oldRoot + QStringLiteral("/LIVE/cache/base.ini")));`

copy keeps originals

**[Line 222](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L222)** · in `TestUserIni::migrationMovePrunesAndKeepsConflicts`, on `QVERIFY(!QFileInfo::exists(oldRoot + QStringLiteral("/LIVE/cache")));`

emptied dir pruned

**[Line 224](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tests/core/tst_userini.cpp#L224)** · in `TestUserIni::migrationMovePrunesAndKeepsConflicts`, on `QByteArray("old"));`

conflict left in place
