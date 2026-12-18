# Astral Express Data Bank (v4.7)

A static, multi-page *Honkai: Star Rail* character archive and dossier web system built with HTML, CSS, and vanilla JavaScript.

## Features

- **Faction Directories**: Dedicated archive pages for factions including *Xianzhou Alliance*, *Herta Space Station*, *Astral Express*, *Belobog*, *Penacony*, *Amphoreus*, and more.
- **Interactive Filtering**: Filter character cards by Path and Element on faction directory pages (`xianzhou-alliance.html`).
- **Rappa-Style Dossier Layout**: Responsive two-column hero showcase, badges, combat kit overview, and build notes (`asta.html`, `arlan.html`, `jingliu.html`, `yunli.html`, etc.).
- **Theme Switching**: Toggle between **Astral Night** (dark) and **Herta Station** (light) via `data-theme` and `localStorage`.
- **Docked BGM Controls**: Persistent volume slider and playback state across navigation.

## Project Structure

- `index.html` — Main archive entry point.
- `xianzhou-alliance.html` — 21-character Xianzhou Alliance directory and filter grid.
- `*.html` — Individual character dossiers (e.g., `asta.html`, `arlan.html`, `bailu.html`, `jingliu.html`, `yunli.html`).
- `style.css` — Shared site styling.
- `tokens.css` — Design tokens for typography, spacing, radii, and dark/light themes.
- `assets/images/` — Character splash art (`Character_<Name>_Splash_Art.webp`), Path symbols, and Element icons.
- `sitemap.xml` — Static XML sitemap for search crawlers.

## Local Preview

Serve the folder over HTTP (so audio, fonts, and relative links behave normally):

```powershell
python -m http.server 8080
