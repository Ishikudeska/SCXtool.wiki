# Notes: `tools/icon`

The comments that used to sit in the source files of `tools/icon`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [Developer tools](Dev-Tools).

## `build_ico.py`

**[Lines 1–9](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/icon/build_ico.py#L1-L9)** · module docstring

Build resources/icon/app.ico from the icon SVGs.

```
python tools/icon/build_ico.py [--preview <dir>]
```

Sizes up to 32 px are drawn from app-small.svg, larger ones from app.svg. Each size is stored as a PNG inside the .ico (Windows Vista and later). --preview also writes every size as a PNG to &lt;dir> for checking by eye. Dev-only; needs PyQt6.

**[Line 48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/icon/build_ico.py#L48)** · on `dim = 0 if size >= 256 else size`

0 means 256

**[Line 59](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/tools/icon/build_ico.py#L59)** · on `app = QGuiApplication(sys.argv[:1])`

QPainter needs an application object
