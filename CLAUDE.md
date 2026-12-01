# rimerlondon.com

Personal website for Rimer London. Public repo: https://github.com/rimerrimer/rimerlondon.com (branch `main`). Live at https://rimerlondon.com (`CNAME`).

## Structure

- Static site, no build step, no package manager. Edit the HTML/CSS directly.
- `index.html`: main site.
- `portfolio/index.html`: portfolio page. Videos live in `portfolio/videos/`, metadata in `portfolio/videos.json`. `portfolio/generate.php` is a small PHP script (not yet documented here).
- `au/`: subfolder in the repo root (not yet documented here).
- `rimerlondon_logo.svg`, `RLbg.jpg`, `favicon.ico`: assets at the root.

## Gotchas

- Dark/light toggle icon (`#darkIcon` in `portfolio/index.html`): sun and moon are outlined SVGs drawn with `stroke`. The rule `.dark-toggle svg { fill: none; }` must stay `none`. If it's set back to `currentColor`, both icons fill solid.
- Do not commit anything that is not meant to be public. The repo is public.
