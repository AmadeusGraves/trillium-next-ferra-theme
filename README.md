# ferrav2

![ferrav2, the dark theme](capture.png)

![ferrav2-light, the light variant](capture-light.png)

*Illustrations drawn with the colors and fonts of the theme, not screenshots of TriliumNext.*

A dark theme, with an optional light variant, for [TriliumNext](https://github.com/TriliumNext/Trilium) built on the [Ferra](https://github.com/casperstorm/ferra) palette.

Ferra is a warm palette of earthy browns and greens, with blush, coral, and rose as accents. This theme maps those colors onto the built-in Next dark theme: backgrounds, text, selection, links, editors, boards, and the note map. Mixes and translucent states are derived from the official colors. The stylesheet does not introduce hues of its own.

It targets the current TriliumNext interface (`#appThemeBase=next-dark`), not the legacy theme.

Two files:

- [`ferrav2.css`](ferrav2.css): the dark theme. Everything lives here.
- [`ferrav2-light.css`](ferrav2-light.css): the light variant. It imports `ferrav2.css` and redefines only the palette and the few values that are not variables. See [Light variant](#light-variant).

## Palette

Official names and values, from the [Ferra README](https://github.com/casperstorm/ferra#palette) and the Alacritty port.

| Name | Hex | Use in this theme |
| --- | --- | --- |
| Night | <img src="assets/palette/2b292d.svg" width="16" height="16" alt=""> `#2b292d` | Window and editor background |
| Ash | <img src="assets/palette/383539.svg" width="16" height="16" alt=""> `#383539` | Panels, cards, inputs, menus |
| Umber | <img src="assets/palette/4d424b.svg" width="16" height="16" alt=""> `#4d424b` | Borders, separators, badges |
| Bark | <img src="assets/palette/6f5d63.svg" width="16" height="16" alt=""> `#6f5d63` | Slider and switch tracks, pressed state, decorative lines. Never text |
| Mist | <img src="assets/palette/d1d1e0.svg" width="16" height="16" alt=""> `#d1d1e0` | Kept on the palette. Interface text uses blush |
| Sage | <img src="assets/palette/b1b695.svg" width="16" height="16" alt=""> `#b1b695` | Success, tips, done tasks |
| Blush | <img src="assets/palette/fecdb2.svg" width="16" height="16" alt=""> `#fecdb2` | Text and caret |
| Coral | <img src="assets/palette/ffa07a.svg" width="16" height="16" alt=""> `#ffa07a` | Code and search syntax |
| Rose | <img src="assets/palette/f6b6c9.svg" width="16" height="16" alt=""> `#f6b6c9` | Keywords and secondary accents |
| Ember | <img src="assets/palette/e06b75.svg" width="16" height="16" alt=""> `#e06b75` | Error accents and code tokens. Error text uses the lighter mix below |
| Honey | <img src="assets/palette/f5d76e.svg" width="16" height="16" alt=""> `#f5d76e` | Warnings and search highlights |

A few values come from the official terminal ports and are used the same way:

| Name | Hex | Source |
| --- | --- | --- |
| Black | <img src="assets/palette/1f1e20.svg" width="16" height="16" alt=""> `#1f1e20` | Alacritty normal black. Code blocks and shadows |
| Red (dim) | <img src="assets/palette/c05862.svg" width="16" height="16" alt=""> `#c05862` | Alacritty normal red |
| Sage (dim) | <img src="assets/palette/9f9f7c.svg" width="16" height="16" alt=""> `#9f9f7c` | Alacritty bright green |

Muted text, placeholders, field borders, error text, and hover are precomputed mixes, because the note-map canvas does not understand `color-mix()`:

| Token | Hex | Mix |
| --- | --- | --- |
| Muted | <img src="assets/palette/d2ab96.svg" width="16" height="16" alt=""> `#d2ab96` | Blush 79% over night. Secondary text, focus rings, bar of the selected note |
| Faint | <img src="assets/palette/ba9987.svg" width="16" height="16" alt=""> `#ba9987` | Blush 68% over night. Placeholders, code comments, line numbers |
| Accent | <img src="assets/palette/d98b6c.svg" width="16" height="16" alt=""> `#d98b6c` | Coral 82% over night. Links, menu icons |
| Selected | <img src="assets/palette/5c504f.svg" width="16" height="16" alt=""> `#5c504f` | Ash 82% with blush 18%. Selected and active items |
| Line | <img src="assets/palette/947b70.svg" width="16" height="16" alt=""> `#947b70` | Blush 50% over night. Field borders |
| Error | <img src="assets/palette/e78182.svg" width="16" height="16" alt=""> `#e78182` | Ember 78% with blush. Error text |
| Hover | <img src="assets/palette/484143.svg" width="16" height="16" alt=""> `#484143` | Ash 92% with blush 8% |

Text reaches a WCAG contrast of at least 4.5:1 on the page, panels, and code blocks; field borders and focus rings reach 3:1. Disabled controls are dimmer on purpose.

## Light variant

Ferra has no official light palette, so the light variant is built from the Ferra colors only, with no white. The paper is blush itself; surfaces are blush mixed with bark; text is night; accents are the Ferra colors mixed with night until they read on the paper. Every rule in `ferrav2.css` uses the palette by role, so redefining the variables turns the whole theme light.

| Role | Dark | Light |
| --- | --- | --- |
| Paper | Night <img src="assets/palette/2b292d.svg" width="16" height="16" alt=""> `#2b292d` | Blush <img src="assets/palette/fecdb2.svg" width="16" height="16" alt=""> `#fecdb2` |
| Surfaces | Ash <img src="assets/palette/383539.svg" width="16" height="16" alt=""> `#383539` | <img src="assets/palette/f0c2aa.svg" width="16" height="16" alt=""> `#f0c2aa` (blush 90% + bark) |
| Code blocks | Black <img src="assets/palette/1f1e20.svg" width="16" height="16" alt=""> `#1f1e20` | <img src="assets/palette/e9bca6.svg" width="16" height="16" alt=""> `#e9bca6` (blush 85% + bark) |
| Hover | <img src="assets/palette/484143.svg" width="16" height="16" alt=""> `#484143` | <img src="assets/palette/e1b7a2.svg" width="16" height="16" alt=""> `#e1b7a2` (blush 80% + bark) |
| Borders | Umber <img src="assets/palette/4d424b.svg" width="16" height="16" alt=""> `#4d424b` | <img src="assets/palette/d6ae9c.svg" width="16" height="16" alt=""> `#d6ae9c` (blush 72% + bark) |
| Selection | <img src="assets/palette/5c504f.svg" width="16" height="16" alt=""> `#5c504f` | <img src="assets/palette/d6ae9c.svg" width="16" height="16" alt=""> `#d6ae9c` (blush 72% + bark) |
| Text | Blush <img src="assets/palette/fecdb2.svg" width="16" height="16" alt=""> `#fecdb2` | Night <img src="assets/palette/2b292d.svg" width="16" height="16" alt=""> `#2b292d` |
| Secondary text | <img src="assets/palette/d2ab96.svg" width="16" height="16" alt=""> `#d2ab96` | Umber <img src="assets/palette/4d424b.svg" width="16" height="16" alt=""> `#4d424b` |
| Links, accent | <img src="assets/palette/d98b6c.svg" width="16" height="16" alt=""> `#d98b6c` | <img src="assets/palette/684c43.svg" width="16" height="16" alt=""> `#684c43` (coral 29% + night) |
| Focus ring, bar of the selected note | <img src="assets/palette/d2ab96.svg" width="16" height="16" alt=""> `#d2ab96` | <img src="assets/palette/684c43.svg" width="16" height="16" alt=""> `#684c43` (coral 29% + night) |
| Placeholders, comments | <img src="assets/palette/ba9987.svg" width="16" height="16" alt=""> `#ba9987` | <img src="assets/palette/5d4f54.svg" width="16" height="16" alt=""> `#5d4f54` (bark 73% + night) |
| Field borders | <img src="assets/palette/947b70.svg" width="16" height="16" alt=""> `#947b70` | <img src="assets/palette/826c6d.svg" width="16" height="16" alt=""> `#826c6d` (bark 87% + blush) |
| Error text | <img src="assets/palette/e78182.svg" width="16" height="16" alt=""> `#e78182` | <img src="assets/palette/75444b.svg" width="16" height="16" alt=""> `#75444b` (ember 41% + night) |

Trilium disables its own light/dark switch for custom themes, and its automatic mode only follows the operating system. That is why the light variant is a second theme you pick in **Options → Appearance**, instead of a mode of the first one. In a light theme Trilium also stops inverting PDF pages in handwriting notes.

## What it covers

- **Chrome.** Note tree, launch bar, tabs, menus, modals, toasts, quick search, scrollbars, buttons, inputs, and the native title bar. Menus and tooltips are opaque, so the desktop does not show through them.
- **Text notes.** Headings, quotes, tables, highlights, find-in-note, and highlight.js tokens, all in the Ferra palette.
- **Code notes.** CodeMirror 6 gutters, active line, caret, and selection. Syntax colors are not part of the theme: they come from the code-note color scheme chosen in Trilium (VS Code by default).
- **Boards.** Columns and cards use Ferra surfaces. A note color is mixed into those surfaces so a column stays recognizable and the rest of the palette holds.
- **Spreadsheets.** Univer menus, dropdowns, tooltips, dialogs, buttons, and the zoom slider use the Ferra surfaces. An SVG filter repaints the grid itself: headers, lines, scrollbars, text, and the cell selection follow the theme, and the colors you give to cells stay as they are. Only the display changes, not the saved note. Row and column headers keep Univer's own font.
- **Elsewhere.** Calendar, admonitions, search-syntax coloring, logs, database space usage, note badges, switches, and the dark Excalidraw canvas.
- **Note map.** Relation lines, anchors, and node fills are set with plain hex, which is what the canvas reader accepts.

Note color (`.with-hue`) is cleared in quick-edit dialogs, calendars, tooltips, and embedded panels, so those surfaces stay on the Ferra backgrounds. On a Kanban board the chosen hue is mixed in at a low ratio.

## Requirements

- TriliumNext, with the Next theme available. The stylesheet overrides Next variables under `#trilium-app` and `:root:root`, because `theme-next-dark.css` is loaded after a custom theme and would otherwise win on equal specificity.
- Optional fonts. The interface asks for **ShureTechMono Nerd Font**. Code, headings, the note title, and bold text ask for **FiraCode Nerd Font**, then **Fira Code**, because ShureTechMono has a single weight. If neither is installed, the UI falls back to the system monospace font.

## Install

1. In the note tree, create a code note and set its language to CSS. A dedicated parent note for themes keeps them easy to find. See [Creating a custom theme](https://docs.triliumnotes.org/user-guide/theme-development/creating-custom-theme).
2. Paste the contents of [`ferrav2.css`](ferrav2.css) into that note.
3. Add these labels (the owned-attributes button in the status bar):

   ```
   #appTheme=ferrav2
   #appThemeBase=next-dark
   ```

   `appTheme` is the name shown in the theme list. `appThemeBase=next-dark` pins the base to Next dark. Without it, Trilium builds the theme on the legacy light theme. Accepted bases are `next`, `next-light`, and `next-dark`. See [Customize the Next theme](https://docs.triliumnotes.org/user-guide/theme-development/customize-next-theme).

4. Refresh with `Ctrl+Shift+R`, open **Options → Appearance**, and select **ferrav2**.
5. Quit Trilium and open it again. The theme CSS is cached, and the native title bar color is read when the window opens, so a hot refresh does not update it. The title bar is set in hex on `body` for that reason (`#383539` background, `#fecdb2` foreground).

### Light variant (optional)

1. Install `ferrav2` first, as above, and note its note ID (**Note info**, or the last part of the `#root/…` URL).
2. Create a second CSS code note and paste [`ferrav2-light.css`](ferrav2-light.css) into it.
3. Replace `FERRAV2_NOTE_ID` in its `@import` line with that ID.
4. Add these labels:

   ```
   #appTheme=ferrav2-light
   #appThemeBase=next-light
   ```

5. Select **ferrav2-light** in **Options → Appearance**, then quit Trilium and open it again.

To change the theme, edit only `ferrav2.css`. The light note picks the change up through the import.

## Editing the theme

The first block of `ferrav2.css` is a protocol (P1–P10): the file map, the palette rules, the role of each color, the states every control needs, how to override Trilium and third-party styles, and the light-variant rules. Read it before changing the theme, whether you are a person or an AI.

## Credits

Color names and values belong to [Casper Storm’s Ferra](https://github.com/casperstorm/ferra), inspired by [Kanagawa](https://github.com/rebelot/kanagawa.nvim) and [Gruvbox](https://github.com/morhetz/gruvbox). This repository is an independent TriliumNext port and is not affiliated with that project.

Theme hooks follow the [TriliumNext theme guide](https://docs.triliumnotes.org/user-guide/theme-development/).

## License

This is released under the Apache 2.0
