# Solstice — Reef

A light-slate desktop with teal and steel-blue patterns. Reef uses a deeper version of [CDE Default’s](https://github.com/cdesktopenv/cde/blob/master/cde/programs/palettes/Default.dp) panel teal for window focus and terminal selections. A soft salmon marks the selected row in btop.

![Solstice Reef with Neovim, btop, a terminal and Folio on the teal and steel blue Solyaris wallpaper](preview.png)

## Install

```bash
omarchy theme install https://github.com/circumspace/omarchy-solstice-reef-theme
```

Select **Solstice Reef** in the theme picker. For a manual install, clone the repository instead:

```bash
git clone https://github.com/circumspace/omarchy-solstice-reef-theme ~/.config/omarchy/themes/solstice-reef
omarchy theme set solstice-reef
```

## Palette

| Role | Color |
| --- | --- |
| Canvas | `#CAD1D9` |
| Body text | `#000000` |
| Focused window and terminal selection | `#2E6B7E` |
| Selected terminal text | `#FFFFFF` |
| Inactive window | `#999999` |
| Prompts and btop selected text | `#004452` |
| btop selected row | `#DEC3AE` |

Omarchy generates the terminal, editor and shell palettes from [`colors.toml`](colors.toml). The six standard terminal hues and their six bright variants use deeper ink for emphasis. The lowest contrast among these twelve colors is 4.61:1 on the canvas. Selected text in btop has 6.43:1 contrast against its row.

## Wallpapers and bar

The preview shows **Solyaris** with Omarchy’s stock transparent top bar and four equally sized, undimmed windows. The theme leaves your bar layout, fonts, window corners and opacity settings alone.

The [eleven 6K wallpapers](backgrounds/) use [NsCDE](https://github.com/NsCDE/NsCDE) tile patterns at 8× scale. All eleven wallpapers use the same two-color pair: teal `#68B4C0` and steel blue `#ACBFDB`. Their colors keep the clock, logo and workspace indicators visible through a clear bar. Cycle wallpapers with `omarchy theme bg next`. For a busy personal photo, try `omarchy bar background glassy` or `omarchy bar background opaque`. Use `omarchy bar background none` to return to a clear bar.

Captured with [Omarchy Theme Photograph](https://github.com/andreas-bylund/omarchy-theme-photograph).

## Other Solstice themes

[Crimson](https://github.com/circumspace/omarchy-solstice-crimson-theme) · [Tundra](https://github.com/circumspace/omarchy-solstice-tundra-theme) · [Nightwatch](https://github.com/circumspace/omarchy-solstice-nightwatch-theme) · [Duskwatch](https://github.com/circumspace/omarchy-solstice-duskwatch-theme)

## License

MIT — see [LICENSE](LICENSE).
