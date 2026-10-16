# `src/core/gamesettings`

The logic behind the **Game Settings** tab: reading and writing Star Citizen's own option and keybind files, and describing every option so the app can show it. Nothing here touches Qt Quick; the page's controller is [`GameSettingsController`](Code-src-app#gamesettingscontrollerh--gamesettingscontrollercpp).

Star Citizen keeps a player's options in two files per channel, in `<channel>/user/client/0/Profiles/default/`:

| File | Holds | Written by this module as |
|---|---|---|
| `attributes.xml` | Every value from the game's Options menu (gameplay, graphics, audio, comms, VR, head tracking), as `name` / `value` pairs | `AttributesFile` |
| `actionmaps.xml` | Keybinds (`rebind`), per-device inversion and response curves (`options`), joystick dead zones (`deviceoptions`) | `ActionMapsFile` |

What those values *mean* (their defaults, labels, menu placement, valid choices) comes from three files inside `Data.p4k`, cached by [`core/pipeline`](Code-src-core-pipeline#game-settings-definitions), plus one curated file shipped with the app, [`resources/gamesettings/settings.json`](#resourcesgamesettingssettingsjson).

Source: [`src/core/gamesettings`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/tree/game-settings/src/core/gamesettings)

## `GameProfile.h` / `GameProfile.cpp`

Where the profile lives, and whether the game is running.

- **`profilePaths(channelInstallDir)`** returns the profile folder and the full paths of `attributes.xml`, `actionmaps.xml` and the `controls/mappings` folder (exported control layouts) for one channel folder, such as `…/StarCitizen/LIVE`.
- **`resolveCaseInsensitive(base, parts)`** walks the path one part at a time, using whatever spelling exists on disk. The game has written both `USER/Client/0` and `user/client/0` over the years. Windows doesn't care, but Linux (Wine/Proton installs) does, so each part is matched case-insensitively against the folder's real entries. Parts that don't exist yet keep the canonical spelling, so a fresh profile is created as `user/client/0/Profiles/default`.
- **`isGameRunning()`** looks for a `StarCitizen.exe` process: through the Toolhelp snapshot API on Windows, and on Linux by reading `/proc/<pid>/cmdline`, whose first argument is the Windows path Wine was started with.
  - This matters because **the game rewrites both files when it exits**, which would silently undo anything saved while it runs. The controller refuses to save or restore while this returns true, and polls it every 5 seconds while the page is open.

## `Attributes.h` / `Attributes.cpp`

The option values.

**Defaults.** `parseAttributeDefaults(xml)` reads the game's default `attributes.xml` from `Data.p4k` (`Data/Libs/Config/Profiles/default/attributes.xml`). Each `<Attr>` there has a `name`, a `value` (the default), usually a `cvar` (the console variable it drives), and optional flags:

- `platform`: the defaults file has separate entries per platform (`pc`, `ps5`, `xbox_s`…) for the same name, such as `Height` and `SysSpec`. Only entries with no platform, or with `pc` among `|`-separated platforms, are kept, and the **first** kept entry for a name wins.
- `preview` and `confirmation` are kept (`AttributeDef`), although the UI doesn't use them yet. In the game they mark values that apply live and values that ask "keep this?".

The defaults file also carries the format's `Version` (35 at the time of writing), which is used when the app has to create a profile file from scratch.

**The player's file.** `AttributesFile` holds a player's `attributes.xml` as a sorted map of name to value:

- **Format.** `serialize()` reproduces the game's own layout exactly: `<Attributes Version="N">`, then one ` <Attr name="…" value="…"/>` line per value (one-space indent, no space before `/>`), names in byte order (`ADSMouseSensitivity` before `AspectModifier`, `FOV` before `FilmGrain`), and **CRLF line endings**. The real-data test checks that a real file survives `parse` → `serialize` byte for byte, so a save that changes one value changes one line.
- **Unknown entries are kept.** The player's file can contain names the defaults don't (the game writes `Preset0`–`Preset4`, for example); they're read, shown under "Other settings", and written back.
- **A missing entry means "the game's default".** Resetting a value removes its line rather than writing the default, so the game stays free to change its default later.
- `save()` writes through `QSaveFile`, so a failed write never leaves half a file.

**Numbers.** `formatNumber()` writes values the way the game does: whole numbers without a decimal point (`1`, not `1.0`), otherwise up to six decimals with trailing zeros removed (`83.9863`). `sameValue()` treats `1`, `1.0` and `1.000001` as equal, because the defaults file and the player's file often spell the same number differently.

## `SettingsCatalog.h` / `SettingsCatalog.cpp`

Describes every option for the UI: which tab and section it's in, its label and help text, and what kind of control edits it.

**Why a curated file is needed.** The Options menu's layout is compiled into the game executable, not stored in `Data.p4k`. The data files give each option's name, console variable and default, but not its label, range, menu section or what its numbers mean. Those come from [`settings.json`](#resourcesgamesettingssettingsjson).

`buildSettingsCatalog(definitions, defaults, extraNames, text)` merges the two:

1. **Tabs** come from the file, in order.
2. **Curated settings.** Each section in the file lists its settings in menu order. A listed name the game's defaults don't contain is **skipped**: the game removed or renamed it, and showing it would write a value nothing reads. A name listed twice is kept once.
3. **Everything else is still editable.** Any default the file doesn't list, plus any name found only in the player's file (`extraNames`), goes into an automatic **"Other settings"** section (`<tab>.other`). Its tab is chosen by the file's `fallback` prefix rules (`Hmd…` → comms, `SysSpec…` → graphics…), and it gets a raw number or text field and a label generated from its name (`labelFromName`: `HmdIPDScale` → "Hmd IPD Scale"). This is what makes the tab cover *all* settings, including ones a game patch adds before the file is updated.

**Text.** Every label, description, unit and choice in the file is a reference resolved through `resolveText(ref, text)`:

| Reference | Resolved from | Example |
|---|---|---|
| `@key` | The game's own localization (`base.ini` in the selected language) | `@pause_OptionsFOV` → "Field Of View" |
| `=text` | Used literally, for text that only exists inside the executable | `=Native AA` |
| `a.b.c` | The app's UI catalog (`ui.json`), so it's translated with the app | `game_settings.labels.width` |

- If a setting has no explicit `description` and its label is `@key`, the description is `@keyDesc` when the game has one (the game's own convention, such as `pause_OptionsEnableFOIPDesc`).
- If a label resolves to nothing, the name-generated label is used instead, so a renamed loc key never leaves a blank row.

**Kinds.** `SettingKind` is `Toggle`, `Slider`, `Choice`, `Number` or `Text`:

- **Toggle.** `toggleChecked()` treats any non-zero number as on, so `1`, `1.0` and `-1` all read as checked. `toggleValue()` writes `1` or `0`. With `"invert": true`, the checkbox shows the opposite of the stored value. That exists for options whose game label describes the opposite of the attribute, such as "Defaults - Flight - Decoupled On", which is stored as `IFCS_Setting_CoupledEnabled`.
- **Slider.** `min`, `max` and `step` are in stored units; `scale` and `unit` are for display. Volumes are stored 0–1 and shown 0–100 %.
- **Choice.** Each choice is a `value` and a label. A value the player has that isn't in the list (for example a new upscaler added by a patch) is shown as "Value N" rather than being lost or overwritten.
- **Number / Text.** A plain field, used whenever the valid range or the meaning of the numbers isn't known for certain.

## `Bindings.h` / `Bindings.cpp`

Everything about keybinds except the player's file: the game's catalog of bindable actions, the controller option tree, key names, and naming inputs.

**Devices and input names.** `Device` is keyboard, mouse, gamepad or joystick. In `actionmaps.xml` every bound input is prefixed with its device and instance: `kb1_`, `mo1_`, `gp1_`, `js1_` to `js8_`.

- `inputPrefix()` builds the prefix and `parseInput()` splits `js2_button12` back into a joystick, instance 2, `button12`.
- An input of a single space (`kb1_ `) means **deliberately unbound**: the player cleared a default. That's different from having no rebind at all, which means "use the game's default". `blankInput()` produces that space.
- Combinations are written with `+`, modifier first, such as `lalt+k` or `lctrl+mouse2`.

**The default profile.** `parseDefaultProfile(xml, text)` reads `Data/Libs/Config/defaultProfile.xml`:

- **Activation modes** (`tap`, `press`, `hold`, `double_tap`, `delayed_press_medium`…), offered in the bind dialog.
- **Action maps** (`spaceship_movement`, `player`, `vehicle_general`…), each with a label and category. Maps and actions **without a `UILabel` are skipped**: those are the game's internal and debug bindings, which its own keybinding menu hides too (for example the `debug` and `flycam` maps).
- **Each action's default bindings**, which come in three shapes, all collected into `ActionDef::defaults`:
  - attributes on the action: `keyboard="ralt+r"`, `gamepad="thumbry"`, `joystick="y"`, `mouse="maxis_x"`;
  - a child element per device with its own activation mode: `<gamepad activationMode="hold" input="triggerl_btn" />`;
  - several inputs for one device: `<gamepad><inputdata input="dpad_up" /><inputdata input="thumbr_up" /></gamepad>`.

  A blank or single-space value means no default for that device.
- **Mouse inputs hide in the keyboard attribute.** The game's defaults put mouse buttons under `keyboard`, such as `keyboard="mouse2"`, but rebinds use the mouse device (`mo1_mouse2`). `defaultDevice()` moves any default whose last part is `mouse…`, `maxis…` or `mwheel…` to the mouse.

**Option trees.** The `<optiontree>` elements (one each for keyboard-and-mouse, gamepad and joystick) are the Controls menu's sensitivity, inversion and curve settings, nested into groups such as `flight` → `flight_move` → `flight_move_pitch`:

- `OptionTree` flattens them in menu order, keeping each node's depth and parent.
- `UIShowInvert` / `UIShowCurve` are `1` where the game shows a control. `-1` and `0` mark headings and hidden levels, and the page shows those as headings.
- A node's `invert`, `exponent` and `nonlinearity_curve` are **defaults that its children inherit**. `inheritedInvert()` and `inheritedExponent()` walk up the parents to find the effective default.
- `invert_cvar` names a console variable that also inverts that axis. `fps_view_pitch` is tied to `cl_invertMouse`, which is the "Invert Mouse" option in `attributes.xml`. The page shows it as a hint.
- The `joystick` tree has `instances="8"`: one set of options per joystick.

**Key names.** `KeyLabels::parse()` reads `Data/Libs/Config/keybinding_localization.xml`, the game's table of input name → localization key per device (`keyboard`, `mouse`, `control_pad`, `joystick1`–`4`):

- `describe(device, input)` turns `ralt+mouse2` into "Right Alt + Right Mouse Button". Each part is looked up in the device's table and then the keyboard's, because modifiers are keyboard keys even in a mouse binding. Anything unknown is shown with its raw name tidied up.
- `inputs(device)` lists the valid input names, which the bind dialog offers for gamepads and joysticks.

**Capturing keys.** `keyNameFromQt(key, nativeScanCode, keypad)` turns a key press from Qt into the game's key name:

- Letters, digits, F-keys, navigation and punctuation map one to one (`Key_PageDown` → `pgdn`, `Key_BracketLeft` → `lbracket`).
- With Qt's keypad flag, digits and operators become `np_…`.
- **Left versus right modifiers** can't be told apart from Qt's key code, so they're told apart by the native scan code. On Windows those are set-1 scan codes (right Ctrl and right Alt carry the extended bit, `0x11D` and `0x138`). On Linux they're XKB key codes (evdev + 8: left/right Shift 50/62, Ctrl 37/105, Alt 64/108). Unknown codes fall back to the left key.
- `mouseButtonName()` maps Qt's mouse buttons to `mouse1`–`mouse8`.

## `ActionMapsFile.h` / `ActionMapsFile.cpp`

The player's `actionmaps.xml`, held as a [pugixml](https://pugixml.org/) document so that **everything the app doesn't edit survives untouched**: other profiles, `modifiers`, categories, attributes from future game versions.

**Structure.** The current format is `<ActionMaps><ActionProfiles profileName="default" …>` containing, in this order:

- `deviceoptions` (dead zones per physical device);
- `options` (one per device type and instance, with the device's `Product` name);
- `modifiers`;
- one `actionmap` per map that has rebinds, each holding `action` → `rebind` elements.

`profile()` picks the `default` profile, falling back to the first profile, and then to the root itself for the older layout-file format, which has no `ActionProfiles`. `empty()` builds the skeleton the game writes for a new profile, used when the file doesn't exist yet.

**Rebinds.**

- `rebind()` and `setRebind()` find the `rebind` for one device instance by its input prefix, creating the `actionmap` and `action` elements as needed.
- `activationMode` and `multiTap` (written only for 2 or more taps) are optional attributes.
- `removeRebind()` deletes the rebind and then prunes `action` and `actionmap` elements left empty. `removeRebinds(device, instance)` does that for a whole device.
- `rebinds()` lists every rebind, which the controller uses for counting changes and finding joystick instances.

**Options.** `option()`, `setOption()` and `removeOption()` read and write one attribute (`invert`, `exponent`) on a group element inside `<options type="…" instance="…">`, for example `<flight_move_pitch invert="1" />`. `setCurve()` writes a group's `nonlinearity_curve` points. A new `options` element is inserted before `modifiers`, where the game puts it, and empty group elements are removed.

**Dead zones.** `deviceOption()` and its siblings edit `<deviceoptions name="<product>"><option input="x" deadzone="0.05" /></deviceoptions>`. The name must match the device's `Product` string exactly, including the leading and double spaces the game writes (`" VKB-Sim Space Gunfighter  {0126231D-…}"`), so `devices()` returns `Product` untrimmed and only the UI trims it for display.

**Format on save.** `serialize()` indents with one space and writes **CRLF** line endings, like the game. pugixml writes empty elements as `<x />` where the game sometimes writes `<x/>`; the game reads both. A parse → serialize → parse → serialize cycle is stable, which the tests check on real files.

**Copies.** The class is copyable (it deep-copies the document) so the controller can keep a saved copy next to the edited one and discard edits by assignment.

## `resources/gamesettings/settings.json`

The curated description of the Options menu, compiled into the app at `:/gamesettings/settings.json`.

```json
{
  "otherLabel": "game_settings.sections.other",
  "tabs": [ { "id": "gameplay", "label": "@pause_ForegroundOptionMenuButtonGameSettings" }, … ],
  "fallback": [ { "prefix": "Hmd", "tab": "comms" }, …, { "prefix": "", "tab": "gameplay" } ],
  "choiceSets": { "quality": [ { "value": "-1", "label": "game_settings.choices.from_preset" }, … ] },
  "sections": [
    { "id": "gameplay.general", "tab": "gameplay", "label": "game_settings.sections.general",
      "settings": [
        { "name": "ShowHints", "label": "@pause_OptionsShowHints", "type": "toggle" },
        { "name": "CrosshairOpacity", "label": "@pause_OptionsCrosshairOpacity", "type": "slider",
          "min": 0, "max": 1, "step": 0.01, "scale": 100, "decimals": 0, "unit": "=%" },
        { "name": "VJoyVisibility", "label": "@pause_Options_vjoy_pilot_visibility", "type": "choice",
          "choices": [ { "value": "0", "label": "@pause_Options_vjoy_visibility_never" }, … ] },
        { "name": "SysSpec_Fog", "label": "@pause_OptionsFog", "type": "choice", "choices": "quality" }
      ] }
  ]
}
```

- **Tabs.** The six tabs and their names are the game's own (`pause_ForegroundOptionMenuButton…`). The `keybinds` tab has no sections; the page draws it from the default profile instead.
- **Order.** Sections and the settings within them follow the order of the game's menu. That order was taken from the executable, which lists the menu's label keys in menu order, followed by a table of setting names and console variables.
- **Setting fields.** `name` (required), `label`, `description`, `type`, `min`, `max`, `step`, `scale`, `decimals`, `unit`, `invert`, `restart` (shows ⟳: the change needs a game restart; used for resolution and window mode), and `choices`, either inline or the name of a `choiceSets` entry.
- **Choice values are only written where they could be verified:**
  - the order of value labels in the executable (`Native AA`, `Quality (66%)`, `Balanced (57%)`, `Performance (50%)` before `Upscaling`);
  - the game's own data (the ship computer verbosity labels Off–Full in order);
  - a known engine enum (Wwise's panning rule: speakers 0, headphones 1).

  Where the meaning of the numbers isn't certain (crosshair mode, window mode, head-tracking source, gimbal slaving and others), the setting is a plain **number** field and its tooltip names the console variable, rather than a dropdown that might label values wrongly. Turning one into a choice later only needs a `choices` list.

See [How-to recipes](Dev-How-To#add-or-curate-a-game-setting) for adding or correcting a setting.
