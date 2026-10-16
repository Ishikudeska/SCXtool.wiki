# Notes: `packaging/aur`

The comments that used to sit in the source files of `packaging/aur`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [Packaging and releases](Dev-Packaging).

## `install.sh`

**[Lines 2–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/aur/install.sh#L2-L8)** · above `set -euo pipefail`

Builds and installs SCXtool on Arch Linux (and derivatives) from the PKGBUILD in this repository, the same way an AUR helper would:

```
curl -fsSL https://raw.githubusercontent.com/Ishikudeska/SCXtool/main/packaging/aur/install.sh | bash
```

Run it again to update to the latest commit. Remove with:

```
sudo pacman -R scxtool-git
```

**[Lines 29–31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/aur/install.sh#L29-L31)** · above `if pacman -Q smart-citizen-plus-plus-git >/dev/null 2>&1; then`

The app was called Smart Citizen++ before; its package conflicts with this one, and pacman would decline to swap it under --noconfirm. Its data is left alone and moved to the new name when SCXtool first starts.

## `PKGBUILD`

**[Line 1](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/aur/PKGBUILD#L1)** · above `pkgname=scxtool-git`

Maintainer: Ishikudeska &lt;83988568+Ishikudeska@users.noreply.github.com>

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/aur/PKGBUILD#L14)** · above `replaces=('smart-citizen-plus-plus-git')`

The package's name before the app was renamed from Smart Citizen++.

**[Lines 16–17](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/aur/PKGBUILD#L16-L17)** · above `source=("${pkgname%-git}::git+${url}.git"`

zstd, zlib and pugixml are built in statically, pinned to the same versions and hashes as cmake/Dependencies.cmake, so the build never touches the network.

**[Lines 35–36](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/aur/PKGBUILD#L35-L36)** · above `cmake -S "${pkgname%-git}" -B build -G Ninja \`

APP\_UPDATE\_REPO is emptied: updates come from pacman, not the in-app check (which only knows the Windows installer).

**[Line 52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/packaging/aur/PKGBUILD#L52)** · above `QT_QPA_PLATFORM=offscreen ctest --test-dir build --output-on-failure -LE parity`

Parity tests need the original Python app as a reference.
