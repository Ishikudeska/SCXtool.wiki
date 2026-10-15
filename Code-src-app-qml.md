# `src/app/qml`

Notes moved out of the source files in `src/app/qml`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Main.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Main.qml)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Main.qml#L9-L10)** · `property bool autoStart: true`

> Set by main(): run the startup checks (off for --smoke-test and
> --screenshot), and the page to show first.

**[Line 14](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Main.qml#L14)** · `property int tourStep: -1`

> --tour [n]: start the guided tour (n steps in) instead of the startup checks.

**[Line 75](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Main.qml#L75-L76)** · `function saveGeometry() {`

> Window size: the saved geometry when there is one, else by mode
> (Advanced maximized, Simple compact). Not for --screenshot runs.

**[Line 111](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Main.qml#L111-L112)** · `Component.onCompleted: {`

> First launch of a version: the tour runs before the startup checks,
> so its coach marks and the startup prompts never overlap.

**[Line 229](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Main.qml#L229)** · `Drawer {`

> The Help side panel (HELP.md).

## [`Theme.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Theme.qml)

**[Line 5](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Theme.qml#L5-L6)** · `QtObject {`

> The Light and Dark palettes (from Smart Citizen's theme.py). Everything
> visual reads from here; App.theme picks the palette.

**[Line 54](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/Theme.qml#L54)** · `function action(role) {`

> Action colours (load / restore / apply / clear / open / needs_apply).
