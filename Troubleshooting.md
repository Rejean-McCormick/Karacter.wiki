# Troubleshooting

## I still see an old 1–7 scale

You are probably opening an older HTML file (`karacter_v4.html`, for example). Open **`index.html` from Karacter 4.5**. A current personality axis has **two linked 0–6 sliders** with a total of six.

## The FR / EN controls do not appear

Confirm `js/i18n.js` exists next to `js/app.js` and `js/data.js` in the extracted project. Reload the latest `index.html`.

## The app is blank or missing styles

Make sure the ZIP was fully extracted and you kept the original folder structure. The page needs `css/main.css`, all three `js/` files, and `assets/logo.svg`.

## Characters disappeared after moving the folder

Local storage behavior can depend on the browser and the `file://` path. Return to the old installation, export **Backup ZIP**, then import it into the new one. Opening the files from a new location does not necessarily expose earlier browser records.

## My portrait disappeared

Check both the **selected character** and the **current theme**. Different themes have different portrait slots. Browser image storage may also have been cleared or restricted.

## My TXT character sheet has no picture

Expected: TXT contains a readable character record, not image bytes. Use **JSON** or **Backup ZIP** to preserve the gallery images.

## The image prompt does not change after I move a slider

If you manually edited the prompt text, Karacter protects those edits. Select **Regenerate** to rebuild a new prompt from the current profile and polarity settings.

## Dragging an image doesn't work

Download the generated image file to your device first; dragging an image preview from another page may not supply a supported file. Upload a PNG, JPEG, WEBP, GIF, or AVIF under 30 MB, and check browser support.

## Importing a complete backup replaced my characters

Full ZIP/JSON restore **replaces the current collection** after confirmation. Restore your previous backup, if available. To add or update individual characters, import character TXT files instead.

## The app does not generate portraits directly

By design, Karacter prepares prompts. Generate the picture in ChatGPT or another external tool, then import the saved image.

## Still stuck?

Check [Installation](Installation), [Character Sheets and Backups](Character-Sheets-and-Backups), and [Technical Reference](Technical-Reference). When reporting a bug, include the Karacter version, browser, steps to reproduce, and whether you opened it with `file://`.
