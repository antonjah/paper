> [!WARNING]
> This project is built and maintained completely using AI. I only have so much time to spend on projects and this is not one of them.

# Paper

| Dark | Light |
|---|---|
| ![Paper in dark mode](docs/dark.png) | ![Paper in light mode](docs/light.png) |

## Install

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=antonjah&repository=paper&category=theme)

1. Install the theme with the button above, or copy `themes/paper.yaml` to `/config/themes/`.
   Reload themes and select **Paper** in your profile.
   `configuration.yaml` needs `frontend: themes: !include_dir_merge_named themes`.
2. Add a dashboard resource of type **Stylesheet** for the font:
   `https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700&display=swap`
3. Install the Bubble Card module: copy `bubble-card/paper.yaml` to
   `/config/www/bubble/modules/` (needs Bubble Card Tools), or append it to
   `/config/www/bubble/bubble-modules.yaml`. Hard-refresh the dashboard.
