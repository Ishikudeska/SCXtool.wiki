# `src/core/log`

Logging and crash reports. The released Windows app has no console, so these are how anyone (including the user filing a bug) finds out what happened.

Source: [`src/core/log`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/log)

Notes: [the comments that used to be in these files](Notes-src-core-log), each linked to the line it described.

## `Log.h` / `Log.cpp`

One Qt message handler feeds three destinations, so ordinary `qCInfo(lcApp) << ...` calls anywhere in the app reach all of them:

1. **A ring buffer** of the most recent 5,000 lines (about ten minutes of normal use). The Log page shows it, and crash reports include it.
2. **The session's log file**, `<data folder>/logs/app.log`. Each launch starts a fresh file and keeps the previous session's as `app.log.previous`.
3. **A signal**, `lineLogged(line, type)`, that the Log page's model listens to for live updates. It's emitted on whichever thread logged, so connect with a queued connection.

Lines keep Smart Citizen's layout, `2026-10-01 12:00:00,123 - category - LEVEL - message`, with Python's level names (`INFO`, `WARNING`, ...), so logs from both apps read alike.

`LogHub::instance().install(logFile, debug)` installs the handler once; later calls only change the file and the debug filter. Debug messages are dropped unless `debug` is set (`main.cpp` passes whether `SCX_DEBUG` is set). The previous handler still runs, so console output stays for development runs. A guard stops a log call made while logging from recursing.

## `CrashHandler.h` / `CrashHandler.cpp`

Without this, a crash in the released app is a window that vanishes with nothing to report. A port of `crash_handler.py`.

`crash::install(logsDir)` (once) hooks:

- `std::terminate`: unhandled C++ exceptions.
- `qFatal`, through the log handler above.
- On Windows only, unhandled structured exceptions (access violations and similar) via `SetUnhandledExceptionFilter`, which also writes a **minidump** beside the report.

Each writes `<logs>/crash_YYYYMMDD_HHMMSS.log` with what happened, the thread, and the recent log lines from the ring buffer, then lets the default handling carry on. The log lines matter because MinGW builds have no PDB symbol files, so a minidump alone says little.

On Linux, segfaults aren't hooked; only `terminate` and `qFatal` produce a report.

`writeCrashReport` is public so tests can check the report format without crashing.
