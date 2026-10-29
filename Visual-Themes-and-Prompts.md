# Visual Themes and Image Prompts

## Visual themes

Karacter can reinterpret the same character in several worlds while retaining their personality:

| Theme | Visual direction |
|---|---|
| Original | The character's own world, with no imposed species or profession |
| Aliens | Reimagined as an extraterrestrial character |
| Women | Reimagined as a woman while preserving personality |
| Mythology | Reimagined as a mythological or fantasy creature |
| Hockey | Reimagined as a hockey player |
| Custom | A shared world description you provide |

A theme applies to the **visual representation**. It does not edit the underlying personality axes or the character's motivations.

## Illustration styles

Select an illustration style in the theme settings, such as **Storybook**, **3D video game**, **Comic book**, **Animation**, **Painted fantasy**, or **Photographic**.

## Prompt workflow

1. Open a character in **Studio**.
2. Select the current theme and an illustration style.
3. Fill the **Visual signature** field with recognizable details.
4. Adjust the **Personality polarities**; the prompt uses their paired scores and visual cues.
5. Review the **ChatGPT / DALL·E prompt** field.
6. Select **Copy prompt** to copy it, then generate a square portrait in an external image generator.
7. Save the output image and import it into Karacter.

The prompt is primarily in English, even if the application is set to French. User-entered words are preserved as written.

## Prompt behavior

Karacter requests a **square 1024 × 1024** portrait. It combines the current theme, selected style, visual signature, character motivation, and personality cues to encourage recognizable interpretations across different worlds.

If you edit the prompt manually, Karacter preserves your text until you select **Regenerate**. The latest slider settings are used when it regenerates.

## Export prompts for a collection

In **Gallery** or **Archetypes**, use the batch-prompt export to save a TXT file containing prompts for the currently displayed collection and active theme. This is useful for creating several portraits in one visual universe.

## Limitations

- Karacter **does not generate images itself** or call DALL·E directly.
- Generating images requires an external image tool and may require an internet connection or an external account.
- Karacter does **not** create a deterministic identical face across different tools; visual continuity depends on your descriptions, reference images, and the generator.

**Next:** [Portrait Gallery](Portrait-Gallery) · [Personality Polarities](Personality-Polarities)
