# Safety and undo

- Smart Citizen++ only writes the game's `global.ini` for the selected channel and language, and the `g_language` line in `user.cfg`. Nothing else in the install is touched.
- A timestamped backup is taken before every apply, and the last 5 are kept. **Restore Backup** rolls back to any of them.
- **Clear Localization** deletes the custom `global.ini` and returns the game to its stock text in one click. Your edits stay saved in the app.
- `user.ini` is also backed up before every change, and **Restore user.ini** rolls your edits back to an earlier snapshot.
- It only changes localization text. It does not touch game logic or communicate with CIG's servers. CIG has [publicly backed community localization](https://robertsspaceindustries.com/spectrum/community/SC/forum/1/thread/star-citizen-community-localization-update), but use it at your own risk.
