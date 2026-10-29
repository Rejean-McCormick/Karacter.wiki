# Portrait Gallery

## Importing portraits

Once you have generated and saved a portrait:

1. Select the character and the intended **visual theme**.
2. Drop the image file onto the **Character portrait** area, or select the upload control.
3. Karacter processes the image and displays it as a square thumbnail.
4. Switch to **Gallery** to view characters in the active theme.

You can also place images onto the appropriate character card in the gallery.

## Supported files and processing

- Supported input types: PNG, JPEG, WEBP, GIF, and AVIF, subject to browser support.
- Maximum uploaded file size: **30 MB** per image.
- Karacter takes a **center-cropped square** from the source image.
- The stored/downloadable portrait is a **1024 × 1024 PNG**.
- Original files on your computer are **not renamed or overwritten**.

The generated download name follows the character and visual theme, such as `karacter_king-klown_alien.png` (the exact slug depends on the current name/theme).

## Per-theme portraits

Each character can have **one portrait per theme**. For example:

| Character | Theme | Stored slot |
|---|---|---|
| King Klown | Original | Original portrait |
| King Klown | Aliens | Alien portrait |
| King Klown | Hockey | Hockey portrait |

Changing themes switches which slot is displayed; it does **not** erase the other versions or change the character's personality.

## Storage and backups

Portrait files are stored in the browser when image storage is available. **TXT character sheets do not contain image bytes.** To preserve all portraits, export a complete **JSON** or **Backup ZIP**.

The `portraits/` folder in the project is only a convenient folder for images you manually store there. The browser cannot silently save files into it.

**Next:** [Character Sheets and Backups](Character-Sheets-and-Backups) · [Visual Themes and Prompts](Visual-Themes-and-Prompts)
