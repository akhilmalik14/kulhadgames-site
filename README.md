# kulhadgames.com

Static site for Kulhad Games, served by GitHub Pages (custom domain in `CNAME`). No scripts, no cookies, no tracking.

- Edit pages in `src/*.html` (fragments; first lines = title + description, optional `<!-- head: … -->` for a tag only that page needs), then `python3 build.py` → `<page>/index.html` + `sitemap.xml`.
- The App Store badge (`assets/img/app-store-badge.svg`) is Apple's official artwork, unmodified, from Apple's Marketing Toolbox: only its size is set in CSS.
- Shared look: `assets/site.css` (Baloo 2 + Mukta, self-hosted subsets, SIL OFL — licences in `assets/fonts/`).
- Art comes from the game repo's `Docs/Store` (store art + screenshots, resized to JPEG).
