# Notes: `packaging`

The comments that used to sit in the source files of `packaging`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [Packaging and releases](Dev-Packaging).

## `installer.iss`

**[Lines 1–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L1-L17)** · above `#ifndef AppVersion`

Inno Setup 6 script for the installed (per-user) build.

Built by packaging/package.ps1, which passes:

```
/DAppVersion=<x.y.z>   APP_VERSION  \
/DAppName=<name>       APP_NAME      } from cmake/AppIdentity.cmake
/DAppExeName=<name>    APP_EXE_NAME /
/DSourceDir=<dir>      the `cmake --install` output (exe + Qt + licenses)
/DOutputDir=<dir>      where the Setup.exe goes
```

Per-user install (no admin): %LOCALAPPDATA%\\Programs\\&lt;AppName>. The wizard asks for the UI language, Simple or Advanced mode, the Star Citizen folder and the data/cache folders, and writes them to the app's settings file (%APPDATA%\\&lt;AppName>\\settings.ini). Uninstalling removes the program only; user data, settings and caches stay.

The Setup.exe is named &lt;AppExeName>-&lt;version>-Setup.exe: the in-app update check picks the release asset by that pattern.

**[Line 36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L36)** · above `#define AppOrg AppName`

Settings live in %APPDATA%\\&lt;APP\_ORG>; APP\_ORG is the app name.

**[Line 65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L65)** · above `Type: filesandordirs; Name: "{app}\*"`

A clean program folder on upgrade (user data lives elsewhere).

**[Lines 80–81](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L80-L81)** · above `Filename: "{app}\{#AppExe}"; Flags: nowait; Check: IsAutoUpdate`

In-app update: the app runs the installer with /SILENT /AUTOUPDATE=1 and quits; this relaunches it when the silent install is done.

**[Line 109](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L109)** · above `function ForSettings(const Path: String): String;`

QSettings reads '\\' in INI values as an escape: store forward slashes.

**[Lines 146–149](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L146-L149)** · above `function IsOneDriveSegment(const Seg: String): Boolean;`

OneDrive-synced folders make cache extraction slow and cleanup fail; the app warns too, but catching it here saves a move later. Mirrors core::onedrive::isOneDrivePath: under a OneDrive root from the environment, or any path segment named OneDrive / "OneDrive - Org".

**[Line 239](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L239)** · above `Result := IsAutoUpdate() and ((PageID = LanguagePage.ID) or (PageID = ModePage.ID) or`

A silent update keeps every saved choice.

**[Line 283](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/installer.iss#L283)** · above `if CompareText(RemoveBackslash(DataDirPage.Values[0]), DefaultDataDir()) = 0 then`

Defaults are left unset, so the app's own default applies.

## `package.ps1`

Sections: installed build + installer · portable build + zip

**[Lines 1–23](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/package.ps1#L1-L23)** · script help (`Get-Help`)

```
.SYNOPSIS
    Builds the release artifacts into dist/:
      dist/<exe>/                       installed-build folder (cmake --install)
      dist/<exe>-<ver>-Setup.exe        Inno Setup installer (when ISCC is found)
      dist/<exe>-Portable/              portable build folder
      dist/<exe>-Portable-<ver>.zip     portable zip
    where <exe> is APP_EXE_NAME from cmake/AppIdentity.cmake.

.DESCRIPTION
    Uses the mingw-release and mingw-release-portable CMake presets, so the
    Qt/MinGW paths come from CMakePresets.json. Qt is deployed as DLLs by
    windeployqt (through cmake --install). Run from any directory:

        powershell -ExecutionPolicy Bypass -File packaging\package.ps1

.PARAMETER SkipPortable
    Only build the installed variant.
.PARAMETER SkipInstaller
    Do not run Inno Setup even if it is installed.
.PARAMETER Iscc
    Path to ISCC.exe (default: Inno Setup 6 in Program Files, or on PATH).
```

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/package.ps1#L39)** · above `$identity = Get-Content (Join-Path $root "cmake\AppIdentity.cmake") -Raw`

The version is defined once, in cmake/AppIdentity.cmake.

**[Line 52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/package.ps1#L52)** · above `$env:PATH = "C:\Qt\Tools\mingw1310_64\bin;C:\Qt\6.12.0\mingw_64\bin;C:\Qt\Tools\Ninja;$env:PATH"`

windeployqt copies the MinGW runtime it finds on PATH.

**[Lines 57–60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/package.ps1#L57-L60)** · above `function Test-Deployment([string]$folder) {`

Fails if the folder would not run on a clean machine: every DLL that an exe, DLL or plugin in it imports must sit beside the exe or ship with Windows. Plugins are loaded at run time, so the ones the app cannot start or use HTTPS without are checked by name.

**[Lines 91–92](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/package.ps1#L91-L92)** · above `Invoke-Checked $cmake @("--preset", $preset) | Out-Host`

To the console, not the pipeline: a function returns everything its commands output, and only the folder path should come back.

### portable build + zip

**[Lines 134–135](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/package.ps1#L134-L135)** · above `$tar = Join-Path $env:SystemRoot "System32\tar.exe"`

Zip the folder itself, so it unpacks into one directory. Windows' tar writes '/' separators; PowerShell 5's Compress-Archive writes backslashes.
