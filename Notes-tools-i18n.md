# Notes: `tools/i18n`

The comments that used to sit in the source files of `tools/i18n`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [Developer tools](Dev-Tools).

## `add_keys.py`

**[Lines 1–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/i18n/add_keys.py#L1-L9)** · module docstring

Add English UI strings to resources/languages/english/ui.json.

```
python tools/i18n/add_keys.py strings.json
```

strings.json maps dotted keys to English text ({"scx.yes": "Yes"}). New leaves are written as {"ht": text, "at": ""} like the rest of the file; existing keys are left alone unless --replace is given. Other languages fall back to English until translated.

## `check_keys.py`

**[Lines 1–8](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/i18n/check_keys.py#L1-L8)** · module docstring

Report UI text keys the C++/QML code asks for that the English catalog lacks.

Scans src/ for qsTr("a.b"), tr("a.b") and text("a.b") with a dotted key and checks each against resources/languages/english/ui.json. Exit status 1 when any is missing.

```
python tools/i18n/check_keys.py
```

**[Line 29](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/i18n/check_keys.py#L29)** · on `ignore = {"dot.key"}`

an example in a comment
