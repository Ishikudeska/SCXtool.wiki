# Notes: `src/app/qml`

The comments that used to sit in the source files of `src/app/qml`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/app/qml`](Code-src-app-qml).

## `Main.qml`

**[Lines 9–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/Main.qml#L9-L10)** · above `property bool autoStart: true`

Set by main(): run the startup checks (off for --smoke-test and --screenshot), and the page to show first.

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/Main.qml#L14)** · above `property int tourStep: -1`

--tour \[n\]: start the guided tour (n steps in) instead of the startup checks.

**[Lines 75–76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/Main.qml#L75-L76)** · above `function saveGeometry() {`

Window size: the saved geometry when there is one, else by mode (Advanced maximized, Simple compact). Not for --screenshot runs.

**[Lines 111–112](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/Main.qml#L111-L112)** · above `Component.onCompleted: {`

First launch of a version: the tour runs before the startup checks, so its coach marks and the startup prompts never overlap.

**[Line 229](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/Main.qml#L229)** · above `Drawer {`

The Help side panel (HELP.md).

## `Theme.qml`

**[Lines 5–6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/Theme.qml#L5-L6)** · above `QtObject {`

The Light and Dark palettes (from Smart Citizen's theme.py). Everything visual reads from here; App.theme picks the palette.

**[Line 54](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/Theme.qml#L54)** · above `function action(role) {`

Action colours (load / restore / apply / clear / open / needs\_apply).
