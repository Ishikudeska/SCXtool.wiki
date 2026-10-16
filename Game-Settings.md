# Game Settings

The **Game Settings** tab edits Star Citizen's own options and keybinds outside the game, for the channel selected at the top (LIVE, PTU, EPTU, HOTFIX, TECH-PREVIEW). It's laid out like the game's Options menu, with the same six tabs and the game's own labels:

| Tab | What's on it |
|---|---|
| **Game Settings** | General, subtitles, on-foot toggles, vehicle and flight defaults, HUD, weapons, VJoy, E.S.P., targeting, look ahead, camera, social and scanning options |
| **Graphics** | Resolution and window mode, upscaling, HDR, the quality preset and every quality category, gamma and brightness, field of view, post effects |
| **Audio** | Every volume, combat music, dynamic range, speakers or headphones, ship computer verbosity |
| **Controls** | Mouse and controller sensitivity and inversion, plus per-device inversion, response curves and joystick dead zones |
| **Keybindings** | Every bindable action, per device: keyboard, mouse, gamepad and each joystick |
| **Comms, FOIP, VR & Head Tracking** | VR (experimental), head tracking, voice and microphone, FOIP and Faceware, Tobii |

Each tab is a list of sections, folded by default. Click a section's header to open or close it. The header shows how many settings it holds, how many differ from the game's default, and how many changes aren't saved yet. **Expand All** and **Collapse All** do every section at once, and searching or ticking **Changed only** opens them all.

**Every setting the game has is editable.** Options the app doesn't have a dedicated control for yet appear under **Other settings** at the end of the most fitting tab, with their raw value.

## How changes are saved

Nothing is written to the game until you click **Save to Game**:

- Changed settings get an **orange dot** until they're saved. A **blue dot** means a value differs from the game's default.
- **Save to Game** shows how many changes are waiting. **Discard Changes** throws them away.
- Each setting has a **↺** button that returns it to the game's default. **Reset Tab to Defaults** does the whole tab, and on the keybinds tab, **Reset Device Keybinds** does every binding for the selected device. Both still need saving.
- Settings marked **⟳** (resolution and window mode) take effect after restarting the game.
- Hover over a setting's name to see the game's description and the console variable it controls.

**Close Star Citizen before saving.** The game rewrites its settings files when it exits, which would undo anything saved while it runs. While the game is running, the tab shows a banner and **Save to Game** is disabled. You can keep editing and save once it's closed.

## Keybinds

Pick a **device**. Bindings are grouped the way the game's own keybinding menu groups them ("Vehicles - Seats and Operator Modes", "Flight - Movement", "On Foot - All"…), and each group folds like the settings sections. Its header shows how many actions it has, how many are rebound, and how many changes aren't saved. Search by action name, key or group to open just the matches. Each action shows its current binding, or **Unbound**.

- **Bind…** opens a capture box. Changing a binding there only stages the change; like everything else on the tab, it's written when you save.
  - **Keyboard:** press the key. Hold Shift, Ctrl or Alt first for a combination (left and right are told apart, as in the game). Pressing and releasing a modifier on its own binds that key.
  - **Mouse:** click a button or turn the wheel inside the box, optionally while holding a modifier.
  - **Gamepad and joysticks:** pick the input from the list or type it (for example `button12`, `x`, `rotz`, `hat1_up`), because the app can't read controllers directly.
  - **Activation** (tap, hold, double tap…) and the number of **taps** are optional; leave them as they are to use the action's normal behaviour.
- **Clear** removes the binding, including one the game sets by default.
- **↺** goes back to the game's default binding.
- A **⚠ Also bound to** note lists other actions in the same group using the same input. Some of these are intentional in the game, such as M for the mining, salvage and refuelling modes, which the game picks between by ship.

Joysticks are listed by number and name once the game has seen them, so plug them in and start the game once before binding them here.

## Controls and devices

The **Input devices** card on the Controls tab holds the same per-device settings as the game's Controls menu:

- **Invert** for each axis the game lets you invert.
- **Curve exponent**: how much the response curves away from linear. Leave it empty to use the game's default, shown greyed out.
- **Dead zone** and **saturation** per axis, for joysticks, as values from 0 to 1.

## Backups and safety

- **Backups made automatically.** Before every save, the current `attributes.xml` and `actionmaps.xml` are copied into the channel's backups folder in SCXtool's data folder. The last 5 of each are kept, and **Backups** restores any of them. A restore also backs up the file it replaces first.
- **Saves are checked.** After writing, the file is read back and compared; if anything differs, the save stops with an error and the backup stays.
- **Only two game files are touched**, in `<channel>/user/client/0/Profiles/default/`. Anything in them that SCXtool doesn't edit, including bindings for devices you don't have, is kept as it was.
- **Open Profile Folder** shows where they are.

The game's option definitions (names, defaults, labels and actions) are read from your `Data.p4k` the first time the tab is opened, and again after each game patch. This takes a few seconds.

For how it works inside, see [`core/gamesettings`](Code-src-core-gamesettings).
