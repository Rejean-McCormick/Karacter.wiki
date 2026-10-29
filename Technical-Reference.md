# Technical Reference

## Project layout

Karacter 4.5 uses plain browser-side HTML, CSS, and JavaScript:

```text
Karacter_project_4_5/
├── index.html             Main interface and script entry point
├── css/
│   └── main.css           Responsive styles and layout
├── js/
│   ├── data.js            Themes, axes, sample characters, archetypes, scenarios
│   ├── app.js             UI behavior, prompts, images, import/export
│   └── i18n.js            FR / EN interface language layer
├── assets/
│   └── logo.svg           Karacter logo
├── fiches/
│   └── king-klown.txt     Importable sample character
├── portraits/             Optional manual image organization
├── sauvegardes/           Optional manual backup organization
└── docs/                  English project documentation
```

This GitHub Wiki is a **separate documentation repository**. Its `.md` files do not belong inside the app's `js/`, `css/`, or `assets/` directories.

## Script order

The entry page loads `js/data.js`, `js/app.js`, then `js/i18n.js` with `defer`. Preserve those paths and their loading order when reorganizing the project.

## Data model

- A character contains an identity, contextual notes, emotions, polarity axes, and per-theme image references.
- Each polarity has a left and right label and related visual/contextual guidance.
- The paired score model stores one value from 0 to 6; the other score is calculated as `6 - value`.
- Theme selection changes the visual prompt and active portrait slot, **not** the personality axis values.

## Storage

| Browser feature | Used for |
|---|---|
| `localStorage` | Character state and local UI preferences |
| `IndexedDB` | Stored portrait blobs (when available) |
| File downloads | TXT exports, JSON data, ZIP backups, PNG portraits |

The app does not have a cloud database, login system, server synchronization, or integrated image-generation API.

## Customization

| File | Where to change things |
|---|---|
| `css/main.css` | Colors, spacing, layouts, responsive behavior |
| `js/data.js` | Themes, default axes, archetypes, sample characters |
| `js/app.js` | Editing, gallery, prompts, imports, exports |
| `js/i18n.js` | English/French interface translations |
| `assets/logo.svg` | Brand mark asset |

Test import/export and older backups after modifying stored data fields. **Never use the current browser state as your only copy of important characters.**

## Publishing a wiki

GitHub Wikis are separate Git repositories (`OWNER/REPO.wiki.git`). To publish this documentation, use the companion publishing instructions supplied with the wiki archive.

**Next:** [Character Sheets and Backups](Character-Sheets-and-Backups) · [Home](Home)
