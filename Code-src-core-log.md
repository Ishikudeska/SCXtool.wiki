# `src/core/log`

Notes moved out of the source files in `src/core/log`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`CrashHandler.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.cpp)

**[Line 17](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.cpp#L17)** · `#include <dbghelp.h>`

> dbghelp.h needs windows.h first.

**[Line 26](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.cpp#L26)** · `std::atomic<bool> g_reporting = false; // one report per crash, even if the report itself faults`

> one report per crash, even if the report itself faults

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.cpp#L27-L28)** · `QString &crashLogsDir()`

> Set once by install(), read by the handlers. A function-local static, so
> it is built on first use instead of during static initialization.

**[Line 76](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.cpp#L76)** · `return EXCEPTION_CONTINUE_SEARCH; // let Windows Error Reporting finish the job`

> let Windows Error Reporting finish the job

## [`CrashHandler.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.h)

**[Line 5](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.h#L5-L11)** · `namespace core::crash {`

> Crash reports. The released app has no console, so without this a crash
> is a window that vanishes with nothing to file a bug with. An unhandled
> exception, std::terminate or qFatal writes
> "&lt;logs&gt;/crash_YYYYMMDD_HHMMSS.log" (what happened plus the recent log
> lines) and, on Windows, a minidump beside it; then the default handling
> carries on. MinGW builds have no PDBs, which is why the log ring matters.
> Ports crash_handler.py.

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.h#L14)** · `void install(const QString &logsDir);`

> Once; later calls do nothing.

**[Line 18](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.h#L18-L19)** · `QString writeCrashReport(const QString &logsDir, const QString &reason, const QString &thread = {});`

> The text report; returns its path, or empty when it could not be written.
> The hooks call it; so can tests.

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/CrashHandler.h#L22)** · `void reportFatal(const QString &reason);`

> For the fatal-message path: writes to the installed logs folder.

## [`Log.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.cpp)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.cpp#L14)** · `thread_local bool t_inHandler = false; // a slot that logs must not recurse`

> a slot that logs must not recurse

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.cpp#L22)** · `if (type == QtFatalMsg)`

> qFatal aborts once the handler returns.

**[Line 27](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.cpp#L27)** · `if (g_previous)`

> Console output stays for development runs.

**[Line 53](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.cpp#L53)** · `return QStringLiteral("%1 - %2 - %3 - %4")`

> Python logging's asctime: "2026-10-01 12:00:00,123".

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.cpp#L60)** · `static LogHub *hub = new LogHub; // never destroyed: logging runs until exit`

> never destroyed: logging runs until exit

**[Line 122](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.cpp#L122)** · `file_->flush(); // the file is what survives a hard crash`

> the file is what survives a hard crash

## [`Log.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.h)

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.h#L14-L17)** · `namespace core::log {`

> Logging: one Qt message handler feeds a ring buffer of recent lines (for
> the Log page and crash reports), the session's log file, and a signal the
> UI listens to. Lines keep Smart Citizen's layout:
> "2026-10-01 12:00:00,123 - category - LEVEL - message".

**[Line 20](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.h#L20)** · `inline constexpr qsizetype kRingSize = 5000; // ~10 minutes of normal operation`

> ~10 minutes of normal operation

**[Line 22](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.h#L22)** · `QString levelName(QtMsgType type);`

> "INFO", "WARNING", ... as Python's logging names them.

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.h#L33-L36)** · `void install(const QString &logFile = {}, bool debug = false);`

> Installs the message handler (once; later calls only change the file
> and the debug filter). `logFile`, when given, starts afresh, keeping
> the previous session's as "&lt;name&gt;.previous". Debug output is filtered
> out unless `debug`.

**[Line 44](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.h#L44)** · `void record(QtMsgType type, const QString &category, const QString &message);`

> What the handler does with each message; public for tests.

**[Line 48](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/log/Log.h#L48)** · `void lineLogged(const QString &line, int type);`

> Emitted on the logging thread: connect with a queued connection.
