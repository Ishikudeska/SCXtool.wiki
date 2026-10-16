# Notes: `.github/workflows`

The comments that used to sit in the source files of `.github/workflows`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [Code style and CI](Dev-Style-and-CI).

## `ci.yml`

**[Lines 20–21](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L20-L21)** · above `- name: Check C++ formatting`

Pinned to the clang-format that ships with Qt Creator (LLVM 22.1.8), which is what formats the code locally; other versions lay some code out differently.

**[Line 25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L25)** · above `debug:`

Debug build, QML lint and tests. Runs beside the release job.

**[Lines 29–30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L29-L30)** · above `CMAKE_C_COMPILER_LAUNCHER: ccache`

Compile through ccache, which keeps objects between runs. Precompiled headers are cached only when ccache may overlook their macros and times.

**[Line 38](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L38)** · above `- name: Install Qt 6.12 + MinGW 13.1 + Ninja`

Installs into C:\\Qt so the paths in CMakePresets.json match.

**[Lines 49–50](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L49-L50)** · above `aqtsource: 'git+https://github.com/miurahr/aqtinstall.git@076e1659807d0b362a3ed684d54c2e9c775eb9c7'`

aqtinstall 3.3.0 (latest on PyPI) predates the per-compiler repo layout Qt uses from 6.11, so use a master commit with that support until 3.4.0.

**[Lines 59–60](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L59-L60)** · above `- name: Put lld on PATH`

The runner's LLVM provides lld, which links Debug builds in seconds (CMake checks that it works before using it).

**[Line 64](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L64)** · above `- name: Configure`

The code builds warning-free; keep it that way.

**[Line 77](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/ci.yml#L77)** · above `release:`

The optimized build is what ships, and -O2 enables warnings -O0 does not.

## `release.yml`

**[Lines 1–5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/release.yml#L1-L5)** · above `name: Release`

Builds the installer and the portable zip with packaging/package.ps1. Runs on a version tag (v1.2.3), which also publishes a GitHub release, on pull requests, or by hand from the Actions tab (artifacts only).

Qt is installed to C:\\Qt so the paths in CMakePresets.json hold.

**[Lines 18–19](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/release.yml#L18-L19)** · above `concurrency:`

A new push to a pull request supersedes its earlier package build; tag builds always finish.

**[Lines 28–30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/release.yml#L28-L30)** · above `CMAKE_C_COMPILER_LAUNCHER: ccache`

Compile through ccache: objects carry over between runs, and the portable build reuses most of the installed build's (same relative paths under CCACHE\_BASEDIR, only the portable flag differs).

**[Lines 48–49](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/release.yml#L48-L49)** · above `aqtsource: "git+https://github.com/miurahr/aqtinstall.git@076e1659807d0b362a3ed684d54c2e9c775eb9c7"`

aqtinstall 3.3.0 (latest on PyPI) predates the per-compiler repo layout Qt uses from 6.11, so use a master commit with that support until 3.4.0.

**[Line 71](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/release.yml#L71)** · above `- name: Build and package`

The release presets build only the app (no tests or tools).

**[Lines 78–79](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/.github/workflows/release.yml#L78-L79)** · above `- name: Upload the installer`

One artifact per package, each required: package.ps1 only warns when it cannot find Inno Setup, and the in-app updater needs the Setup.exe.
