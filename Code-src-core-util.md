# `src/core/util`

Notes moved out of the source files in `src/core/util`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`OneDrive.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/OneDrive.cpp)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/OneDrive.cpp#L9)** · `QString normalized(const QString &path)`

> os.path.normcase(os.path.normpath(p)) on Windows.

## [`OneDrive.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/OneDrive.h)

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/OneDrive.h#L7-L9)** · `namespace core::onedrive {`

> OneDrive can dehydrate or empty files it syncs, which has cost users their
> user.ini (#172); the app warns when its data folder is inside OneDrive.
> Ports onedrive.py.

**[Line 12](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/OneDrive.h#L12)** · `QStringList roots(const QProcessEnvironment &env = QProcessEnvironment::systemEnvironment());`

> OneDrive roots from %OneDrive%, %OneDriveConsumer%, %OneDriveCommercial%.

**[Line 15](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/OneDrive.h#L15-L16)** · `bool isOneDrivePath(const QString &path,`

> At or under a OneDrive root, or containing a "OneDrive" / "OneDrive - Org"
> path segment.

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/OneDrive.h#L20-L21)** · `QString suggestLocalDataDir(const QString &appName,`

> %USERPROFILE%\Documents\&lt;appName&gt;: the real local Documents even when the
> shell's Documents is redirected into OneDrive.

## [`Progress.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/Progress.cpp)

**[Line 83](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/Progress.cpp#L83)** · `std::apply(callback_, payload);`

> Outside the lock: the callback may post to the UI or call back in.

## [`Progress.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/Progress.h)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/Progress.h#L14-L15)** · `namespace core {`

> Progress and cancellation for work that fans out over threads. Ports
> progress_sink.py and perf.py.

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/Progress.h#L18-L21)** · `class ProgressSink`

> Workers call advance() from any thread; updates are coalesced into one
> (completed, total, message) and passed to the callback at most every
> `minInterval`, except that total changes, flush() and reaching the total
> always report. Identical repeats are dropped.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/Progress.h#L51)** · `class CancelToken`

> A shareable cancel flag; the engine takes flag().

**[Line 65](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/util/Progress.h#L65-L66)** · `class PerfTimer`

> Logs "&lt;name&gt;: 1.234s" to the scx.perf category (debug) when it goes out of
> scope. Costs nothing measurable when debug logging is off.
