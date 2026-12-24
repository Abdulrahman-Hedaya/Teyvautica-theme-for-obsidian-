# Teyvautica

Version 1.0.0 by Shadow Garden

A Teyvat-inspired Obsidian theme with light and dark modes.

## Color schemes

| Scheme | Tone |
| --- | --- |
| Teyvautica (default) | Parchment and antique gold |
| Mondstadt | Sage blue |
| Liyue | Sandstone and amber |
| Inazuma | Dusty lavender |
| Sumeru | Botanical green |
| Fontaine | Muted aqua |
| Natlan | Terracotta cream |
| Snezhnaya | Icy slate blue |

## Style Settings

Requires the Style Settings community plugin.

- **Colors:** vault-wide color scheme
- **Canvas:** dot color
- **Heading ornaments:** custom symbol for each of H1–H6
- **Heading separators:** on/off for each of H1–H6
- **Separators:** divider ornament and line style (solid, dashed, dotted, double)
- **Tables:** frame width, corner radius, show or hide corner ornaments

## Note CSS classes

Regional classes give a single note its own accents, H2 ornament and divider:
`mondstadt`, `liyue`, `inazuma`, `sumeru`, `fontaine`, `natlan`, `snezhnaya`

```yaml
---
cssclasses:
  - fontaine
---
```

## Callouts

Styled callout types include `archive`, `character`, `history`, `important`, `lore`, `quote`, `region`, `source` and `theory`.

```markdown
> [!lore] Title
> Text
```

## Other elements

- Four-point star marker on the active note
- Transparent and translucent surfaces
- Sidebars that match the note background
- Table corner ornaments in Reading View
- Styled blockquotes, code blocks, embeds and properties
- Matching graph view colors
- Mobile interface styling

## Installation

1. Place the `Teyvautica` folder in `.obsidian/themes/`.
2. Select Teyvautica under **Settings → Appearance → Themes**.
