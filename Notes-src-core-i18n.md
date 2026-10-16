# Notes: `src/core/i18n`

The comments that used to sit in the source files of `src/core/i18n`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/core/i18n`](Code-src-core-i18n).

## `Translator.cpp`

**[Line 33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L33)** · in `loadTree`, above `if (bytes.startsWith("\xEF\xBB\xBF") || error.error != QJsonParseError::NoError || !doc.isObject()) {`

json.load rejects a BOM; so does this, rather than half-loading.

**[Line 46](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L46)** · above `QString leafValue(const QJsonValue &v)`

"ht" if set, else "at"; a plain string is itself; anything else is blank.

**[Line 61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L61)** · in `flatten`, above `if (it.key().contains(u'.'))`

A dotted name cannot be addressed by a dot path.

**[Line 88](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L88)** · above `QString pyStr(const QVariant &v)`

Python's str() of a format argument.

**[Line 113](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L113)** · above `QString groupThousands(const QVariant &v)`

format(value, ",") for an integer: "1,234,567".

**[Line 133](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L133)** · in `formatField`, on `return std::nullopt;`

KeyError

**[Line 138](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L138)** · in `formatField`, on `return std::nullopt;`

a spec the UI text never uses

**[Line 169](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L169)** · in `deepMerge`, above `if (!leafValue(v).isEmpty() || !base.contains(k))`

A blank leaf keeps the English one as the floor.

**[Line 223](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L223)** · in `format`, above `qsizetype depth = 1;`

The field runs to the matching brace (a spec may nest one).

**[Line 241](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L241)** · in `format`, on `return text;`

"Single '}' encountered"

**[Line 252](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.cpp#L252)** · in `tr`, above `return args.isEmpty() ? text : format(text, args);`

The Python only formats when arguments are given.

## `Translator.h`

**[Lines 13–18](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L13-L18)** · above `namespace core::i18n {`

UI text from resources/languages/&lt;lang>/ui.json: a tree of sections whose leaves are {"ht": human, "at": AI} objects (plain strings still accepted). A leaf shows "ht", else "at"; a blank leaf leaves the English text in place, and a missing key shows the key itself. QML asks with qsTr("dot.key") and C++ with i18n::tr("dot.key"); both reach the JsonTranslator installed on the application.

**[Lines 23–24](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L23-L24)** · above `class Catalog`

One language's strings over the English base, flattened to "a.b.c" keys. Immutable once built, so lookups need no locking.

**[Lines 30–31](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L30-L31)** · in `class Catalog`, above `static Catalog load(const QString &languagesDir, const QString &language);`

English from `languagesDir`, overlaid with `language`. An unreadable or malformed file contributes nothing.

**[Line 33](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L33)** · in `class Catalog`, above `static Catalog fromTrees(const QString &language, const QJsonObject &english,`

From already-parsed trees (tests).

**[Line 39](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L39)** · in `class Catalog`, above `QString lookup(const QString &key) const { return strings_.value(key); }`

The display text, or a null string when the key is missing or blank.

**[Lines 47–48](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L47-L48)** · above `void deepMerge(QJsonObject &base, const QJsonObject &overlay);`

i18n.py's \_deep\_merge: sections merge, a leaf with text replaces the base leaf whole, a blank leaf keeps the base, anything else replaces.

**[Lines 51–52](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L51-L52)** · above `class JsonTranslator : public QTranslator`

Serves qsTr()/QCoreApplication::translate() from a Catalog. Unknown keys (including Qt's own English source strings) are left untranslated.

**[Lines 60–61](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L60-L61)** · in `class JsonTranslator`, above `void setCatalog(std::shared_ptr<const Catalog> catalog);`

Swaps the catalog in atomically. Reinstall the translator (or post a LanguageChange) afterwards so the UI refreshes.

**[Lines 73–75](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L73-L75)** · above `QString format(const QString &text, const QVariantHash &args);`

str.format(\*\*args) for named fields: "{name}", "{count:,}" (thousands separators), "{{" and "}}". A field without a value, or a malformed template, returns `text` unchanged, like the Python's fallback.

**[Lines 78–79](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L78-L79)** · above `QString tr(const char *key, const QVariantHash &args = {});`

The text for `key` from the installed translators, formatted with `args`; the key itself when no translation exists.

**[Lines 82–83](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/core/i18n/Translator.h#L82-L83)** · above `QStringList availableLanguages(const QString &languagesDir);`

Languages whose ui.json holds at least one string ("\_comment" fields do not count), plus English; sorted.
