# Things

Things is a Valley theme: a quiet paper-white workspace with neutral greys, one calm blue and almost no borders, in Light and Dark.

## Decisions

- Neutral greys, never blue-tinted (18 Dec): Light pane `#ffffff`, chrome `#f5f5f7`, ink `#1d1d1f`; Dark pane `#1f2023`, chrome `#18191b`, ink `#f2f2f4`. Headings use the ink colour, not the accent.
- One calm blue (`#2f6fd6` Light, `#5e95ec` Dark) only for checkboxes, links, caret, focus ring, selection, primary buttons and switches. Dark fills carry dark ink (`#14171c`), since white on the Dark blue is only 3:1.
- Selected and active states are a soft grey chip (`--things-chip`), never a solid blue fill: file tree, Icon Rail, inspector tabs and the Settings selected row (both `.settings-nav-item.active` and its `.settings-nav-parent-row:has(...)`).
- Small corners (18 Dec): radius 4 / 6 / 8 px; tab corners 6 / 4 / 4; inline code 3 px; switches stay round.
- The Icon Rail is separated from the sidebar by tone, never a line (18 Dec): `--things-rail` is a step deeper than the sidebar (Light `#eaeaed` on `#f5f5f7`, Dark `#111214` on `#18191b`); its active item is a raised chip (`--things-rail-active`: white in Light, `#2b2c30` in Dark). The top bar above it keeps the chrome tone.
- Few borders (18 Dec): tone separates the panes, so sidebar, inspector, rail and status bar borders are transparent; no tab outline; no decorative shadows or gradients on tabs, rail, status bar or menus. Menus and modals keep a faint hairline and a soft shadow. Tables use horizontal rules only (theme rules match the app's table selector specificity without `:where`).
- No accent edge bars: no stripe on the active tab, rail or panel headers, no coloured left border on quotes or callouts. Quotes and callouts are tinted grey blocks.
- The tab-strip rule runs on under the right sidebar's icon tab bar (`.tab-bar.tab-bar-icon-only`).
- Tooltips follow the theme: a graphite chip in both modes via the `--tooltip-*` tokens.
- Fonts: the platform system font stack; nothing is bundled.
- Every Light and Dark text pair stays at least 4.5:1 and every control border at least 3:1; recheck both modes after any colour change.
- Nothing copyrighted enters the repository: CSS is written from scratch in Valley tokens, no code, artwork or wording is copied from another app or theme, and public files name no other application.
