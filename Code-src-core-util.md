# `src/core/util`

Two small utilities: progress reporting for multi-threaded work, and detecting OneDrive-synced folders.

Source: [`src/core/util`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/util)

Notes: [the comments that used to be in these files](Notes-src-core-util), each linked to the line it described.

## `Progress.h` / `Progress.cpp`

A port of Smart Citizen's `progress_sink.py` and `perf.py`.

**`ProgressSink`**: many worker threads report into one progress value.

- Workers call `advance(delta, message)` from any thread. Totals can be set up front (`setTotal`) or grown as work is discovered (`addTotal`).
- Updates are **coalesced**: the callback receives `(completed, total, message)` at most once per `minInterval` (50 ms by default), so a thousand items finishing in a burst cause a handful of UI updates instead of a thousand. A change of total, `flush()`, and reaching the total always report immediately; identical repeats are dropped.
- `snapshot()` reads the current values.

`TaskRunner::Job::progress()` hands each background job one of these, wired to the progress overlay.

**`CancelToken`**: a shared cancel flag. `cancel()` sets it and `isCancelled()` reads it; `flag()` exposes the underlying `std::atomic<bool>` that the engine's functions accept, so one token cancels both core and engine work.

**`PerfTimer`**: logs `"<name>: 1.234s"` to the `scx.perf` category when it goes out of scope. Wrap a block in one to time it; it costs nothing measurable unless debug logging is on (`SCX_DEBUG`).

## `OneDrive.h` / `OneDrive.cpp`

OneDrive can "dehydrate" or empty files it syncs, and that has cost users their `user.ini` (issue #172). The app warns when its data folder is inside OneDrive, and the Windows installer has the same check. A port of `onedrive.py`.

- `roots(env)`: OneDrive folders from `%OneDrive%`, `%OneDriveConsumer%` and `%OneDriveCommercial%`.
- `isOneDrivePath(path, env)`: true when the path is at or under one of those roots, or has a folder named `OneDrive` or `OneDrive - <Organization>` in it.
- `suggestLocalDataDir(appName, env)`: `%USERPROFILE%\Documents\<app>`, the real local Documents folder even when the shell's Documents is redirected into OneDrive. Offered as a safer place when the warning appears.

`env` defaults to the real environment; tests pass their own.
