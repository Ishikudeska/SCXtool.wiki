# `src/core/net`

The app's two network features: downloading community translations, and checking GitHub for a newer release. Both block while they wait, running their own event loop, so they're called from `TaskRunner` jobs rather than the GUI thread.

Source: [`src/core/net`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/net)

Notes: [the comments that used to be in these files](Notes-src-core-net), each linked to the line it described.

## `Downloader.h` / `Downloader.cpp`

`downloadIfChanged(url, dest, options)` fetches a remote INI: a language's community `global.ini`, or a custom source the user mapped. A port of `updater.py`.

- **Conditional GET.** The request sends the cached copy's timestamp (`If-Modified-Since`) and ETag (`If-None-Match`; the ETag is kept in `<dest>.etag`). An unchanged file costs one round trip and returns `Status::Unchanged`.
- **Atomic replace.** The new file only replaces the old one once fully downloaded.
- **HTML refused.** A common mistake is pasting a GitHub `/blob/` link instead of a raw one, which returns a web page. `looksLikeHtml(contentType, body)` detects that, and the download fails instead of saving a web page as `global.ini`.
- **User-Agent.** Some hosts reject requests without one, so every request sends `SCXtool/<version>` (`userAgent()`).
- `options.timeoutMs` is a stall timeout (no data for that long), 60 seconds by default as in the Python; `options.cancel` aborts.

`DownloadResult` reports `Downloaded`, `Unchanged`, `Failed` or `Cancelled`, with the HTTP status and an error message; `ok()` is true for the first two.

## `AppUpdater.h` / `AppUpdater.cpp`

The in-app update check, a port of `app_updater.py`. See also [Packaging and releases](Dev-Packaging#the-in-app-update-check).

- `checkForUpdate(repo, currentVersion)` asks GitHub's public API for the latest release of `identity::kUpdateRepo` and compares versions. The result is `UpToDate`, `Available` (with the new version, release page, release notes in Markdown, and the installer asset if there is one), `Failed`, or `Disabled` when no repository is configured (Linux packages build with an empty one).
- `parseVersion("v1.2")` accepts an optional `v` and treats missing parts as 0. Anything unparseable means "can't compare", never "equal", so a malformed tag never hides an update and never invents one. `isNewer` is true only when both parse and the latest is strictly newer.
- `pickInstallerAsset(assets, exeName)` chooses the asset named `<exe>-<anything>-Setup.exe` (case-insensitive, whole name), so portable zips and checksum files are never picked. Only an `https` asset carrying GitHub's `sha256:<hex>` digest qualifies: the installer later runs silently, so it's never run unverified.
- `downloadInstaller(asset, destDir, ...)` streams the installer to a `.part` file, checks its size and SHA-256 against the release, and only then renames it into place. A mismatch deletes the file. A half-finished download can never be mistaken for an installer.

Running the installer, and the UI around all this, is in `app/UpdateController`.
