<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Things</h1>

<p align="center">
  Write and plan on a quiet paper-white page: neutral greys, one calm blue for checkboxes and links, and almost no borders, in Light and Dark.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-theme-things%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-theme-things?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A weekly review note with a checklist, a small table and a tip, open beside the file tree in a white, quiet window.">
</picture>

## A page that stays out of the way

Your text sits on a plain white page, and headings use the same dark ink as the title instead of a colour. Quotes and callouts are tinted grey blocks without accent bars, tags are small grey chips, and tables keep only horizontal rules.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same weekly review in editing mode, showing the checklist, table and a short code block.">
</picture>

In editing mode the caret, selection and checkboxes are blue, and code sits on a borderless grey block. Text uses your system's interface font and code its monospace font, so nothing is bundled.

## Plugins in the same quiet frame

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="A week of studio events in an hour grid, with a quiet grey frame around it.">
</picture>

Plugin pages, sidebars and controls take the theme's greys, type, blue accent and small corners, so a plugin such as Calendar sits in the same frame as your notes. Panes are set apart by tone instead of lines.

## Neutral greys in Light and Dark

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/settings.png">
  <img src="gallery/light/settings.png" alt="The Themes page in Settings with this theme selected, in light grey and white with blue switches.">
</picture>

Light puts a white page on soft grey chrome; Dark uses neutral greys rather than tinted blues, and blue buttons carry dark text there. Things follows the app's Light/Dark appearance, which you switch in the status bar, and marks the selected row, here in Settings, with a soft grey chip instead of a blue fill.

## What the theme includes

- **Icons.** Valley's default icons.
- **Details.** One blue, only for checkboxes, links, the caret, focus ring, selection, primary buttons and switches; selected rows as a soft grey chip in the file tree, inspector tabs and Settings; the Icon Rail set apart by a deeper tone, its active item a raised chip; no borders between sidebars, rail, status bar and page, and no tab outline; tables with horizontal rules only; quotes and callouts as tinted grey blocks without accent bars; corners of 4, 6 and 8 px; a graphite tooltip in both modes.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Page | `#ffffff` | `#1f2023` | Note background, active tab |
| Chrome | `#f5f5f7` | `#18191b` | Sidebars, tab bar, status bar, code blocks, quotes and callouts |
| Icon Rail | `#eaeaed` | `#111214` | Icon Rail background |
| Selected rows | `#e4e4e8` | `#2e2f33` | File tree, inspector tabs, Settings navigation |
| Wells | `#ececef` | `#2b2c30` | Inline code, tags |
| Menus | `#ffffff` | `#28292d` | Menus, dialogs, inputs |
| Title ink | `#1d1d1f` | `#f2f2f4` | Note title, headings H1–H4, bold |
| Body text | `#2f3034` | `#dcdde0` | Note and interface text |
| Muted text | `#606268` | `#a2a4aa` | Secondary labels, quotes, tags, H5 and H6 |
| Accent | `#2f6fd6` | `#5e95ec` | Checkboxes, caret, focus ring, selection, primary buttons, switches |
| Links | `#2862c4` | `#86b0f2` | Links, internal links |
| Text on accent | `#ffffff` | `#14171c` | Text and ticks on blue fills |
| Control borders | `#85878e` | `#7a7c83` | Inputs, open checkboxes, switches when off |
| Hairlines | `#ebebee` / `#dcdce0` | `#2a2b2f` / `#38393e` | Light and medium borders |
| Green | `#2b7a4b` | `#7cc79a` | Success, tip callouts, code strings |
| Amber | `#8a5a00` | `#e3b866` | Warnings, code numbers |
| Red | `#c4372d` | `#f08a80` | Errors, deleted code |

## Fonts

- **System font** (interface, notes and headings) — not bundled.
- **System monospace font** (code) — not bundled.

A font you choose in Valley's settings still takes precedence.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on the page | — | 11.99:1 |
| Title and heading ink on the page | 16.82:1 | — |
| Secondary text on the sidebars | 5.59:1 | — |
| Tertiary text on the sidebars | 4.54:1 | — |
| Tertiary text on the page | — | 5.93:1 |
| Links on the page | 5.77:1 | 7.37:1 |
| Text on blue buttons | 4.81:1 | 5.97:1 |
| UI borders and controls on the page | 3.58:1 | 3.90:1 |

Each text pair in this table meets 4.5:1 and each border 3:1. Ratios are computed with the WCAG formula from the colours in `theme.css`.

---

## About this repository

This repository holds the Things theme for Valley: its colours, type and previews.

- `manifest.json`: the theme identity (id `things`), version, description and author.
- `theme.css`: the appearance. Shared tokens are scoped to `[data-design-theme='things']`, followed by one colour block for `[data-theme='light']` and one for `[data-theme='dark']`, then a few rules for primary buttons, panel titles, heading spacing, tables, the right sidebar's icon tab bar and the selected Settings row.
- `icon.svg`: the theme icon, a rounded box with a tick.
- `SHOWCASE.md` and `gallery/`: the Community page text and its previews in Dark and Light; `gallery/icon.svg` is the tile at the top of this page.
- `tests/showcase/shots.json`: the four preview shots and their alt texts.
- `community.json`: the licence shown in the Community listing.

The theme bundles no fonts and no icons, so it has no `config.json` or `assets/` folder: it uses the platform's system font stack and Valley's default icons.

## Installation

Download this repository (or its release ZIP), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**.

Themes are free.

## License

MIT — see [LICENSE](LICENSE).
