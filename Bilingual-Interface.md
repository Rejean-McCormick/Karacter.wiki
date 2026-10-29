# English / French Interface

Karacter 4.5 includes a **FR / EN** language toggle in the top bar.

## What changes

- Interface headings, navigation, labels, tips, and built-in help are translated where supported.
- The selected language is remembered in local browser storage when permitted.
- The character's numeric values remain the same when switching languages.
- The application can be used locally without a translation service or network request.

## What stays the same

- **User-written character content** is not automatically translated.
- **Saved records and character IDs** are not rewritten when changing language.
- **TXT and JSON field formats** are kept stable for compatibility.
- **Generated image prompts** are mainly written in English and preserve your own entered descriptions.

## Troubleshooting language switching

If the FR / EN controls are missing, check that the following files came from the same Karacter 4.5 distribution and are in their expected locations:

```text
index.html
js/data.js
js/app.js
js/i18n.js
css/main.css
```

Reload the page after checking the directory structure. If a particular phrase remains in French, that may be user-entered content or a built-in text not covered by the interface translation layer.

**Next:** [Installation](Installation) · [Troubleshooting](Troubleshooting)
