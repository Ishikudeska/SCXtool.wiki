# `src/core/i18n`

The app's interface translations. A port of Smart Citizen's `i18n.py`, plugged into Qt's translation system so QML's ordinary `qsTr()` works with the JSON catalogs.

Source: [`src/core/i18n`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/core/i18n)

Notes: [the comments that used to be in these files](Notes-src-core-i18n), each linked to the line it described.

## `Translator.h` / `Translator.cpp`

**The catalog files.** UI text lives in `resources/languages/<language>/ui.json`: a tree of sections whose leaves are objects with two fields, `"ht"` (a human translation) and `"at"` (a machine translation). A plain string leaf is also accepted.

```json
{ "missions": { "empty_hint": { "ht": "No missions match these filters.", "at": "" } } }
```

**How a key resolves.**

1. The leaf's `ht`, if it has one; otherwise its `at`.
2. A blank leaf (both empty) or a missing key in another language falls back to the **English** text.
3. A key missing from English too shows the key itself (`missions.empty_hint`), which makes missing strings easy to spot.

**`Catalog`**: one language's strings layered over English and flattened to dotted keys (`"missions.empty_hint"`). `Catalog::load(languagesDir, language)` builds it; an unreadable or malformed file contributes nothing rather than failing. It's immutable once built, so lookups need no locking. `deepMerge` is the layering rule from `i18n.py`: sections merge, a leaf with text replaces the English leaf, a blank leaf keeps it.

**`JsonTranslator`**: a `QTranslator` that answers `qsTr("dotted.key")` from a `Catalog`. The app installs one on the application. Keys it doesn't know, including Qt's own English source strings, are left alone. Switching language swaps the catalog atomically (`setCatalog`); the app then re-installs the translator so every `qsTr` binding re-evaluates.

**From C++:** `i18n::tr("dotted.key", args)` goes through the same installed translator. Controllers in `app` use their `text(...)` helper, which calls this.

**Arguments.** `format(text, args)` implements Python's `str.format(**args)` for named fields: `{name}`, `{count:,}` with thousands separators, and `{{` / `}}` for literal braces. A field with no value, or a malformed template, returns the text unchanged, as the Python did.

**Languages.** `availableLanguages(languagesDir)` lists English plus every language whose `ui.json` holds at least one real string.

Keeping keys in sync is done with the scripts in `tools/i18n` (see [How-to: add a UI string](Dev-How-To#add-a-ui-string)). How human versus machine translations are tracked is described in `resources/languages/TRANSLATIONS.md`.
