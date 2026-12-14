# Kagi Nord Light/Dark Theme

A custom CSS theme for Kagi Search built on the official **Nord** palette: dark mode uses Nord colors directly, light mode uses **Foxberry**'s light-variant Nord values.

Copy and paste the contents of custom.css into the Custom CSS box in your Kagi appearance settings.

Set your theme colors in Kagi appearance settings to:
- Light: #E5E9F0 (the CSS derives an even lighter page background from this via color-mix)
- Dark: #2E3440

# How custom.css is structured

1. **Official Nord palette** — `--nord0` to `--nord15` in the first `:root` block.
2. **Foxberry mods** — light-variant values (`--foxberry-*` surfaces/text, `--nordN-text` / `-bright` / `-badge` per accent) in the second `:root` block.
3. **Light theme** — third `:root` block mapping Kagi/theme variables onto the Foxberry values.
4. **Dark theme** — `.theme_dark, .theme_moon_dark` block mapping the same variables onto official Nord colors.

# Color Palettes

Your theme switches between light (**Foxberry Nord-light**) and dark (**Nord**) via your browser/system settings and the Kagi sidebar toggle.

## Dark — official Nord

Dark mode maps Kagi's variables onto the official [Nord palette](https://www.nordtheme.com/docs/colors-and-palettes): Polar Night for backgrounds, Snow Storm for text, Frost/Aurora for accents.

### Polar Night
| Color | Hex | Used for |
|-------|-----|----------|
| nord0 | #2E3440 | Page background |
| nord1 | #3B4252 | Search box / inputs |
| nord2 | #434C5E | Borders |
| nord3 | #4C566A | Comments |

### Snow Storm
| Color | Hex | Used for |
|-------|-----|----------|
| nord4 | #D8DEE9 | Text |
| nord5 | #E5E9F0 | — |
| nord6 | #ECEFF4 | — |

### Frost
| Color | Hex | Used for |
|-------|-----|----------|
| nord7 | #8FBCBB | — |
| nord8 | #88C0D0 | Titles / blue accents |
| nord9 | #81A1C1 | — |
| nord10 | #5E81AC | — |

### Aurora
| Color | Hex | Used for |
|-------|-----|----------|
| nord11 | #BF616A | — |
| nord12 | #D08770 | Orange accent |
| nord13 | #EBCB8B | Accent (buttons/toggles) |
| nord14 | #A3BE8C | Green accent |
| nord15 | #B48EAD | Visited links / purple accent |

## Light — Foxberry (Nord light variant)

Light mode uses the light-variant values from the [Foxberry palette spec](https://github.com/miskiewiczm/foxberry/blob/main/docs/PALETTE.md): Snow Storm-derived surfaces, Polar Night text, and darker "text" variants of the Frost/Aurora accents for readable contrast on light backgrounds.

| Variable | Hex | Used for |
|----------|-----|----------|
| --foxberry-bg | #E5E9F0 | Page background (lightened further via color-mix) |
| --foxberry-bg-raised | #EFF2F6 | Raised surfaces |
| --foxberry-panel | #DFE3EA | Panels |
| --foxberry-chrome | #D1D6E0 | Header chrome |
| --foxberry-surface | #D8DEE9 | Panels / selection |
| --foxberry-line | #C9D0DC | Borders / separators |
| --foxberry-text | #3B4252 | Base text |
| --foxberry-text-strong | #2E3440 | Text on accent |
| --foxberry-text-dim | #4C566A | Dimmed text |
| --foxberry-comment | #6A7488 | Comments |
| --foxberry-hint | #8E97A8 | Hints |

Accents use the per-color `text` variants, e.g. `--nord10-text: #3F79A8` for links, `--nord12-text: #B15E37` for the orange accent, `--nord13-text: #967044` (bronze) for warnings, `--nord14-text: #4E8044` green, `--nord15-text: #986393` purple.

# Fonts

If you'd like to change the font, add the following CSS and include the name of your desired font:

```
body {
    font-family: Arial, sans-serif !important;
}
```

For example, to use the Poppins font:

```
body {
    font-family: Poppins sans-serif !important;
}
```

# Underlined Search Result Titles

Result titles currently have no underline (`--result-item-title-border: transparent`). To add one back, set that variable to a visible color in the light and dark blocks, e.g.:

```
--result-item-title-border: var(--nord10-text); /* light */
--result-item-title-border: var(--nord8);       /* dark */
```

# Credits & inspirations

- **Inspiration:** the original custom Kagi theme by [jcrabapple](https://github.com/jcrabapple) — upstream repo [`jcrabapple/kagi_nord_light-dark`](https://github.com/jcrabapple/kagi_nord_light-dark). No code remains from it, but it was the starting point. If you enjoy themes like this, consider supporting the original author via their [Kofi page](https://ko-fi.com/jcrabapple).
- **Dark palette:** the official [Nord palette](https://www.nordtheme.com/docs/colors-and-palettes) (nordtheme.com).
- **Light palette:** [Foxberry](https://github.com/miskiewiczm/foxberry) by [miskiewiczm](https://github.com/miskiewiczm) — light-variant Nord values per its [palette specification](https://github.com/miskiewiczm/foxberry/blob/main/docs/PALETTE.md).
- **Structure inspiration:** an [ayu Vivid theme for Kagi](https://github.com/ayu-theme/ayu-colors) — the CSS organization (palette vars in `:root`, dark overrides under `.theme_dark, .theme_moon_dark`, then component rules) follows that pattern.
