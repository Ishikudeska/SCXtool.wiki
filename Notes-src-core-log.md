# Notes: `src/core/log`

The comments that used to sit in the source files of `src/core/log`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/log`](Code-src-core-log).

## `CrashHandler.cpp`

**[Line 17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.cpp#L17)** · above `#include <dbghelp.h>`

dbghelp.h needs windows.h first.

**[Line 26](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.cpp#L26)** · on `std::atomic<bool> g_reporting = false;`

one report per crash, even if the report itself faults

**[Lines 27–28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.cpp#L27-L28)** · above `QString &crashLogsDir()`

Set once by install(), read by the handlers. A function-local static, so it is built on first use instead of during static initialization.

**[Line 76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.cpp#L76)** · in `unhandledException`, on `return EXCEPTION_CONTINUE_SEARCH;`

let Windows Error Reporting finish the job

## `CrashHandler.h`

**[Lines 5–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.h#L5-L10)** · above `namespace core::crash {`

Crash reports. The released app has no console, so without this a crash is a window that vanishes with nothing to file a bug with. An unhandled exception, std::terminate or qFatal writes "&lt;logs>/crash\_YYYYMMDD\_HHMMSS.log" (what happened plus the recent log lines) and, on Windows, a minidump beside it; then the default handling carries on. MinGW builds have no PDBs, which is why the log ring matters.

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.h#L13)** · above `void install(const QString &logsDir);`

Once; later calls do nothing.

**[Lines 17–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.h#L17-L18)** · above `QString writeCrashReport(const QString &logsDir, const QString &reason, const QString &thread = {});`

The text report; returns its path, or empty when it could not be written. The hooks call it; so can tests.

**[Line 21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/CrashHandler.h#L21)** · above `void reportFatal(const QString &reason);`

For the fatal-message path: writes to the installed logs folder.

## `Log.cpp`

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.cpp#L14)** · on `thread_local bool t_inHandler = false;`

a slot that logs must not recurse

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.cpp#L22)** · in `handler`, above `if (type == QtFatalMsg)`

qFatal aborts once the handler returns.

**[Line 27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.cpp#L27)** · in `handler`, above `if (g_previous)`

Console output stays for development runs.

**[Line 53](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.cpp#L53)** · in `formatLine`, above `return QStringLiteral("%1 - %2 - %3 - %4")`

Python logging's asctime: "2026-10-01 12:00:00,123".

**[Line 60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.cpp#L60)** · in `LogHub::instance`, on `static LogHub *hub = new LogHub;`

never destroyed: logging runs until exit

**[Line 122](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.cpp#L122)** · in `LogHub::record`, on `file_->flush();`

the file is what survives a hard crash

## `Log.h`

**[Lines 14–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.h#L14-L17)** · above `namespace core::log {`

Logging: one Qt message handler feeds a ring buffer of recent lines (for the Log page and crash reports), the session's log file, and a signal the UI listens to. Lines keep Smart Citizen's layout: "2026-10-01 12:00:00,123 - category - LEVEL - message".

**[Line 20](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.h#L20)** · on `inline constexpr qsizetype kRingSize = 5000;`

\~10 minutes of normal operation

**[Line 22](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.h#L22)** · above `QString levelName(QtMsgType type);`

"INFO", "WARNING", ... as Python's logging names them.

**[Lines 33–36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.h#L33-L36)** · in `class LogHub`, above `void install(const QString &logFile = {}, bool debug = false);`

Installs the message handler (once; later calls only change the file and the debug filter). `logFile`, when given, starts afresh, keeping the previous session's as "&lt;name>.previous". Debug output is filtered out unless `debug`.

**[Line 44](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.h#L44)** · in `class LogHub`, above `void record(QtMsgType type, const QString &category, const QString &message);`

What the handler does with each message; public for tests.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/log/Log.h#L48)** · in `class LogHub`, above `void lineLogged(const QString &line, int type);`

Emitted on the logging thread: connect with a queued connection.
