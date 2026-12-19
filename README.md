# Paper Launcher

A flat, brutalist “paper & ink” theme for Home Assistant and [Bubble Card](https://github.com/Clooos/Bubble-Card), matching the Paper Launcher Android setup. Dark mode is cream on charcoal, light mode is charcoal on cream, and the only accent is paper red. There are no shadows, blur or gradients, every corner is square, and borders are a crisp 1.5–2 px.

| File | Install to | What it does |
|---|---|---|
| [`themes/paper_launcher.yaml`](themes/paper_launcher.yaml) | `/config/themes/` | HA theme with `modes: dark` / `light`: global variables (top bar, tabs, dialogs, inputs, toggles, sliders, buttons, state colours) plus every `--bubble-*` variable |
| [`bubble-card/paper_launcher.yaml`](bubble-card/paper_launcher.yaml) | see below | Global Bubble Card module (`is_global: true`): the CSS the theme variables cannot express |

## Install

1. **Theme.** Copy the file to `/config/themes/`. `configuration.yaml` needs `frontend: themes: !include_dir_merge_named themes`. Then *Developer tools → YAML → Reload themes* and pick **Paper Launcher** in your profile. Dark/light follows the profile's Dark mode setting.
2. **Font.** *Settings → Dashboards → ⋮ → Resources → Add*, type **Stylesheet**:
   `https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700&family=Oswald:wght@400;500;600;700&display=swap`
   The stack is Barlow Condensed → Oswald → Arial Narrow → Roboto Condensed → sans-serif.
3. **Bubble module.**
   - With *Bubble Card Tools*: copy to `/config/www/bubble/modules/paper_launcher.yaml`.
   - Without it: append the file's contents to `/config/www/bubble/bubble-modules.yaml` (create it if missing).
   - Without modules at all: paste the `code:` body into a card's `styles: |`.

   Then hard-refresh the dashboard. The module is global, so no card needs editing.

## Card states

| Card | Off / calm | On / attention |
|---|---|---|
| Room / button (`Ute`, `Kontor` …) | Surface fill, 1.5 px ink border, ink icon in a square bordered box | **Inverted block**: ink fill, surface-coloured text, red icon |
| Unavailable | Dashed muted border, muted text | |
| Climate (`Pumpen`) | Ink border | **2 px red border** + red icon; bordered square fan/mode buttons; `− 22 °C +` as one ruled cell |
| Media player (`TV`) | Flat bordered rectangle, bordered square transport and volume buttons | Red icon; play/pause is the one **round, red-outlined** control |
| Lock (`Lås`) | Outlined sub-buttons, ink text | **Solid red fill, cream text** when unlocked or in error |
| Slider cards (pop-ups) | Bordered, ink text | Fill becomes a solid 4 px red rule on the bottom edge |
| Select menus | Flush rows | Selected row inverted |

Bare sensor read-outs keep their original case so units stay correct (`µg/m³`, `kWh`). Label-style sub-buttons are uppercased.

## Colours and contrast

| | Dark | Light |
|---|---|---|
| Canvas / card | `#111111` / `#111111` | `#EFECE1` / `#EFECE1` |
| Secondary surface | `#161616` | `#F5F2E8` |
| Ink / borders | `#EFECE1` | `#141414` |
| Muted | `#8E8B82` (5.5:1) | `#5C5A54` (5.8:1) |
| Accent | `#D93829` | `#D93829` |

`#D93829` is 3.9–4.1:1 on both canvases, which is fine for borders, icons and fills but not for small text. Two adjusted reds are used where text sits on or in red:
- `#B8291C` is the **fill red** under cream text (5.27:1). It's used for the unlocked sub-button, switch track, primary buttons and `--red-color`.
- Red **text** is `#E8473A` in dark mode (4.85:1) and `#B8291C` in light mode (5.27:1).

HA's tonal tokens come from three palette scales (`--ha-color-primary|red|neutral-05…95`), which the theme redefines. Every derived text-on-fill pair, including hover states, is at least 4.5:1.

## Geometry: variables vs CSS

**Theme variables (no CSS needed)** cover the container and its surfaces:
- `--bubble-border-radius` is the master radius and the fallback for every other Bubble radius. The more specific `--bubble-icon-border-radius`, `--bubble-sub-button-border-radius`, `--bubble-media-player-*-border-radius`, `--bubble-select-*-border-radius` and `--bubble-pop-up-border-radius` are also set to `0px`.
- `--bubble-border` and `--bubble-pop-up-border` draw the card and pop-up borders. `--bubble-box-shadow` and `--bubble-backdrop-filter` are off.
- Fills and accents: `--bubble-main-background-color`, `--bubble-secondary-background-color`, `--bubble-sub-button-background-color`, `--bubble-accent-color`, `--bubble-light-color` (flattens lamp colours to ink), `--bubble-climate-background-color` (removes the orange fill), `--bubble-state-climate-*-color`.

**The module is needed** because Bubble sets or hard-codes these, with no variable to change them:
- The ON fill is written inline at 70 % opacity in the lamp's own colour, and icon colours are inline.
- The icon box, sub-buttons, media buttons and temperature control have a radius variable but **no border variable**.
- There is no text-transform, tabular-numerals or state-dependent styling variable. Locked vs unlocked is detected from the inline `--red-color` Bubble sets for the error state, so it works for any lock with no per-entity templates.
- The slider fill, the round play button, the gradient edge-fade masks, and the pop-up handle and dropdown selection are all fixed in Bubble's CSS.

Use a per-card `styles:` only for one-offs, for example `.bubble-name { font-size: 22px; }`. No `card-mod` is used anywhere.

## Known limits (HA hard-codes these)

- Toggle and slider **shapes** are round in HA's own components. Only their colours, and the slider track thickness, are themeable.
- The more-info brightness slider is drawn in the lamp's real colour.
- Uppercase on HA chrome (dialog titles and so on) needs `card-mod`; only Bubble text is uppercased.
- The dropdown panel border and the slider tooltip's shadow live in nested shadow roots that nothing outside can style.
- Weather icons and success/warning alerts keep their semantic colours.
