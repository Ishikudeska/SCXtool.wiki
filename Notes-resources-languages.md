# Notes: `resources/languages`

The comments that used to sit in the source files of `resources/languages`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code.

## `sources.json`

**[Line 2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/resources/languages/sources.json#L2)** · `_comment` field

Maps a UI language (as named in the app) to a URL for that language's global.ini. On switching to a non-English language, Smart Citizen downloads this file and uses it as the base.ini for that language instead of the English Data.p4k extraction. English is intentionally absent (it uses the local P4K extraction). Use a raw file URL (raw.githubusercontent.com/...), not a github.com /blob/ or /tree/ page URL, which serve HTML. A blank value means no URL is mapped yet; set one here or via the Config tab's 'Map Language File' button (which stores a per-user override that wins over this file).
