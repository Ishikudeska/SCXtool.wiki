# `src/app/qml`

The interface, written in QML with Qt Quick Controls (the "Basic" style, recoloured by the theme). The files here are the window and the theme; the pages are in [`qml/pages`](Code-src-app-qml-pages) and shared controls in [`qml/components`](Code-src-app-qml-components). Everything is compiled into the executable as the `ScApp` QML module (`qt_add_qml_module` in `src/app/CMakeLists.txt`), to bytecode only.

Rules the QML follows: it never touches files (it calls the C++ controllers), every visible string is `qsTr("dotted.key")`, and colours and sizes come from `Theme`.

Source: [`src/app/qml`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/app/qml)

Notes: [the comments that used to be in these files](Notes-src-app-qml), each linked to the line it described.

## `Main.qml`

The application window.

- **Pages.** The `pages` array lists every tab (`{ id, title }`), and a `StackLayout` holds the page items **in the same order**: the stack shows the page whose index matches the current id's index in `pages` (`pageIndex(id)`). `NavBar` across the top switches pages. In Simple mode, `SimplePage` is shown instead of the stack and the tabs.
- **Startup.** `main.cpp` sets initial properties: `autoStart` (run `App.startup()`; off for `--smoke-test` and `--screenshot`), `initialPage`, `explorerPath` and `tourStep`. On a version's first launch, the guided tour runs before the startup checks.
- **Window size.** The saved geometry is restored when there is one (`App.windowLayout`); otherwise Advanced mode opens maximized and Simple mode compact. Geometry is saved on close.
- **Closing.** The close button asks `App.requestClose()`, which may defer the close until a running job finishes.
- **Overlays.** The `ProgressOverlay` for background jobs, the `PromptHost` for message boxes from C++, the tour's `CoachMarkOverlay`, and the `StatusFooter`.
- Controls take the theme's palette (`palette.*` bound to `Theme`), so standard controls match the custom ones.

## `Theme.qml`

A singleton holding the Light and Dark palettes (taken from Smart Citizen's `theme.py`): backgrounds, panels, borders, text, accents, and the **action colours** buttons use by role (`load`, `restore`, `apply`, `clear`, `open`, `needs_apply`) through `action(role)`. `App.theme` chooses the palette, and everything visual reads from here, so switching themes recolours the whole UI live.
