# `src/core/profile`

Notes moved out of the source files in `src/core/profile`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`SettingsProfile.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp)

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L22)** · `constexpr QLatin1StringView kSmartCitizenMarker("SmartCitizen");`

> Backups made by Smart Citizen carry this marker; they share our keys.

**[Line 35](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L35)** · `bool isSafeChannel(const QString &channel)`

> One plain path segment: no separators, no "." or "..", no drive.

**[Line 42](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L42)** · `return !(channel.size() >= 2 && channel[1] == u':'); // ntpath.splitdrive`

> ntpath.splitdrive

**[Line 96](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L96)** · `if (auto r = add(kOverridesPrefix + it.key() + kUserIniSuffix, it.value().toUtf8()); !r)`

> Forward slashes inside the zip, whatever the host.

**[Line 137](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L137)** · `if (!schemaValue.isDouble() || schemaValue.toDouble() != double(schemaValue.toInteger()))`

> An int, as json.loads would give: not a bool, not a fraction.

**[Line 154](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L154)** · `if (const auto settingsBytes = read(kSettingsName)) {`

> settings.json may be absent, but not corrupt.

**[Line 175](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L175)** · `const QByteArrayView view(bytes->data(), qsizetype(bytes->size()));`

> bytes.decode("utf-8"): strict, and a BOM stays part of the text.

**[Line 239](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.cpp#L239)** · `settings.remove(QStringLiteral("game_install_path")); // Smart Citizen's legacy key`

> Smart Citizen's legacy key

## [`SettingsProfile.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h)

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L15-L24)** · `namespace core::profile {`

> Settings backups: one small zip with everything that makes an install the
> user's own, to move to another PC or restore after a fresh portable unzip.
>
>   manifest.json         app marker, schema, app version, time, mode, channels
>   settings.json         every setting except machine-local ones
>   overrides/&lt;channel&gt;/user.ini
>
> Caches and backups are left out (they regenerate or are history). Reads
> Smart Citizen's own backups too, so its users can bring their setup
> over. Ports settings_profile.py and AppSettings' export/import helpers.

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L27-L28)** · `inline constexpr int kSchemaVersion = 1;`

> Raised when the on-disk layout changes in a way older readers can't take;
> a newer backup is refused rather than half-restored.

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L32)** · `inline const QString kSourceInstalled = QStringLiteral("registry"); // Smart Citizen's name for it`

> Smart Citizen's name for it

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L37)** · `QMap<QString, QString> overrides; // channel -> user.ini text`

> channel -&gt; user.ini text

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L44-L45)** · `QString defaultBackupFilename(QDate today = QDate::currentDate());`

> "&lt;App&gt;-Settings-Backup-YYYYMMDD.zip": no version, since backups move
> between versions.

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L48)** · `std::expected<int, QString> writeProfileZip(const QString &zipPath, const QVariantMap &settings,`

> Returns the number of zip entries written.

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L54-L57)** · `std::expected<ProfileContents, QString> readProfileZip(const QString &zipPath);`

> Validates the manifest (an app marker this build knows, a schema it
> supports) and reads the settings and per-channel overrides. An override
> whose channel is not one plain path segment is ignored: the zip is
> untrusted and the channel becomes a folder name.

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L60-L62)** · `bool isProfileExcludedKey(const QString &key, const QVariant &value = {});`

> Keys that stay on this machine: install/data/cache paths, window and
> column layout, "_"-prefixed migration markers, and data-source paths
> that are local files rather than URLs.

**[Line 66](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L66-L67)** · `int importSettingsValues(Settings &settings, const QVariantMap &values);`

> Layers `values` over the current settings (excluded keys skipped);
> returns the number applied.

**[Line 71](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L71)** · `Restored,   // the backup's install path is valid here`

> the backup's install path is valid here

**[Line 72](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L72)** · `Redetected, // it was not; another install was found`

> it was not; another install was found

**[Line 73](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L73)** · `None,       // nothing usable on this machine`

> nothing usable on this machine

**[Line 75](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/profile/SettingsProfile.h#L75-L76)** · `InstallPathOutcome reconcileImportedInstallPath(Settings &settings,`

> A backup from another PC can name an install that does not exist here:
> keep it only when it is still a real install, else detect afresh.
