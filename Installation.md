# Installation and Local Launch

## Requirements

Karacter 4.5 is a local web app. It includes HTML, CSS, and JavaScript and has **no required package installation or compilation step**. A modern browser with JavaScript enabled is needed. Internet access is not required for character editing; generating an image in an external service is separate.

## Launch with the ZIP package

1. Download and extract the full Karacter project archive.
2. Keep the directory layout intact:

   ```text
   Karacter_project_4_5/
   ├── index.html
   ├── css/
   │   └── main.css
   ├── js/
   │   ├── data.js
   │   ├── app.js
   │   └── i18n.js
   ├── assets/
   │   └── logo.svg
   ├── fiches/
   ├── portraits/
   ├── sauvegardes/
   └── docs/
   ```

3. Open `index.html` from the extracted folder.
4. Confirm that the interface appears and select the preferred **FR / EN** language.

## Offline use and data locations

- **Character records:** local browser storage (`localStorage`).
- **Portraits:** browser image storage (`IndexedDB`) when available.
- **Downloads:** saved to the browser's download destination, **not** silently to `fiches/`, `portraits/`, or `sauvegardes/`.

Browser policies for files opened with `file://` can vary. If you move the project, use a different browser, or open it from a different origin, the browser may not display the old local records. This is why a portable [Backup ZIP](Character-Sheets-and-Backups) is important.

If your browser restricts local-file storage, try a compatible browser or serve the directory from a simple local web server. A local web server usually uses a different storage origin, so export before switching.

## Updating versions

1. Open your older Karacter copy.
2. Export a complete backup (preferably **Backup ZIP**).
3. Extract the new version into its own directory.
4. Open the new `index.html` and import the backup.
5. Review any polarities converted from older scale models.

**Next:** [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting)
