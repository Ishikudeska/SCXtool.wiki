# Notes: `src/app/qml/pages`

The comments that used to sit in the source files of `src/app/qml/pages`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/app/qml/pages`](Code-src-app-qml-pages).

## `BlueprintsPage.qml`

Sections: actions · filters · lists

**[Lines 8–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/BlueprintsPage.qml#L8-L9)** · above `Item {`

The Blueprint Tracker: available and owned blueprints side by side with search and facet filters, log scanning and owned-list import/export.

**[Line 15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/BlueprintsPage.qml#L15)** · above `component FacetCombo: RowLayout {`

A facet combo: "Any" followed by the facet's values.

**[Line 32](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/BlueprintsPage.qml#L32)** · above `component BlueprintList: Rectangle {`

One list with Ctrl/Shift multi-selection; double-click moves a row.

## `ConfigPage.qml`

Sections: Star Citizen · Data.p4k · data folders · user.ini tools · settings backup · appearance

**[Lines 8–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ConfigPage.qml#L8-L9)** · above `Item {`

The Config page: the game install, channel and language, data folders, Data.p4k extraction, user.ini tools, settings backups and appearance.

### appearance

**[Lines 337–338](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ConfigPage.qml#L337-L338)** · above `nameFilters: qsTr("import_flow.ini_file_filter").split(";;")`

The translations hold "A (\*.ini);;B (\*)", QFileDialog's one-string form; FileDialog wants one filter per entry, or Linux dialogs match nothing.

**[Line 343](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ConfigPage.qml#L343)** · above `Popup {`

Import INI: a file or a URL.

**[Line 380](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ConfigPage.qml#L380)** · above `Popup {`

Import INI conflicts: one resolution per key.

**[Line 469](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ConfigPage.qml#L469)** · above `Popup {`

Map Language File: per-language base.ini URLs.

## `DocsPage.qml`

**[Line 5](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/DocsPage.qml#L5)** · above `Item {`

One bundled Markdown document (About, FAQ, Legal, Help).

## `EnhancementsPage.qml`

Sections: categories · mission labels · Tag Builder

**[Lines 7–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/EnhancementsPage.qml#L7-L8)** · above `Item {`

The Enhancements page: categories and generation, generator options, mission header labels and the Tag Builder.

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/EnhancementsPage.qml#L14)** · above `component OptionCombo: ComboBox {`

A combo over \[{key, label}\] bound to one Tag Builder option.

### Tag Builder

**[Line 207](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/EnhancementsPage.qml#L207)** · above `ColumnLayout {`

Element tags (components, missiles, ship weapons, commodities).

**[Line 262](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/EnhancementsPage.qml#L262)** · above `ColumnLayout {`

Mission titles.

**[Line 368](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/EnhancementsPage.qml#L368)** · above `Popup {`

Short / Medium / Long texts for one mapped element kind.

## `ExplorerPage.qml`

Sections: archive · tree / search · preview · extract options · game data export

**[Lines 9–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ExplorerPage.qml#L9-L10)** · above `Item {`

The P4K Explorer: browse, search, preview and extract a Data.p4k, browse its DataForge records as XML, and export game data.

**[Line 14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ExplorerPage.qml#L14)** · above `property bool active: false`

True while this page is showing; the archive opens on the first visit.

**[Lines 24–25](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ExplorerPage.qml#L24-L25)** · above `property string revealPath: ""`

An archive path to show once the archive is open (--explorer); a path inside "&lt;dcb> (records)" loads the DataForge records first.

### tree / search

**[Line 159](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ExplorerPage.qml#L159)** · above `ColumnLayout {`

The archive tree.

**[Line 246](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/ExplorerPage.qml#L246)** · above `ColumnLayout {`

Search results.

## `LoadoutPage.qml`

Sections: building blocks · layout · what's missing · ship and saved loadouts · summary beside the slots · slots · item picker

**[Lines 7–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L7-L9)** · above `Item {`

Loadout: a ship's stock loadout from the game data and what it adds up to; swap items for ones that fit, split the power, save loadouts, and run the quantum travel and versus simulations.

**[Line 13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L13)** · above `property bool active: false`

True while the page is showing: the catalog loads on first show.

**[Line 16](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L16)** · on `property string versusId: ""`

the versus simulation's target ship; "" for none

### building blocks

**[Line 30](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L30)** · above `component Panel: Rectangle {`

A titled panel.

**[Line 62](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L62)** · above `component Figure: ColumnLayout {`

A big figure with its caption.

**[Line 74](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L74)** · above `component Row: RowLayout {`

A label and its value on one line; hidden when the value is empty.

**[Line 87](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L87)** · above `component TypeRow: RowLayout {`

Physical / energy / distortion columns for one quantity.

**[Line 107](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L107)** · above `component Tag: Rectangle {`

A small outlined tag.

### summary beside the slots

**[Line 402](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L402)** · above `Flow {`

Click a pip to power up to it; the first again to switch off.

**[Line 479](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L479)** · above `RowLayout {`

Quantum travel time.

**[Line 501](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L501)** · above `RowLayout {`

Versus another ship's stock loadout.

**[Line 521](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LoadoutPage.qml#L521)** · above `readonly property var result: lc.totals && page.versusId !== "" ? lc.engage(page.versusId)`

Recomputed whenever the loadout's totals change.

## `LogPage.qml`

**[Line 8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/LogPage.qml#L8)** · above `Item {`

The session log, filtered by level, following new lines.

## `MissionsPage.qml`

Sections: what's missing · filters · list and details

**[Lines 7–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L7-L8)** · above `Item {`

Missions: every mission and contract in the game data with its payout and the places it can send you, searchable and filtered, with details beside.

**[Line 12](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L12)** · above `property bool active: false`

True while the page is showing: the catalog loads on first show.

| Line | Code | Note |
|---|---|---|
| [14](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L14) | `property int selected: -1` | a mission index, -1 for none |
| [15](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L15) | `property var info: ({})` | missions.details(selected) |

**[Line 28](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L28)** · above `component FacetCombo: RowLayout {`

"Any" followed by the facet's values.

**[Line 45](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L45)** · above `component Field: RowLayout {`

A label and its value in the details; hidden when the value is empty.

**[Line 73](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L73)** · above `component RewardList: ColumnLayout {`

A titled, selectable list; hidden when empty.

### list and details

**[Line 193](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L193)** · above `Rectangle {`

List and details share the width 2:3.

**[Line 247](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/MissionsPage.qml#L247)** · above `Rectangle {`

Rewards blueprints.

## `SimplePage.qml`

**[Lines 6–7](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/SimplePage.qml#L6-L7)** · above `Item {`

Simple mode: one button that generates enhancements with the current settings and applies them, and a way back to the full interface.

## `StringsPage.qml`

Sections: actions · filters · table + side editor · side editor · preview

**[Lines 9–13](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/StringsPage.qml#L9-L13)** · above `Item {`

The String Editor: every localization string with its stock, current and custom values. A search box and filters across the top, per-column filters under the header, inline editing of Custom Value and the ship sort order, a side editor for long text and a rendered preview of the selected row.

### table + side editor

**[Line 271](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/StringsPage.qml#L271)** · above `Row {`

Per-column filter boxes, kept aligned with the columns.

**[Lines 330–331](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/StringsPage.qml#L330-L331)** · above `readonly property var stretchColumns: [1, 2, 3, 6]`

Spare width goes to the text columns the user has not sized, in proportion; to the last column if all are sized.

**[Line 368](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/StringsPage.qml#L368)** · above `Timer {`

Persist widths the user dragged (debounced).

### preview

**[Line 631](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/app/qml/pages/StringsPage.qml#L631)** · above `Popup {`

Restore Backup: pick one of the kept global.ini backups.
