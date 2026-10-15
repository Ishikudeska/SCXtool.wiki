# `tests/core`

Notes moved out of the source files in `tests/core`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CMakeLists.txt`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/CMakeLists.txt)

**[Line 38](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/CMakeLists.txt#L38)** · `sc_add_test(tst_core_pipeline`

> Builds P4K/DCB fixtures with the engine tests' builders.

**[Line 65](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/CMakeLists.txt#L65)** · `sc_add_test(tst_core_blueprints`

> The Kraken parity case reads Smart Citizen's own test fixture.

**[Line 87](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/CMakeLists.txt#L87)** · `sc_add_test(tst_core_generator`

> Replays tests/fixtures/generator_calls.json (tools/parity/gen_generator_fixtures.py).

## [`tst_apply.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L1-L4)** · `#include "core/apply/ApplyService.h"`

> Ports the merge_ini_files cases from test_ini_merger.py /
> test_ini_encoding_fallback.py, test_frontend_version_stamp.py,
> test_applied_file_validator.py, test_user_cfg.py and the apply pipeline
> (MainWindow.apply_to_game) against a fake Star Citizen folder.

**[Line 62](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L62)** · `void gameFileKeepsStructureAddsBomAndCrlf()`

> --- game file ------------------------------------------------------------

**[Line 80](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L80)** · `const QByteArray out = renderGameFile(`

> Keys lose ",P" and their padding; unmatched values stay byte-for-byte.

**[Line 103](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L103)** · `void frontendStamp()`

> --- stamps ---------------------------------------------------------------

**[Line 114](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L114)** · `QCOMPARE(frontend(m), once); // idempotent`

> idempotent

**[Line 163](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L163)** · `IniMap m = ini({{"Journal_A_Content", "Stock text"}, // unchanged: no stamp`

> unchanged: no stamp

**[Line 164](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L164)** · `{"Journal_B_Content", "Edited B"},   // changed: stamped`

> changed: stamped

**[Line 165](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L165)** · `{"Journal_New_Content", "Added"},    // not in stock: stamped`

> not in stock: stamped

**[Line 166](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L166)** · `{"Journal_A_Title", "Edited title"}, // title keys never stamped`

> title keys never stamped

**[Line 167](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L167)** · `{"Journal_C_From,P", "Sender"},      // nor "From" lines`

> nor "From" lines

**[Line 178](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L178)** · `stampJournalEntries(m, stock, kApp, QStringLiteral("2.3.1"));`

> Idempotent, and a version bump rolls the stamp forward.

**[Line 185](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L185)** · `IniMap back = ini({{"Journal_A_Content", R"(Stock text\n\n[Edited with Smart Citizen v1.0])"}});`

> A stamped value that matches stock once unstamped loses the stamp.

**[Line 191](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L191)** · `void validator()`

> --- validator ------------------------------------------------------------

**[Line 221](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L221)** · `void backupsRotateAtFive()`

> --- backups ----------------------------------------------------------------

**[Line 228](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L228)** · `QVERIFY(backups.backup(game).isEmpty()); // nothing to back up yet`

> nothing to back up yet

**[Line 234](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L234)** · `QFile f(game);`

> Distinct mtimes so "oldest" is well defined.

**[Line 253](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L253)** · `void userCfgCreatesAndAppends()`

> --- user.cfg ---------------------------------------------------------------

**[Line 293](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L293)** · `QCOMPARE(readAll(dir.filePath(QStringLiteral("user.cfg"))), original); // untouched`

> untouched

**[Line 308](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L308)** · `void appliesToFakeInstall()`

> --- the whole apply --------------------------------------------------------

**[Line 363](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L363)** · `in.sources.sources[kSourceGlobal] = ini({{"a", "1"}, {"b", "2"}, {"c", "3"}});`

> Stock claims a key base.ini lacks, so validation must fail.

**[Line 384](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L384)** · `entries[1].key = QStringLiteral("a"); // no custom value`

> no custom value

**[Line 387](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_apply.cpp#L387)** · `entries[2].originalValue = QStringLiteral("same"); // still an override, like the Python`

> still an override, like the Python

## [`tst_appupdater.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_appupdater.cpp)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_appupdater.cpp#L15)** · `class TestAppUpdater : public QObject`

> Mirrors tests/test_app_updater.py's cases for the pure helpers.

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_appupdater.cpp#L39)** · `QVERIFY(!isNewer(QStringLiteral("nightly"), QStringLiteral("2.3.1")));`

> Garbage on either side never prompts.

**[Line 71](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_appupdater.cpp#L71)** · `QVERIFY(!pickInstallerAsset(QJsonArray{asset("SCX-1.0-Setup.exe", "http://x/s.exe", 1)},`

> Never an installer that cannot be verified, or one fetched in the clear.

**[Line 84](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_appupdater.cpp#L84)** · `void verifiesDownloadedInstaller()`

> The download is kept only when its size and SHA-256 match the release.

**[Line 116](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_appupdater.cpp#L116)** · `QFile::copy(source, target); // restore for the next case`

> restore for the next case

**[Line 137](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_appupdater.cpp#L137-L138)** · `void liveRepository()`

> Opt-in (SCX_NETWORK_TESTS=1): the configured repository answers. A repo
> with no release yet counts as up to date.

## [`tst_blueprints.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L1-L6)** · `#include "core/Settings.h"`

> Blueprint Tracker core: the log scanner, owned-item matching, metadata
> and export. Ports test_blueprint_log_scanner.py, test_owned_items.py,
> test_blueprint_meta.py, test_blueprint_export.py,
> test_foreign_editor_blueprint_names.py and test_blueprint_scan_channels.py,
> and replays tools/parity/gen_blueprint_fixtures.py over the Kraken
> global.ini (tests/fixtures/blueprints.json).

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L59)** · `QString logEvent(const char *ts, const QString &name, int id = 1)`

> One authoritative received-blueprint line, as the game writes it.

**[Line 94](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L94)** · `const QString kDesc = s("POSTING: salvage run.\\n\\n<EM3>POTENTIAL BLUEPRINTS</EM3>"`

> A blueprint-bearing mission body (literal \n separators).

**[Line 99](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L99-L100)** · `const QString kDescWithFalsePositives = s("Handle this right and I'll give the main contractor Council Scrip."`

> A stray prose bullet before the header, region sub-headers inside the
> section, and a later section's bullet.

**[Line 146](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L146)** · `void parseSingleEvent()`

> ── log scanner ─────────────────────────────────────────────────────

**[Line 194](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L194)** · `const QString b =`

> The watermark is exclusive, and the latest timestamp ignores it.

**[Line 303](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L303)** · `void normalizeBasics()`

> ── normalizeItemName ───────────────────────────────────────────────

**[Line 357](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L357)** · `QCOMPARE(normalizeItemName(s("F-4 Blaster")), s("F-4 Blaster"));`

> Off unless the None style is configured.

**[Line 405](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L405)** · `void extractNames()`

> ── sections and [Owned] ────────────────────────────────────────────

**[Line 427](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L427)** · `QCOMPARE(extractBpItemNames(s("Grab that stuff for me.\\n- Ed\\n- H\\n- Wallace"`

> Anchored to the &lt;EM&gt; wrapper: the word in prose does not count.

**[Line 483](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L483)** · `QCOMPARE(applyOwnedToValue(out, set({"Antium Core"})), out);`

> Idempotent, and un-owning restores the original.

**[Line 515](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L515)** · `void resolveForeignNames()`

> ── foreign editors (#372) ──────────────────────────────────────────

**[Line 547](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L547)** · `r = repairForeignOwnedNames(set({"Cascade", "Fierell Cascade"}), set({"Cascade"}));`

> A narrower catalogue reproduces the data loss the wide one avoids.

**[Line 576](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L576)** · `void componentTags()`

> ── metadata ────────────────────────────────────────────────────────

**[Line 702](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L702)** · `const auto commodity = buildBlueprintMetadata(`

> Only mission descriptions are scanned (#354).

**[Line 783](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L783)** · `meta = buildBlueprintMetadata(`

> CIG's de-slugified key in place of the name.

**[Line 798](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L798)** · `meta = buildBlueprintMetadata(`

> A raw blueprint filename in place of the name.

**[Line 815](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L815)** · `void exportJson()`

> ── export / import ─────────────────────────────────────────────────

**[Line 906](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L906)** · `void ownedSettings()`

> ── settings ────────────────────────────────────────────────────────

**[Line 950](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L950)** · `st.setValue(s("blueprint_log_watermark/PTU"), s("2026-04-01T02:00:00+02:00"));`

> Python wrote other offsets too; garbage reads as unset.

**[Line 957](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_blueprints.cpp#L957)** · `void krakenParity()`

> ── parity with the Python over the Kraken global.ini ───────────────

## [`tst_generator.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L1-L5)** · `#include "core/enhancements/Crafting.h"`

> The enhancements generator's helpers against the original Python: every
> call Smart Citizen's own generator tests made (tests/fixtures/
> generator_calls.json, recorded by tools/parity/gen_generator_fixtures.py)
> is replayed here and must return the same value. Whole-file output is
> checked against real data by tests/parity/tst_parity_generator.

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L26)** · `struct Decoder`

> ── decoding the recorder's encoding ──────────────────────────────────

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L30)** · `std::vector<XmlDoc> docs; // keep parsed elements alive`

> keep parsed elements alive

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L63)** · `QList<std::pair<QString, QJsonValue>> items(const QJsonValue &v)`

> (key, value) pairs of a recorded str-keyed dict.

**[Line 95](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L95)** · `QJsonValue optStr(const QString &s)`

> ── encoding results the same way ─────────────────────────────────────

**[Line 165](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L165)** · `QJsonValue sortDicts(const QJsonValue &v)`

> Python dict order the C++ side doesn't keep (QHash/QMap): compare sorted.

**[Line 191](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L191)** · `struct Replay`

> ── the replay table ──────────────────────────────────────────────────

**[Line 245](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L245)** · `RouteExpandCache cache; // some tests seed it instead of a loc`

> some tests seed it instead of a loc

**[Line 470](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_generator.cpp#L470-L471)** · `void raisesPyErrors()`

> PyError is raised like Python's exception, caught by reference, and
> still a std::exception for the task runner's last-resort handler.

## [`tst_i18n.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_i18n.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_i18n.cpp#L1-L2)** · `#include "core/i18n/Translator.h"`

> UI text lookup. Ports test_i18n.py and test_available_languages.py, and
> loads every shipped ui.json.

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_i18n.cpp#L61)** · `QVERIFY(en.lookup(s("toolbar")).isNull()); // a section is not text`

> a section is not text

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_i18n.cpp#L145)** · `QCOMPARE(QCoreApplication::translate("QPlatformTheme", "Cancel"), s("Cancel"));`

> Qt's own English source strings pass through.

**[Line 168](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_i18n.cpp#L168)** · `void shippedLanguages()`

> Every shipped language parses and resolves.

## [`tst_loadout.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L1-L3)** · `#include "core/loadout/Catalog.h"`

> The ship loadout catalog over a small DataForge cache and vehicle XMLs
> written by the test: a ship with variants, the items it carries, and what
> the loadout adds up to.

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L39)** · `QByteArray item(const char *id, int ref, const char *type, const char *subType, int size,`

> An item record: AttachDef, then `components`.

**[Line 190](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L190-L192)** · `QByteArray stockLoadout(const char *wingGun = "GUN_S3")`

> The stock loadout: the nose entry names a gun but references the gimbal
> that holds its child entry; the wing entry names a gun and references a
> missile, which doesn't fit; the rack overrides one of its missiles.

**[Line 362](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L362)** · `writeFile(spaceships + QStringLiteral("acme_dart_showroom.xml"),`

> Same name and loadout: a copy that goes. Same name, other loadout: a variant that stays.

**[Line 405](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L405)** · `writeFile(vehicles + QStringLiteral("/modifications/acme_dart_rebuilt.xml"),`

> Replaces the whole &lt;Vehicle&gt;, as the Vanguard Sentinel's patch does.

**[Line 463](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L463)** · `QCOMPARE(names,`

> The AI copy is filtered, the showroom copy merged, the ballistic one kept apart.

**[Line 479](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L479)** · `QCOMPARE(base.vitalHp(), 3000.0); // the nose and body, not the wing under the body`

> the nose and body, not the wing under the body

**[Line 491](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L491)** · `QVERIFY(hasPort(base, "hardpoint_lifesupport")); // declared in the record, not the vehicle XML`

> declared in the record, not the vehicle XML

**[Line 494](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L494)** · `QCOMPARE(variant.mass, 25000.0);               // an Elem set the main part's mass`

> an Elem set the main part's mass

**[Line 495](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L495)** · `QVERIFY(!hasPort(variant, "hardpoint_extra")); // and skipped a port`

> and skipped a port

**[Line 498](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L498)** · `QCOMPARE(rebuilt.size, 4);      // its patch file replaced the whole <Vehicle>`

> its patch file replaced the whole &lt;Vehicle&gt;

**[Line 499](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L499)** · `QCOMPARE(rebuilt.mass, 1500.0); // then its Elem applied to the new part`

> then its Elem applied to the new part

**[Line 508](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L508)** · `QVERIFY(!f.catalog.item(QStringLiteral("SEAT"))); // not a loadout item type`

> not a loadout item type

**[Line 525](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L525)** · `QCOMPARE(w.timeToOverheat(), 5.0); // 50 heat at 10 shots of 1 a second`

> 50 heat at 10 shots of 1 a second

**[Line 526](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L526)** · `QCOMPARE(w.sustainedDps(), 100.0); // 5 s firing, 5 s locked out`

> 5 s firing, 5 s locked out

**[Line 529](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L529)** · `QCOMPARE(laser.fireRate, 120.0); // from the sequence's fire action`

> from the sequence's fire action

**[Line 533](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L533)** · `QVERIFY(near(laser.sustainedDps(), 500.0 / 11));`

> 10 shots of 50 over 5 s emptying + 1 s delay + 5 s refilling at 2 a second.

**[Line 535](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L535)** · `QVERIFY(near(laser.sustainedDps(0.5), 500.0 / 16)); // refilling at half power`

> refilling at half power

**[Line 551](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L551)** · `QCOMPARE(qd.fuelPerGm, 0.005); // the travelling state's 5 micro units: 5 mSCU a gigametre`

> the travelling state's 5 micro units: 5 mSCU a gigametre

**[Line 576](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L576-L577)** · `QCOMPARE(itemAt(l, "hardpoint_nose"), QStringLiteral("GIMBAL_S3"));`

> The nose entry's reference holds its child entry: the gimbal wins
> over the named gun, and the child replaces the gimbal's own gun.

**[Line 580](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L580)** · `QCOMPARE(itemAt(l, "hardpoint_wing"), QStringLiteral("GUN_S3"));`

> The wing's reference is a missile, which doesn't fit: the named gun.

**[Line 582](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L582)** · `QCOMPARE(itemAt(l, "hardpoint_rack/missile_01_attach"), QStringLiteral("MISSILE_S2"));`

> The rack keeps its own first missile and takes the ship's second.

**[Line 587](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L587)** · `QVERIFY(!l.find(QStringLiteral("hardpoint_seat"))); // its item isn't in the catalog`

> its item isn't in the catalog

**[Line 601](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L601)** · `QCOMPARE(ids, QStringList({QStringLiteral("GUN_S3"), QStringLiteral("GIMBAL_S3"),`

> Size 3 guns and gimbals by name; not the size 2 gun, missiles or racks.

**[Line 607](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L607)** · `QCOMPARE(ids, QStringList({QStringLiteral("QD_S1")})); // an UNDEFINED subtype goes in a QDrive port`

> an UNDEFINED subtype goes in a QDrive port

**[Line 609](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L609)** · `QVERIFY(!l.setItem(QStringLiteral("hardpoint_nose"), QStringLiteral("GUN_S2"))); // too small`

> too small

**[Line 610](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L610)** · `QVERIFY(!l.setItem(QStringLiteral("hardpoint_armor"), QString()));               // not editable`

> not editable

**[Line 615](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L615)** · `QCOMPARE(itemAt(l, "hardpoint_nose/hardpoint_class_2"), QStringLiteral("GUN_S3")); // the gimbal's own`

> the gimbal's own

**[Line 619](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L619)** · `const auto saved = l.entries();`

> A saved loadout comes back the same on the stock ship.

**[Line 627](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L627)** · `QCOMPARE(restored.apply({{QStringLiteral("hardpoint_gone"), QStringLiteral("GUN_S3")}}), 1);`

> Entries for slots that are gone are skipped.

**[Line 642](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L642-L643)** · `QCOMPARE(find(cs, QStringLiteral("weapons")).max, 4);`

> 12 pips: cooler 1, shields 1 + 1, life support 1, weapons 2 of 4,
> engines 2 of 4; then weapons to 4 and engines to 4 (12).

**[Line 649](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L649)** · `QCOMPARE(find(cs, QStringLiteral("hardpoint_quantum_drive")).pips, 0); // SCM mode`

> SCM mode

**[Line 666](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L666)** · `QCOMPARE(t.shieldHp, 1000.0); // an unpowered generator holds nothing`

> an unpowered generator holds nothing

**[Line 684](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L684)** · `QCOMPARE(t.alpha, 70.0);     // laser 50 + gun 20`

> laser 50 + gun 20

**[Line 685](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L685)** · `QCOMPARE(t.burstDps, 300.0); // 100 + 200`

> 100 + 200

**[Line 700](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L700)** · `QCOMPARE(t.quantumRange, 100.0); // 0.5 SCU at 5 mSCU a gigametre`

> 0.5 SCU at 5 mSCU a gigametre

**[Line 712](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L712-L713)** · `QVERIFY(near(quantumTravelTime(qd, 6.25e9), 150.0));`

> Ramp: 50 s to half speed (1.25e9 m), 25 s more to full (1.875e9 m),
> each way: 150 s and 6.25e9 m; the rest at full speed.

**[Line 716](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L716)** · `QVERIFY(near(quantumTravelTime(qd, 2e9), 2 * std::sqrt(2 * 1e9 / 1e6)));`

> Too short to reach half speed: accelerate and brake at stage one.

**[Line 727](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L727)** · `QCOMPARE(e.deflected, 1);`

> The gun's 20 physical glances off 25 deflection; the laser doesn't.

**[Line 729](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L729-L730)** · `const double laser = 500.0 / 11;`

> Shields: the laser's energy is fully absorbed and not resisted,
> the gun's physical 40% absorbed, 20% of that resisted.

**[Line 734](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_loadout.cpp#L734-L735)** · `QVERIFY(near(e.killTime, e.shieldTime + 3000 / (laser * 0.5)));`

> Nothing bleeds through while they're up (the laser is all
> absorbed, the gun deflected); then the laser at half through armor.

## [`tst_merge.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L1-L2)** · `#include "core/merge/Merger.h"`

> Ports test_ini_merger.py, test_status_classification.py and the category
> cases from test_core.py / string_model.py, plus load_source_files.

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L53)** · `void categories_data()`

> --- categories --------------------------------------------------------

**[Line 107](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L107)** · `void shortUntaggedSiblingLoses()`

> --- sync_key_variants -------------------------------------------------

**[Line 109](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L109)** · `void shortUntaggedSiblingLoses()`

> The 7SA pair: the short untagged sibling must not win.

**[Line 119](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L119)** · `void scitemVariantCanWin()`

> The Taiga pair: the _SCItem variant can be the right one.

**[Line 149](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L149)** · `void tieKeepsFirstInOrder()`

> Python's max() keeps the first of equal-length candidates.

**[Line 157](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L157)** · `void scopeGuards_data()`

> #255: only item_Name*/item_Desc* keys take part.

**[Line 200](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L200)** · `QCOMPARE(canonicalItemKey(QStringLiteral("item_Name_QDRV_RSI_S02_Hemera")),`

> Expected values computed with the original Python _get_canonical_key.

**[Line 205](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L205)** · `QCOMPARE(canonicalItemKey(QStringLiteral("item_Name_GMISL_X")), QStringLiteral("itemnameg_mislx"));`

> "gmisl" is replaced after "misl", which has already split it.

**[Line 211](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L211)** · `void laterSourcesWinUserLast()`

> --- merge_sources_by_hierarchy -------------------------------------------

**[Line 225](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L225)** · `QCOMPARE(r.entries().first().first, QStringLiteral("key1")); // first source's order leads`

> first source's order leads

**[Line 238](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L238)** · `void status()`

> --- status ---------------------------------------------------------------

**[Line 254](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L254)** · `void buildsEntriesWithStatusAndCategory()`

> --- load_source_files ----------------------------------------------------

**[Line 271](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L271)** · `QVERIFY(!findEntry(entries, QStringLiteral("vehicle_NameANVL_Carrack_short"))); // short names skipped`

> short names skipped

**[Line 316](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_merge.cpp#L316)** · `files.enhancementFileIds = {QStringLiteral("component_descs")}; // ships disabled`

> ships disabled

## [`tst_missions.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L1-L3)** · `#include "core/missions/Catalog.h"`

> The mission catalog over a small DataForge cache written by the test:
> tags, places, organizations, a mission type, mission broker entries and a
> contract generator with a template.

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L34)** · `const QByteArray kTags = "root\tLocationType\t\n"`

> guid, name, parent. Tag ids need not look like GUIDs.

**[Line 88](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L88)** · `QByteArray locationValue(const char *positive, const char *negative = "", const char *produces = "")`

> A location search property: positive and negative General tags.

**[Line 122](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L122)** · `writeFile(r + s("missiondata/pu_locations/outposts/outpost_stanton1_bravo.xml"),`

> No system tags: placed by its record name, on Stanton 1.

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L145)** · `writeFile(r + s("reputation/rewards/missionrewards_reputation/gain.xml"),`

> Reputation: amounts, a faction, a track and a rank.

**[Line 160](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L160)** · `writeFile(`

> A blueprint pool: its item named from the item record its file matches.

**[Line 310](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L310)** · `QCOMPARE(text(u"loc_charlie"), s("Charlie Outpost")); // the key's case differs`

> the key's case differs

**[Line 311](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L311)** · `QCOMPARE(text(u"@loc_nope"), QString());              // CIG's placeholder`

> CIG's placeholder

**[Line 319](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L319)** · `QCOMPARE(catalog_.places.size(), std::size_t(3)); // the disabled one is left out`

> the disabled one is left out

**[Line 321](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L321)** · `QCOMPARE(catalog_.places[0].system, s("Stanton")); // from its record name`

> from its record name

**[Line 325](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L325)** · `QCOMPARE(catalog_.missions.size(), std::size_t(4)); // not-for-release entries are left out`

> not-for-release entries are left out

**[Line 333](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L333)** · `QCOMPARE(m->titleVariants, 2); // the missing option doesn't count`

> the missing option doesn't count

**[Line 343](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L343)** · `QCOMPARE(m->locations.size(), std::size_t(2));`

> The combined value and the property inside it are one place to go.

**[Line 348](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L348)** · `QCOMPARE(placeNames(catalog_, m->locations[1]), QStringList{s("Bravo Outpost")});`

> A search for Stanton finds a place on Stanton 1; Charlie is on Pyro.

**[Line 350](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L350)** · `QCOMPARE(m->reputation.size(), std::size_t(2));`

> The first outcome is success; failing and abandoning lose the same, listed once.

**[Line 363](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L363)** · `QStringList{s("Bravo Outpost")}); // not the lawless one`

> not the lawless one

**[Line 375](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L375)** · `QCOMPARE(m->description, s("Pick up at Charlie Outpost."));`

> The contract's search replaces the template's: an outpost that produces hydrogen.

**[Line 378](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L378)** · `QCOMPARE(m->locations[0].token, s("Location")); // kept from the template`

> kept from the template

**[Line 379](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L379)** · `QCOMPARE(m->giver, s("Contract Co"));           // the generator's string param`

> the generator's string param

**[Line 380](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L380)** · `QCOMPARE(m->category, s("Delivery"));           // the template's type`

> the template's type

**[Line 384](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L384)** · `QCOMPARE(m->reputation.size(), std::size_t(2));`

> Reputation by its outcome flags; the rank from minStanding.

**[Line 389](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L389)** · `QCOMPARE(m->blueprints.size(), std::size_t(1));`

> The pool's item is named from its item record; an unknown pool is skipped.

**[Line 404](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L404)** · `QCOMPARE(m->giver, s("Couriers Guild / Second Couriers"));`

> Found by tag: either organization, so both names.

**[Line 406](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L406)** · `QCOMPARE(m->category, s("Guild")); // no type: the generator's folder`

> no type: the generator's folder

**[Line 415](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L415)** · `f.search = s("charlie"); // a place name only`

> a place name only

**[Line 435](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L435)** · `f.search = s("test rifle"); // a blueprint`

> a blueprint

**[Line 437](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L437)** · `f.search = s("covalex shipping"); // a reputation faction`

> a reputation faction

**[Line 450](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_missions.cpp#L450)** · `void oldCacheHasNoPlaces()`

> A cache from before the catalog: missions, but no places.

## [`tst_pipeline.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L1-L2)** · `#include "../engine/DcbBuilder.h"`

> Extraction (base.ini + DataForge cache) and the DataForge patcher. Ports
> test_dataforge_patcher.py and the freshness cases of test_pak_extraction.py.

**[Line 41](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L41)** · `std::vector<std::uint8_t> buildDcb()`

> Two records in a kept subtree, one outside it.

**[Line 110](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L110)** · `QCOMPARE(readAll(base), QByteArray("\xEF\xBB\xBFkey=Value\r\n")); // byte for byte, BOM included`

> byte for byte, BOM included

**[Line 113](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L113-L114)** · `archive.reset();`

> A patched (resized) Data.p4k makes it stale. The open archive
> refuses writers, as the launcher would be refused, so close it.

**[Line 145](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L145)** · `!QFileInfo::exists(records + QStringLiteral("/tagdatabase/dropped.xml"))); // not a kept subtree`

> not a kept subtree

**[Line 150](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L150)** · `writeFile(records + QStringLiteral("/entities/scitem/stale.xml"), "old build");`

> A rebuild replaces the tree (stale files from an older build go).

**[Line 155](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L155)** · `QVERIFY(QDir(cache + QStringLiteral("/raw")).removeRecursively());`

> A stamp without content is not fresh.

**[Line 160](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L160-L161)** · `void writesTagTable()`

> Tags share the tag database's file, so the table is how they reach the
> cache: one line per tag, with the parent its children list implies.

**[Line 200](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L200)** · `QVERIFY(QFileInfo::exists(dataForgeTagTablePath(cache))); // empty here: the fixture has no tags`

> empty here: the fixture has no tags

**[Line 203](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L203)** · `QVERIFY(QFileInfo(dataForgeVehiclesDir(cache)).isDir()); // empty: the fixture has no vehicles`

> empty: the fixture has no vehicles

**[Line 227](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L227)** · `QCOMPARE(readAll(out + QStringLiteral("/aegs_test.xml")),`

> Names lower-cased, so ship records' lower-case paths find them.

**[Line 272](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L272)** · `QCOMPARE(report.editsMismatched, 1); // "new" is neither expected nor set: left alone`

> "new" is neither expected nor set: left alone

**[Line 275](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L275)** · `QByteArray expected = kKeptXml;`

> Rewritten in unforge's format, only the value changed.

**[Line 300](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L300)** · `const QString root = QStringLiteral(SC_SOURCE_DIR "/resources/patches");`

> The real patch files shipped in resources/patches.

**[Line 330](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L330)** · `QCOMPARE(applyLocstringWorkarounds(entries, workarounds), 0); // already applied`

> already applied

**[Line 334](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_pipeline.cpp#L334)** · `QCOMPARE(applyLocstringWorkarounds(other, workarounds), 0); // source key not here`

> source key not here

## [`tst_services.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L1-L4)** · `#include "core/EnginePaths.h"`

> Settings backups, loc-packs, downloads, logging, crash reports and
> progress. Ports test_settings_profile.py, test_locpack_exporter.py and
> test_progress_sink.py; tests/fixtures/smartcitizen_settings_backup.zip
> was written by Smart Citizen's own write_profile_zip.

**[Line 55](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L55)** · `QMap<QString, QByteArray> zipEntries(const QString &path)`

> name -&gt; content of every entry in a zip.

**[Line 85](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L85-L86)** · `class TinyHttp : public QObject`

> A one-request-per-connection HTTP server driven by the test's event loop
> (downloadIfChanged spins a nested one).

**[Line 104](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L104)** · `return; // hang: never answer`

> hang: never answer

**[Line 140](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L140)** · `void profileRoundTrip()`

> ── settings backups ────────────────────────────────────────────────

**[Line 258](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L258)** · `QCOMPARE(target.favoritePrefix(), s("*")); // layered, not replaced`

> layered, not replaced

**[Line 296](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L296)** · `void locPack()`

> ── loc-packs ───────────────────────────────────────────────────────

**[Line 317](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L317)** · `void downloadThenNotModified()`

> ── downloads ───────────────────────────────────────────────────────

**[Line 375](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L375)** · `TinyHttp http([](const QByteArray &) { return QByteArray(); }); // never answers`

> never answers

**[Line 387](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L387)** · `void logRingAndFile()`

> ── logging and crash reports ───────────────────────────────────────

**[Line 395](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L395)** · `hub.install(file, /*debug=*/true);`

> debug=

**[Line 412](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L412)** · `hub.install({}, false); // detach the file before the temp dir goes`

> detach the file before the temp dir goes

**[Line 433](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_services.cpp#L433)** · `void progressSink()`

> ── progress ────────────────────────────────────────────────────────

## [`tst_settings.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L1-L3)** · `#include "core/AppIdentity.h"`

> Settings, path layout and install discovery. Ports the relevant cases of
> test_language_paths.py, test_cache_dir.py, test_sc_install_root.py and
> test_sc_install_scan_picks_live.py.

**[Line 28](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L28)** · `f.flush(); // or closing would write after, and reset, the timestamp`

> or closing would write after, and reset, the timestamp

**[Line 63](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L63)** · `s.setActiveChannel(QStringLiteral("NOT-A-CHANNEL")); // ignored`

> ignored

**[Line 77](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L77)** · `s.setValue(QStringLiteral("tag_builder/components/config"), QStringLiteral("{\"a\":1}"));`

> Slash keys round-trip (the reason Smart Citizen avoided INI files).

**[Line 100](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L100)** · `tags::TagConfig com = tags::defaultConfig(QStringLiteral("commodities"));`

> Commodities' "none" separator is upgraded once, then left alone.

**[Line 133](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L133)** · `s.setMissionHeaderEmTag(QStringLiteral("EM1")); // removed in 1.5.0: reads as the default`

> removed in 1.5.0: reads as the default

**[Line 135](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L135)** · `s.setMissionDetailField(QStringLiteral("nonsense"), false); // ignored`

> ignored

**[Line 153](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L153)** · `s.setValue(QStringLiteral("mission_field/blueprint_tag"), false);`

> The pre-2.2 blueprint_tag/ace toggles carry into the title tags once.

**[Line 236](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L236)** · `QVERIFY(p.p4kPath().isEmpty()); // no install configured`

> no install configured

**[Line 262](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L262)** · `QVERIFY(installedChannels(root).isEmpty()); // no Data.p4k yet`

> no Data.p4k yet

**[Line 268](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L268)** · `void picksTheLiveInstall()`

> #370: an abandoned install must not beat the one the launcher patches.

**[Line 277](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_settings.cpp#L277)** · `touch(live + QStringLiteral("/PTU/Data.p4k"), old.addDays(400)); // any channel counts`

> any channel counts

## [`tst_stringtable.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L1-L3)** · `#include "core/model/StringTable.h"`

> The String Editor's table logic. Ports test_ship_sort_prefix.py,
> test_entry_filter.py, test_favorite_toggle_stranded.py and
> test_onedrive.py.

**[Line 97](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L97)** · `StringEntry desc =`

> A description can't be starred, but a stranded prefix comes off.

**[Line 111](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L111)** · `StringEntry plain = entry(QStringLiteral("ui_y"), category::kOther, QStringLiteral("y"));`

> An empty prefix never touches non-name rows.

**[Line 153](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L153)** · `fav.favoritesOnly = true; // the starred description row doesn't count`

> the starred description row doesn't count

**[Line 169](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L169)** · `FilterCriteria search; // key, default, current and custom values`

> key, default, current and custom values

**[Line 172](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L172)** · `search.searchText = QStringLiteral("AVENGER"); // matching ignores case either way`

> matching ignores case either way

**[Line 180](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L180)** · `search.category = category::kShips; // combines with the other filters`

> combines with the other filters

**[Line 187](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L187)** · `bp.bpDescsOnly = true; // the commodity's colliding header is not a mission`

> the commodity's colliding header is not a mission

**[Line 227](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L227)** · `sortIndices(rows, entries, {}, ColCurrent, true, false, kFav, {}); // ties keep their order`

> ties keep their order

**[Line 261](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L261)** · `QCOMPARE(after[0].status, EntryStatus::Unmodified); // the new original already says "y"`

> the new original already says "y"

**[Line 285](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_stringtable.cpp#L285)** · `const auto profile = env({{"USERPROFILE", "C:/Users/aabou"}});`

> '/' so the path splits on every platform; the result uses native separators.

## [`tst_tags.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_tags.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_tags.cpp#L1-L3)** · `#include "core/tags/TagBuilder.h"`

> TagBuilder against values produced by the original tag_builder.py
> (tests/fixtures/tag_builder.json, from tools/parity/gen_tag_fixtures.py;
> the cases here mirror that script's), plus the settings-load migrations.

**[Line 210](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_tags.cpp#L210)** · `QCOMPARE(c.classMapping.value(QStringLiteral("Physical"))[0], QStringLiteral("X")); // renamed`

> renamed

**[Line 211](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_tags.cpp#L211)** · `QVERIFY(!c.classMapping.contains(QStringLiteral("Bio")));                           // orphan dropped`

> orphan dropped

**[Line 217](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_tags.cpp#L217)** · `TagConfig c;`

> A pre-2.1 commodities config: no "usage" between label and collection.

**[Line 224](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_tags.cpp#L224)** · `QVERIFY(!c.elements[1].enabled); // inherits the default (off)`

> inherits the default (off)

**[Line 227](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_tags.cpp#L227)** · `TagConfig comp = defaultConfig(QStringLiteral("components"));`

> A pre-1.4.2 components config gains "type", disabled, at the end.

## [`tst_text.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp#L1-L2)** · `#include "core/text/IniFile.h"`

> Ports test_ini_encoding_fallback.py (#251) and the INI parsing cases from
> test_core.py / test_favorite_prefix_whitespace.py.

**[Line 16](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp#L16-L17)** · `QByteArray corruptedUtf8()`

> Valid UTF-8 with plenty of multi-byte characters and ONE bare corrupt
> byte, with keys after it that a truncating parser would lose.

**[Line 29](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp#L29)** · `QByteArray cp1252File()`

> A whole file in Windows-1252: every high byte is invalid UTF-8 on its own.

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp#L60)** · `QStringLiteral("x")); // Python counts these as whitespace`

> Python counts these as whitespace

**[Line 136](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp#L136)** · `QCOMPARE(m.entries().last().first, QStringLiteral("dup"));`

> Re-assigning keeps the original position, like a Python dict.

**[Line 141](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp#L141)** · `void unstrippedValuesKeepSpaces()`

> #100: a single-space favourite prefix must survive user.ini.

**[Line 144](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_text.cpp#L144)** · `const IniMap m = parseIni(QStringLiteral("vehicle_NameX= Cutlass\n"), /*stripValues=*/false);`

> stripValues=

## [`tst_userini.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp)

**[Line 1](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L1-L3)** · `#include "core/user/UserIni.h"`

> Ports test_user_ini_backups.py, test_user_ini_reset.py,
> test_user_ini_autosave_guard.py, test_user_data_dir_migration.py and
> test_favorite_prefix_whitespace.py.

**[Line 56](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L56)** · `entry("same", "Same", "Same"),                 // not an edit`

> not an edit

**[Line 57](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L57)** · `entry("none", "Value", ""),                    // not an edit`

> not an edit

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L58)** · `entry("vehicle_NameX", "Cutlass", " Cutlass"), // space favourite prefix (#100)`

> space favourite prefix (#100)

**[Line 73](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L73)** · `QVERIFY(ini.save(m)); // same content, CRLF on disk vs LF in memory`

> same content, CRLF on disk vs LF in memory

**[Line 106](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L106)** · `QVERIFY(ini.backup().isEmpty()); // missing`

> missing

**[Line 108](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L108)** · `QVERIFY(ini.backup().isEmpty()); // empty`

> empty

**[Line 119](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L119)** · `const QString again1 = ini.backup(t0.addSecs(6));`

> Same timestamp twice: the second gets a suffix instead of clobbering.

**[Line 133](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L133)** · `bool found = false;`

> The pre-restore state was snapshotted.

**[Line 144](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L144)** · `QVERIFY(ini.reset().isEmpty()); // absent`

> absent

**[Line 168](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L168)** · `QVERIFY(ini.shouldAutosave(untouched)); // nothing on disk`

> nothing on disk

**[Line 170](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L170)** · `QVERIFY(ini.shouldAutosave(untouched)); // empty on disk`

> empty on disk

**[Line 172](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L172)** · `QVERIFY(!ini.shouldAutosave(untouched)); // would truncate real edits`

> would truncate real edits

**[Line 188](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L188)** · `QCOMPARE(ini.generateFromDiff(dir.filePath(QStringLiteral("base.ini")),`

> Never over an existing user.ini.

**[Line 206](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L206)** · `QVERIFY(QFileInfo::exists(oldRoot + QStringLiteral("/LIVE/cache/base.ini"))); // copy keeps originals`

> copy keeps originals

**[Line 222](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L222)** · `QVERIFY(!QFileInfo::exists(oldRoot + QStringLiteral("/LIVE/cache"))); // emptied dir pruned`

> emptied dir pruned

**[Line 224](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/tests/core/tst_userini.cpp#L224)** · `QByteArray("old")); // conflict left in place`

> conflict left in place
