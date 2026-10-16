# Notes: `src/app/qml/components`

The comments that used to sit in the source files of `src/app/qml/components`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/app/qml/components`](Code-src-app-qml-components).

## `AppButton.qml`

**[Lines 5–6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/AppButton.qml#L5-L6)** · above `Button {`

A push button in one of the theme's action colours ("apply", "open", "clear", ...), or a plain panel button when `role` is empty.

## `AppCheckBox.qml`

**[Line 5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/AppCheckBox.qml#L5)** · above `CheckBox {`

A check box drawn in the theme's colours, with an optional tooltip.

## `CoachMarkOverlay.qml`

Sections: dim layer with a hole · callout

**[Lines 6–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/CoachMarkOverlay.qml#L6-L8)** · above `Item {`

The guided tour's coach marks: dims the window, cuts a spotlight around the step's target (found by objectName among the visible items) and floats a callout with Back / Next / Skip beside it.

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/CoachMarkOverlay.qml#L13)** · on `required property Item searchRoot`

where targets are looked up

**[Line 37](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/CoachMarkOverlay.qml#L37)** · above `function bringIntoView(item) {`

Scrolls the nearest Flickable so `item` is in view.

**[Line 77](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/CoachMarkOverlay.qml#L77)** · above `Timer { id: settle; interval: 150; onTriggered: overlay.locate() }`

Let the page switch and layouts settle before measuring.

**[Line 82](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/CoachMarkOverlay.qml#L82)** · above `MouseArea { anchors.fill: parent; acceptedButtons: Qt.AllButtons; hoverEnabled: true; onWheel: (wheel) => whe…`

Swallow input outside the callout.

### callout

**[Line 171](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/CoachMarkOverlay.qml#L171)** · on `MouseArea { anchors.fill: parent }`

keep clicks off the dim layer

## `NavBar.qml`

**[Line 6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/NavBar.qml#L6)** · above `Rectangle {`

The page tabs across the top, under the title.

**[Line 10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/NavBar.qml#L10)** · on `property var pages: []`

\[{id, title}\]

## `ProgressOverlay.qml`

**[Lines 6–7](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/ProgressOverlay.qml#L6-L7)** · above `Popup {`

The single progress dialog every background job reports into (App.tasks). Modal while a job runs, with Cancel when the job allows it.

**[Line 59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/ProgressOverlay.qml#L59)** · above `clip: true`

The indeterminate runner slides in from off the left edge.

## `PromptHost.qml`

**[Lines 7–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/PromptHost.qml#L7-L8)** · above `Popup {`

Shows App.prompts.current, the message box a C++ flow is waiting on, and sends the answer back.

## `Section.qml`

**[Line 6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/Section.qml#L6)** · above `Rectangle {`

A titled card grouping related settings or actions.

## `StatusFooter.qml`

**[Line 6](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/components/StatusFooter.qml#L6)** · above `Rectangle {`

The status bar: the last status message, counts, channel and version.
