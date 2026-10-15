# `src/app/qml/components`

Notes moved out of the source files in `src/app/qml/components`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`AppButton.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/AppButton.qml)

**[Line 5](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/AppButton.qml#L5-L6)** · `Button {`

> A push button in one of the theme's action colours ("apply", "open",
> "clear", ...), or a plain panel button when `role` is empty.

## [`AppCheckBox.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/AppCheckBox.qml)

**[Line 5](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/AppCheckBox.qml#L5)** · `CheckBox {`

> A check box drawn in the theme's colours, with an optional tooltip.

## [`CoachMarkOverlay.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml)

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L6-L8)** · `Item {`

> The guided tour's coach marks: dims the window, cuts a spotlight around
> the step's target (found by objectName among the visible items) and
> floats a callout with Back / Next / Skip beside it.

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L13)** · `required property Item searchRoot   // where targets are looked up`

> where targets are looked up

**[Line 37](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L37)** · `function bringIntoView(item) {`

> Scrolls the nearest Flickable so `item` is in view.

**[Line 77](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L77)** · `Timer { id: settle; interval: 150; onTriggered: overlay.locate() }`

> Let the page switch and layouts settle before measuring.

**[Line 82](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L82)** · `MouseArea { anchors.fill: parent; acceptedButtons: Qt.AllButtons; hoverEnabled: true; onWheel: (wheel) => wheel.accepted`

> Swallow input outside the callout.

**[Line 85](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L85)** · `readonly property color dim: Qt.rgba(0, 0, 0, 170 / 255)`

> ── dim layer with a hole ──

**[Line 116](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L116)** · `Rectangle {`

> ── callout ──

**[Line 171](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/CoachMarkOverlay.qml#L171)** · `MouseArea { anchors.fill: parent } // keep clicks off the dim layer`

> keep clicks off the dim layer

## [`NavBar.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/NavBar.qml)

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/NavBar.qml#L6)** · `Rectangle {`

> The page tabs across the top, under the title.

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/NavBar.qml#L10)** · `property var pages: []      // [{id, title}]`

> [{id, title}]

## [`ProgressOverlay.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/ProgressOverlay.qml)

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/ProgressOverlay.qml#L6-L7)** · `Popup {`

> The single progress dialog every background job reports into
> (App.tasks). Modal while a job runs, with Cancel when the job allows it.

**[Line 59](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/ProgressOverlay.qml#L59)** · `clip: true`

> The indeterminate runner slides in from off the left edge.

## [`PromptHost.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/PromptHost.qml)

**[Line 7](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/PromptHost.qml#L7-L8)** · `Popup {`

> Shows App.prompts.current, the message box a C++ flow is waiting on, and
> sends the answer back.

## [`Section.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/Section.qml)

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/Section.qml#L6)** · `Rectangle {`

> A titled card grouping related settings or actions.

## [`StatusFooter.qml`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/StatusFooter.qml)

**[Line 6](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/app/qml/components/StatusFooter.qml#L6)** · `Rectangle {`

> The status bar: the last status message, counts, channel and version.
