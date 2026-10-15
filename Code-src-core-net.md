# `src/core/net`

Notes moved out of the source files in `src/core/net`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`AppUpdater.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.cpp)

**[Line 32](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.cpp#L32)** · `v[static_cast<std::size_t>(i)] = parts[i].trimmed().toInt(&ok);`

> int() in Python accepts surrounding whitespace and a sign; digits are what matter here.

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.cpp#L78)** · `void wait(QNetworkReply *reply, const std::atomic<bool> *cancel)`

> Runs `reply` to completion, aborting on cancel.

**[Line 112](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.cpp#L112)** · `if (reply->attribute(QNetworkRequest::HttpStatusCodeAttribute).toInt() == 404) {`

> 404: the repository has no published release yet, so nothing is newer.

## [`AppUpdater.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L13-L15)** · `namespace core::net {`

> The in-app update check: GitHub's public /releases/latest for the
> configured repository (identity::kUpdateRepo), compared with this build's
> version, and a download of the release's installer. Ports app_updater.py.

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L20-L21)** · `std::optional<Version> parseVersion(const QString &text);`

> "1.2.3" or "v1.2" (missing parts are 0); nothing when it does not parse,
> which callers treat as "cannot compare", never as "equal".

**[Line 24](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L24)** · `bool isNewer(const QString &latest, const QString &current);`

> True only when both parse and `latest` is strictly newer.

**[Line 31](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L31)** · `QByteArray sha256; // lower-case hex, from the asset's "digest"`

> lower-case hex, from the asset's "digest"

**[Line 34](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L34-L37)** · `std::optional<InstallerAsset> pickInstallerAsset(const QJsonArray &assets, const QString &exeName);`

> The release asset named "&lt;exe&gt;-&lt;anything&gt;-Setup.exe" (case-insensitive,
> whole name), so portable zips and checksums are never picked. Only an
> https asset carrying GitHub's "sha256:&lt;hex&gt;" digest qualifies: the
> installer runs silently, so it is never run unverified.

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L44)** · `QString latest; // without a leading "v"`

> without a leading "v"

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L46)** · `QString notes; // the release body (Markdown)`

> the release body (Markdown)

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L51)** · `QUrl latestReleaseApi(const QString &repo);`

> The API address for a "owner/repo"; empty for an empty repo.

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L54-L55)** · `UpdateCheck checkForUpdate(const QString &repo, const QString &currentVersion, int timeoutMs = 10'000);`

> Blocking (own event loop): call from a worker thread. Disabled when no
> repository is configured.

**[Line 58](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/AppUpdater.h#L58-L61)** · `using DownloadProgress = std::function<void(qint64 done, qint64 total)>;`

> Streams the installer into `destDir` through a ".part" file renamed on
> completion, so a half download is never mistaken for an installer. The
> file must match the asset's size (when known) and SHA-256, or it is
> deleted. Returns the installer's path, or an error message in `error`.

## [`Downloader.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.cpp)

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.cpp#L26)** · `QByteArray httpDate(const QDateTime &when)`

> RFC 7231 IMF-fixdate, always in English.

## [`Downloader.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.h)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.h#L9-L13)** · `namespace core::net {`

> Fetching remote INI sources (a language's global.ini, a custom source's
> URL). Conditional GET from the cached copy's timestamp and ETag, so an
> unchanged file costs one round trip; the file is replaced atomically, and
> an HTML page (a github.com /blob/ link instead of a raw one) is refused
> rather than saved as an INI. Ports updater.py.

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.h#L18)** · `int timeoutMs = 60'000; // per transfer stall, as the Python's socket timeout`

> per transfer stall, as the Python's socket timeout

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.h#L33)** · `QByteArray userAgent();`

> "&lt;App&gt;/&lt;version&gt;": some hosts reject requests without a real User-Agent.

**[Line 36](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.h#L36)** · `bool looksLikeHtml(const QByteArray &contentType, QByteArrayView body);`

> True when `body` (or its Content-Type) is a web page, not a data file.

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/net/Downloader.h#L39-L40)** · `DownloadResult downloadIfChanged(const QUrl &url, const QString &dest, DownloadOptions options = {});`

> Blocking: runs its own event loop, so call it from a worker thread (any
> thread works). `dest`'s ETag is kept in "&lt;dest&gt;.etag".
