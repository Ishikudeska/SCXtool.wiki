# Packaging and releases

## App identity

`cmake/AppIdentity.cmake` is the single source of the app's identity. CMake writes it into `core/AppIdentity.h` (namespace `core::identity`), and the packaging scripts read it too.

| Variable | Value | Used for |
|---|---|---|
| `APP_NAME` | `SCXtool` | Display name; the default data folders (`Documents\SCXtool`, `%LOCALAPPDATA%\SCXtool`); the game-text stamps |
| `APP_ORG` | `SCXtool` | Qt organization name; the settings folder (`%APPDATA%\SCXtool`) |
| `APP_EXE_NAME` | `SCXtool` | The executable, the `.desktop` file and icon names on Linux, and the release files (`SCXtool-<version>-Setup.exe`). Keep it plain ASCII: GitHub renames release assets with symbols such as `+`. |
| `APP_VERSION` | e.g. `0.1.0` | The app's version; a release tag must be `v<APP_VERSION>` |
| `APP_USER_MODEL_ID` | `SCXtool.App` | Windows taskbar grouping |
| `APP_LEGACY_NAME` | `SCXtool` | The former name: its folders are migrated on first launch (`core/LegacyData`), and its stamps and settings backups are still recognized |
| `APP_UPDATE_REPO` | `Ishikudeska/SCXtool` | GitHub repository the update check reads. A cache variable: pass `-DAPP_UPDATE_REPO=` to turn the check off |
| `APP_PORTABLE` | `OFF` | Portable build: settings and data in `data\` beside the executable |

Changing `APP_NAME` or `APP_ORG` moves every user's settings and data folders. If you ever rename again, set `APP_LEGACY_NAME` to the previous name so `core/LegacyData` carries existing users over.

## Windows: installer and portable zip

`packaging/package.ps1` builds both into `dist/`:

```powershell
powershell -ExecutionPolicy Bypass -File packaging\package.ps1 [-SkipPortable] [-SkipInstaller] [-Iscc <path>]
```

1. Builds `mingw-release`, installs it into `dist\SCXtool\`, and runs `windeployqt` (through Qt's deploy script) to copy the Qt DLLs, plugins and QML modules beside the executable. Qt stays as DLLs, which keeps LGPL compliance simple.
2. Checks the folder would run on a clean machine: every DLL the executable and plugins import must be in the folder or ship with Windows.
3. Runs Inno Setup 6 on `packaging/installer.iss` to make `dist\SCXtool-<version>-Setup.exe`, if Inno Setup is installed.
4. Builds `mingw-release-portable` the same way and zips it as `dist\SCXtool-Portable-<version>.zip`.

The installer is per-user (no admin rights), installs to `%LOCALAPPDATA%\Programs\SCXtool`, and asks for the language, Simple or Advanced mode, the Star Citizen folder and the data folders, writing them to the app's `settings.ini`. Its `AppId` GUID must never change: that's how an upgrade finds the existing install. Uninstalling removes the program only; user data stays.

## Cutting a release

1. Set `APP_VERSION` in `cmake/AppIdentity.cmake` and merge it to `main`.
2. Tag that commit `v<version>` and push the tag:

   ```sh
   git tag v0.2.0 && git push origin v0.2.0
   ```

3. `.github/workflows/release.yml` checks the tag matches `APP_VERSION`, builds the installer and the portable zip, and publishes a GitHub release with both attached.

The same workflow runs on pull requests and by hand from the Actions tab; those runs upload the files as workflow artifacts without publishing anything.

## The in-app update check

`core/net/AppUpdater` asks GitHub for the latest release of `APP_UPDATE_REPO` and compares its tag with `APP_VERSION`. If the release is newer and has an asset named `<APP_EXE_NAME>-<anything>-Setup.exe`, the app offers to download it (checking its size and SHA-256 digest), runs it silently with `/SILENT /AUTOUPDATE=1`, and quits; the installer relaunches the app when it's done. Portable builds only report that an update exists.

Renaming `APP_EXE_NAME` changes the asset name the check looks for, so copies installed under the old name can't see releases under the new one.

## Linux

`cmake --install` on Linux installs a standard layout instead of the Windows folder:

| File | Installed to |
|---|---|
| The executable | `bin/SCXtool` |
| Desktop entry, from `packaging/linux/app.desktop.in` | `share/applications/SCXtool.desktop` |
| Icon (`app.svg` scalable, `app-small.svg` at 16 to 32 px) | `share/icons/hicolor/<size>/apps/SCXtool.svg` |
| `LICENSE`, `NOTICE`, the zstd, zlib and pugixml licenses | `share/licenses/SCXtool/` (or `SC_LICENSE_DIR`) |

### Arch package

`packaging/aur/PKGBUILD` builds `scxtool-git` from the latest commit on GitHub:

- It uses the system Qt, builds the app only (no tools), runs the tests in `check()`, and turns off the update check (`-DAPP_UPDATE_REPO=`) because pacman handles updates.
- zstd, zlib and pugixml are listed as sources with the same hashes as `cmake/Dependencies.cmake`, and CMake is pointed at them (`FETCHCONTENT_SOURCE_DIR_*`, `FETCHCONTENT_FULLY_DISCONNECTED`), so the build itself never uses the network.
- It replaces the package's former name, `smart-citizen-plus-plus-git`.

After changing the PKGBUILD, regenerate `.SRCINFO`:

```sh
cd packaging/aur && makepkg --printsrcinfo > .SRCINFO
```

To test the package against local, uncommitted changes, commit them in a scratch clone and point the PKGBUILD's git source at it with `git+file://<path>`; `makepkg` then builds exactly what you have.

`packaging/aur/install.sh` is the one-line installer the README points Arch users to: it installs `base-devel` and `git`, removes the old package if present, downloads the PKGBUILD from `main`, and runs `makepkg -si`. It isn't on the AUR yet, because AUR registration is closed.

Notes on the packaging files: [`packaging`](Notes-packaging) (the installer script and `package.ps1`) and [`packaging/aur`](Notes-packaging-aur).
