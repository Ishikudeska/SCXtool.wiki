# Code style and CI

## C++ formatting

All `.cpp` and `.h` files are formatted with **clang-format 22.1.8** and the repository's `.clang-format` (LLVM-based, 4-space indent, 110 columns, braces on their own line after classes and functions). CI fails if any file differs from that version's output.

Use exactly 22.1.8. Other versions lay some code out differently, so a file clean under your distro's clang-format can still fail CI. It's on PyPI:

```sh
python -m venv ~/.local/share/clang-format-22
~/.local/share/clang-format-22/bin/pip install clang-format==22.1.8
~/.local/share/clang-format-22/bin/clang-format -i <files>
```

or, with pipx, exactly what CI runs:

```sh
git ls-files -z '*.cpp' '*.h' | xargs -0 pipx run --spec clang-format==22.1.8 clang-format --dry-run -Werror
```

Qt Creator bundles the same clang-format, so formatting from there matches too. Commits that only reformat go in `.git-blame-ignore-revs` so `git blame` skips them.

## Writing C++

- **C++23**, no compiler extensions. The engine reports errors as `engine::Result<T>`; propagate them with `SC_TRY`.
- **Warnings**: `-Wall -Wextra -Wpedantic -Wshadow -Wnon-virtual-dtor -Woverloaded-virtual` on every target. CI also turns on `-Werror` (`SC_WARNINGS_AS_ERRORS=ON`); configure with it locally to catch what CI will.
- **Naming**: `PascalCase` types, `camelCase` functions and variables, `member_` with a trailing underscore, `kConstant` for constants.
- **Includes** are grouped by clang-format: project headers in quotes first, then Qt (`<Q...>`), then other library headers, then the standard library.
- **Strings**: write `QString` literals as `QStringLiteral("...")`, and single characters or views as `u'...'` / `u"..."`, as the existing code does. (Implicit conversion from `const char *` isn't disabled in the build, so this is convention, not enforced.)
- **Layering**: nothing in `src/engine` may include Qt. Nothing in `src/core` may include Qt Quick or widgets.

## QML

- Every user-visible string uses `qsTr("dotted.key")`. Never write English text directly.
- Colours and sizes come from the `Theme` singleton.
- Use the shared controls in `qml/components` (`AppButton`, `AppCheckBox`, `Section`) so the pages look alike.
- Files are linted with `qmllint`:

  ```sh
  cmake --build --preset linux-debug --target all_qmllint
  ```

  Fix a warning rather than silencing it: there are no comments in the code, so there is no `qmllint disable` either.

## Comments

The code has no comments of any kind: no explanations, no `} // namespace x` closers, no `clang-format off` or `qmllint disable` directives, no docstrings or `_comment` fields. This applies to C++, QML, CMake, Python, scripts, workflows and data files alike.

What would have been a comment goes in the folder's page under [Source notes](Notes), next to the code it describes. When you change code that a note describes, update or remove the note in the same change.

## Translation keys

`python tools/i18n/check_keys.py` must pass: every key the code asks for exists in the English `ui.json`. See [How-to: add a UI string](Dev-How-To#add-a-ui-string).

## What CI runs

`.github/workflows/ci.yml`, on every push:

| Job | Runs on | Steps |
|---|---|---|
| `format` | Ubuntu | The clang-format 22.1.8 check above |
| `debug` | Windows | `mingw-debug` with `-Werror`; build; `all_qmllint`; `ctest -LE parity` |
| `release` | Windows | `mingw-release` with `-Werror`; build |

CI builds only on Windows with MinGW 13.1. When you work on Linux with a newer GCC, you'll see warnings CI doesn't, and occasionally the reverse. Fix both.

Notes on individual workflow steps are in [Notes: `.github/workflows`](Notes-github-workflows).

`.github/workflows/release.yml` builds the installer and the portable zip on pull requests and version tags. See [Packaging and releases](Dev-Packaging).
