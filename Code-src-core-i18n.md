# `src/core/i18n`

Notes moved out of the source files in `src/core/i18n`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Translator.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp)

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L33)** · `if (bytes.startsWith("\xEF\xBB\xBF") || error.error != QJsonParseError::NoError || !doc.isObject()) {`

> json.load rejects a BOM; so does this, rather than half-loading.

**[Line 46](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L46)** · `QString leafValue(const QJsonValue &v)`

> "ht" if set, else "at"; a plain string is itself; anything else is blank.

**[Line 61](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L61)** · `if (it.key().contains(u'.'))`

> A dotted name cannot be addressed by a dot path.

**[Line 88](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L88)** · `QString pyStr(const QVariant &v)`

> Python's str() of a format argument.

**[Line 113](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L113)** · `QString groupThousands(const QVariant &v)`

> format(value, ",") for an integer: "1,234,567".

**[Line 133](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L133)** · `return std::nullopt; // KeyError`

> KeyError

**[Line 138](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L138)** · `return std::nullopt; // a spec the UI text never uses`

> a spec the UI text never uses

**[Line 169](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L169)** · `if (!leafValue(v).isEmpty() || !base.contains(k))`

> A blank leaf keeps the English one as the floor.

**[Line 223](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L223)** · `qsizetype depth = 1;`

> The field runs to the matching brace (a spec may nest one).

**[Line 241](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L241)** · `return text; // "Single '}' encountered"`

> "Single '}' encountered"

**[Line 252](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.cpp#L252)** · `return args.isEmpty() ? text : format(text, args);`

> The Python only formats when arguments are given.

## [`Translator.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h)

**[Line 13](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L13-L18)** · `namespace core::i18n {`

> UI text from resources/languages/&lt;lang&gt;/ui.json: a tree of sections whose
> leaves are {"ht": human, "at": AI} objects (plain strings still accepted).
> A leaf shows "ht", else "at"; a blank leaf leaves the English text in
> place, and a missing key shows the key itself. QML asks with
> qsTr("dot.key") and C++ with i18n::tr("dot.key"); both reach the
> JsonTranslator installed on the application. Ports i18n.py.

**[Line 23](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L23-L24)** · `class Catalog`

> One language's strings over the English base, flattened to "a.b.c" keys.
> Immutable once built, so lookups need no locking.

**[Line 30](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L30-L31)** · `static Catalog load(const QString &languagesDir, const QString &language);`

> English from `languagesDir`, overlaid with `language`. An unreadable
> or malformed file contributes nothing.

**[Line 33](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L33)** · `static Catalog fromTrees(const QString &language, const QJsonObject &english,`

> From already-parsed trees (tests).

**[Line 39](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L39)** · `QString lookup(const QString &key) const { return strings_.value(key); }`

> The display text, or a null string when the key is missing or blank.

**[Line 47](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L47-L48)** · `void deepMerge(QJsonObject &base, const QJsonObject &overlay);`

> i18n.py's _deep_merge: sections merge, a leaf with text replaces the
> base leaf whole, a blank leaf keeps the base, anything else replaces.

**[Line 51](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L51-L52)** · `class JsonTranslator : public QTranslator`

> Serves qsTr()/QCoreApplication::translate() from a Catalog. Unknown keys
> (including Qt's own English source strings) are left untranslated.

**[Line 60](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L60-L61)** · `void setCatalog(std::shared_ptr<const Catalog> catalog);`

> Swaps the catalog in atomically. Reinstall the translator (or post a
> LanguageChange) afterwards so the UI refreshes.

**[Line 73](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L73-L75)** · `QString format(const QString &text, const QVariantHash &args);`

> str.format(**args) for named fields: "{name}", "{count:,}" (thousands
> separators), "{{" and "}}". A field without a value, or a malformed
> template, returns `text` unchanged, like the Python's fallback.

**[Line 78](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L78-L79)** · `QString tr(const char *key, const QVariantHash &args = {});`

> The text for `key` from the installed translators, formatted with
> `args`; the key itself when no translation exists.

**[Line 82](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/core/i18n/Translator.h#L82-L83)** · `QStringList availableLanguages(const QString &languagesDir);`

> Languages whose ui.json holds at least one string ("_comment" fields do
> not count), plus English; sorted.
