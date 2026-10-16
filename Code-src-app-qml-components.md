# `src/app/qml/components`

Controls shared by the pages and the window, so the app looks and behaves consistently. All take their colours from `Theme`.

Source: [`src/app/qml/components`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/app/qml/components)

Notes: [the comments that used to be in these files](Notes-src-app-qml-components), each linked to the line it described.

## `AppButton.qml`

A push button in one of the theme's action colours, chosen by `role` (`"apply"`, `"open"`, `"clear"`, ...), or a plain panel button when `role` is empty. `tip` adds a tooltip. Use it instead of a bare `Button` so actions are colour-coded the same way everywhere.

## `AppCheckBox.qml`

A check box drawn in the theme's colours, with an optional `tip` tooltip.

## `Section.qml`

A titled card (`title`, optional `description`) grouping related settings or actions. The Config and Enhancements pages are built from these.

It can also fold, which the Game Settings page uses:
- With `collapsible: true`, the header becomes a button with a ▸ / ▾ arrow, and clicking it emits `toggled()`.
- The card doesn't track its own state: the page binds `expanded` and decides what a click does. That lets the page keep each section's state across row rebuilds and force sections open while searching.
- `open` is true when the body is showing (always, for a card that doesn't fold). Pages use it to give their `Repeater`s an empty model while folded, so the rows of closed sections aren't created at all.
- `note` (dim) and `alert` (in the "needs applying" colour) are short texts on the right of the header, such as "10 settings · 4 changed from default" and "2 unsaved".

Cards that don't set `collapsible` look and behave as before.

## `NavBar.qml`

The page tabs across the top of the window. Takes the `pages` list (`[{id, title}]`) and the `current` id, and emits `selected(id)` when a tab is clicked.

## `StatusFooter.qml`

The status bar along the bottom: the last status message (`App.statusText`), the String Editor's counts (total, visible, modified, enhanced), the channel and the version.

## `ProgressOverlay.qml`

The single progress dialog every background job reports into, bound to `App.tasks` (`TaskRunner`). Modal while a job runs: the job's title and message, a progress bar (or a sliding indeterminate bar when the total is unknown), and Cancel when the job allows it.

## `PromptHost.qml`

Shows the message box a C++ flow is waiting on (`App.prompts.current`): title, text, an optional monospace detail block, an optional checkbox, an optional list to pick from, and the buttons. It sends the answer back with `App.prompts.answer(button, checked, choice)`. Prompts are queued on the C++ side, so this only ever shows one.

## `CoachMarkOverlay.qml`

The guided tour's coach marks, driven by `TutorialController`:

- Dims the window and cuts a spotlight around the current step's target. Targets are found by `objectName` among the visible items, so a tour step names an item's `objectName`. Give new UI elements one if the tour should point at them.
- Asks the window to switch pages first (`showPage`), lets layouts settle, scrolls the nearest `Flickable` so the target is in view, then measures.
- Floats a callout with the step's text and Back / Next / Skip beside the spotlight, clamped to the window. Input outside the callout is swallowed while the tour runs.
