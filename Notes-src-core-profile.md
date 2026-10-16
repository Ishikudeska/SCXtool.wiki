# Notes: `src/core/profile`

The comments that used to sit in the source files of `src/core/profile`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/profile`](Code-src-core-profile).

## `SettingsProfile.cpp`

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L22)** · above `constexpr QLatin1StringView kSmartCitizenMarker("SmartCitizen");`

Backups made by Smart Citizen carry this marker; they share our keys.

**[Line 35](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L35)** · above `bool isSafeChannel(const QString &channel)`

One plain path segment: no separators, no "." or "..", no drive.

**[Line 42](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L42)** · in `isSafeChannel`, on `return !(channel.size() >= 2 && channel[1] == u':');`

ntpath.splitdrive

**[Line 96](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L96)** · in `writeProfileZip`, above `if (auto r = add(kOverridesPrefix + it.key() + kUserIniSuffix, it.value().toUtf8()); !r)`

Forward slashes inside the zip, whatever the host.

**[Line 139](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L139)** · in `readProfileZip`, above `if (!schemaValue.isDouble() || schemaValue.toDouble() != double(schemaValue.toInteger()))`

An int, as json.loads would give: not a bool, not a fraction.

**[Line 156](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L156)** · in `readProfileZip`, above `if (const auto settingsBytes = read(kSettingsName)) {`

settings.json may be absent, but not corrupt.

**[Line 177](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L177)** · in `readProfileZip`, above `const QByteArrayView view(bytes->data(), qsizetype(bytes->size()));`

bytes.decode("utf-8"): strict, and a BOM stays part of the text.

**[Line 241](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.cpp#L241)** · in `reconcileImportedInstallPath`, on `settings.remove(QStringLiteral("game_install_path"));`

Smart Citizen's legacy key

## `SettingsProfile.h`

**[Lines 15–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L15-L24)** · above `namespace core::profile {`

Settings backups: one small zip with everything that makes an install the user's own, to move to another PC or restore after a fresh portable unzip.

```
manifest.json         app marker, schema, app version, time, mode, channels
settings.json         every setting except machine-local ones
overrides/<channel>/user.ini
```

Caches and backups are left out (they regenerate or are history). Reads Smart Citizen's own backups too, so its users can bring their setup over.

**[Lines 27–28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L27-L28)** · above `inline constexpr int kSchemaVersion = 1;`

Raised when the on-disk layout changes in a way older readers can't take; a newer backup is refused rather than half-restored.

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L32)** · on `inline const QString kSourceInstalled = QStringLiteral("registry");`

Smart Citizen's name for it

**[Line 37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L37)** · in `struct ProfileContents`, on `QMap<QString, QString> overrides;`

channel -> user.ini text

**[Lines 44–45](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L44-L45)** · above `QString defaultBackupFilename(QDate today = QDate::currentDate());`

"&lt;App>-Settings-Backup-YYYYMMDD.zip": no version, since backups move between versions.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L48)** · above `std::expected<int, QString> writeProfileZip(const QString &zipPath, const QVariantMap &settings,`

Returns the number of zip entries written.

**[Lines 54–57](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L54-L57)** · above `std::expected<ProfileContents, QString> readProfileZip(const QString &zipPath);`

Validates the manifest (an app marker this build knows, a schema it supports) and reads the settings and per-channel overrides. An override whose channel is not one plain path segment is ignored: the zip is untrusted and the channel becomes a folder name.

**[Lines 60–62](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L60-L62)** · above `bool isProfileExcludedKey(const QString &key, const QVariant &value = {});`

Keys that stay on this machine: install/data/cache paths, window and column layout, "\_"-prefixed migration markers, and data-source paths that are local files rather than URLs.

**[Lines 66–67](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L66-L67)** · above `int importSettingsValues(Settings &settings, const QVariantMap &values);`

Layers `values` over the current settings (excluded keys skipped); returns the number applied.

In `enum class InstallPathOutcome`:

| Line | Code | Note |
|---|---|---|
| [71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L71) | `Restored,` | the backup's install path is valid here |
| [72](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L72) | `Redetected,` | it was not; another install was found |
| [73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L73) | `None,` | nothing usable on this machine |

**[Lines 75–76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/profile/SettingsProfile.h#L75-L76)** · above `InstallPathOutcome reconcileImportedInstallPath(Settings &settings,`

A backup from another PC can name an install that does not exist here: keep it only when it is still a real install, else detect afresh.
