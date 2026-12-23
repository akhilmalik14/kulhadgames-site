# kulhadgames.com

Static site for Kulhad Games, served by GitHub Pages (custom domain in `CNAME`). No scripts, no cookies, no tracking.

- Edit pages in `src/*.html` (fragments; first lines = title + description, optional `<!-- head: … -->` for a tag only that page needs), then `python3 build.py` → `<page>/index.html` + `sitemap.xml` (`lastmod` = the day a page last changed).
- `build.py` also holds the store links in every footer and the game's schema.org data (`GAME`, on the home + game pages; JSON-LD, not a running script).
- The App Store badge (`assets/img/app-store-badge.svg`) is Apple's official artwork, unmodified, from Apple's Marketing Toolbox: only its size is set in CSS.
- The Google Play badge (`assets/img/google-play-badge.png`) is Google's official English badge, unmodified, from play.google.com/intl/en_us/badges (its own clear space included; CSS scales it so the visible badge matches Apple's height). The trademark line "Google Play and the Google Play logo are trademarks of Google LLC." sits under the badges. The Play link carries `&referrer=utm_source%3Dkulhadgames.com%26utm_medium%3Dwebsite` so Play Console counts installs from the site.
- `config/gaon-ki-daud.json`: switches, limits and dates the game reads (1.2.2 on) once per launch. Every key with its default and range: game repo, `Docs/Monetization/REMOTE_CONFIG.md`. Must stay valid JSON (`python3 -m json.tool config/gaon-ki-daud.json`); a broken file means the game's built-in values.
- Shared look: `assets/site.css` (Baloo 2 + Mukta, self-hosted subsets, SIL OFL — licences in `assets/fonts/`).
- Art comes from the game repo's `Docs/Store` (store art + screenshots, resized to JPEG).
