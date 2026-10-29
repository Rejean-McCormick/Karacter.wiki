# Character Sheets, Exports, and Backups

## Which format should I use?

| Format | Purpose | Includes portraits? | Reimport |
|---|---|---|---|
| **Individual TXT sheet** | Edit or share a character profile | No | Yes |
| **TXT sheets ZIP** | One human-readable TXT for each character | No | Yes |
| **Batch prompts TXT** | Image prompts for the displayed collection | No | Not as characters |
| **Scenario TXT** | Discussion about one situation | No | Not as a full character |
| **Complete JSON** | Portable collection backup | **Yes** | Yes, replaces collection |
| **Complete Backup ZIP** | JSON backup, plus copies of TXT sheets and prompts | **Yes, in the JSON inside** | Yes, replaces collection |

## Editing a character TXT sheet

1. Open a character and select **TXT sheet**.
2. Open the downloaded file in a text editor.
3. Edit the values within the labeled sections; keep the section markers intact.
4. In **Personality polarities**, each two-pole pair must add up to **6**.
5. Use **Import** to read the updated sheet.

When an imported character matches an existing character ID, Karacter can update the record while preserving its portrait references. TXT files do not contain the binary image data.

A project example is available at `fiches/king-klown.txt`.

## Exporting a complete backup

1. Select **Backup ZIP** (or **JSON**) in the application.
2. Save the file outside the extracted project folder, such as a separate backup location.
3. Keep more than one dated backup if you regularly edit characters or portraits.

**Backup ZIP** includes a JSON payload with the character collection and embedded portraits. The TXT and prompt files included in the archive are additional convenient copies.

## Restoring a backup

1. Export a safety backup of your current collection.
2. In Karacter, select **Import** and choose a complete Karacter ZIP or JSON backup.
3. Confirm the replacement prompt.
4. Verify characters, linked sliders, and theme-specific portraits.

**Important:** Importing a full backup **replaces the current collection**. Importing individual TXT character sheets is a different workflow.

## Migrating from older releases

Older Karacter sheets and saves can be imported. Earlier single-slider or signed/1–7 scales may be converted approximately into the current **paired 0–6** format. Review converted values, as not every older trait maps perfectly to a two-pole axis.

## Storage warning

Browser `localStorage` and `IndexedDB` are not guaranteed long-term archives. Moving `index.html`, clearing site data, or switching browsers may hide or remove saved content. Keep external ZIP backups and test restoration occasionally.

**Next:** [Troubleshooting](Troubleshooting) · [Technical Reference](Technical-Reference)
