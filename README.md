# Paper Launcher

A flat, square, paper-and-ink theme for Home Assistant and Bubble Card.
Dark and light mode, one red accent, no shadows, blur or gradients.

## Install

1. Copy `themes/paper_launcher.yaml` to `/config/themes/`, reload themes and select **Paper Launcher** in your profile.
   `configuration.yaml` needs `frontend: themes: !include_dir_merge_named themes`.
2. Add a dashboard resource of type **Stylesheet** for the font:
   `https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700&display=swap`
3. Install the Bubble Card module: copy `bubble-card/paper_launcher.yaml` to
   `/config/www/bubble/modules/` (needs Bubble Card Tools), or append it to
   `/config/www/bubble/bubble-modules.yaml`. Hard-refresh the dashboard.

## Notes

- The theme variables set radius, borders and colours. The module covers what Bubble Card hard-codes: the on state, icon and sub-button borders, uppercase text and the lock state.
- `#D93829` is too light for text. Text on red uses `#B8291C`.
- HA toggles and sliders stay round; only their colours are themeable.
