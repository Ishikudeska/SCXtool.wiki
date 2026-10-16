# `src/core/profile`

Settings backups: moving a whole setup to another PC, or restoring it after unzipping a fresh portable build.

Source: [`src/core/profile`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/profile)

Notes: [the comments that used to be in these files](Notes-src-core-profile), each linked to the line it described.

## `SettingsProfile.h` / `SettingsProfile.cpp`

A port of Smart Citizen's `settings_profile.py`. A backup is one small zip:

```
manifest.json                 app marker, schema version, app version, time, mode, channels
settings.json                 every setting except machine-local ones
overrides/<channel>/user.ini  each channel's edits
```

Caches and backups are left out: caches regenerate, and backups are history.

**Writing.** `exportSettingsValues(settings)` collects what to save; `writeProfileZip(...)` writes the zip with `engine::zip::ZipWriter`. `defaultBackupFilename()` gives `SCXtool-Settings-Backup-YYYYMMDD.zip`, with no version in the name since backups move between versions.

**Reading.** `readProfileZip(path)` validates and reads a backup:

- The manifest's app marker must be one this build knows: its own (`SCXtool`), its former name (`SmartCitizen++`), or the original Smart Citizen's (`SmartCitizen`). Smart Citizen users can bring their setup straight over, and the keys line up because `Settings` kept Smart Citizen's key names.
- The schema version must be one this build supports (`kSchemaVersion`, currently 1). A newer backup is refused rather than half-restored.
- The zip is treated as untrusted. Each channel name becomes a folder name, so an override whose channel isn't one plain path segment (no slashes, no `..`) is ignored.

**Applying.** `importSettingsValues(settings, values)` layers the backup's values over the current settings, skipping excluded keys, and returns how many it applied.

**Machine-local keys** (`isProfileExcludedKey`) are neither exported nor imported: the install, data and cache paths, window and column layout, `_`-prefixed migration markers, and data sources that are local file paths rather than URLs.

**The install path.** `reconcileImportedInstallPath(settings, detect)` handles a backup from another PC naming a Star Citizen install that doesn't exist here: it keeps the path if it's a real install on this machine, otherwise detects one afresh. The result is `Restored`, `Redetected` or `None`.

The Config page's export and import buttons drive this, through `app/ConfigController`. A real Smart Citizen backup (`tests/fixtures/smartcitizen_settings_backup.zip`) is used in the tests.
