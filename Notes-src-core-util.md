# Notes: `src/core/util`

The comments that used to sit in the source files of `src/core/util`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/util`](Code-src-core-util).

## `OneDrive.cpp`

**[Line 9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/OneDrive.cpp#L9)** · above `QString normalized(const QString &path)`

os.path.normcase(os.path.normpath(p)) on Windows.

## `OneDrive.h`

**[Lines 7–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/OneDrive.h#L7-L8)** · above `namespace core::onedrive {`

OneDrive can dehydrate or empty files it syncs, which has cost users their user.ini (#172); the app warns when its data folder is inside OneDrive.

**[Line 11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/OneDrive.h#L11)** · above `QStringList roots(const QProcessEnvironment &env = QProcessEnvironment::systemEnvironment());`

OneDrive roots from %OneDrive%, %OneDriveConsumer%, %OneDriveCommercial%.

**[Lines 14–15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/OneDrive.h#L14-L15)** · above `bool isOneDrivePath(const QString &path,`

At or under a OneDrive root, or containing a "OneDrive" / "OneDrive - Org" path segment.

**[Lines 19–20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/OneDrive.h#L19-L20)** · above `QString suggestLocalDataDir(const QString &appName,`

%USERPROFILE%\\Documents\\&lt;appName>: the real local Documents even when the shell's Documents is redirected into OneDrive.

## `Progress.cpp`

**[Line 83](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/Progress.cpp#L83)** · in `ProgressSink::emitProgress`, above `std::apply(callback_, payload);`

Outside the lock: the callback may post to the UI or call back in.

## `Progress.h`

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/Progress.h#L14)** · above `namespace core {`

Progress and cancellation for work that fans out over threads.

**[Lines 17–20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/Progress.h#L17-L20)** · above `class ProgressSink`

Workers call advance() from any thread; updates are coalesced into one (completed, total, message) and passed to the callback at most every `minInterval`, except that total changes, flush() and reaching the total always report. Identical repeats are dropped.

**[Line 50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/Progress.h#L50)** · above `class CancelToken`

A shareable cancel flag; the engine takes flag().

**[Lines 64–65](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/util/Progress.h#L64-L65)** · above `class PerfTimer`

Logs "&lt;name>: 1.234s" to the scx.perf category (debug) when it goes out of scope. Costs nothing measurable when debug logging is off.
