# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **Vinoculus.ai** static website, hosted on GitHub Pages. It's a single-page landing/teaser site with bilingual support (English and Thai).

## Development

No build process required. This is a static site with:
- `index.html` - Main HTML page
- `style.css` - All styling
- `images/` - Logo assets (vinologo_red.png, vinologo_white.png)

To preview locally, open `index.html` in a browser or use a local server:
```bash
python -m http.server 8000
# or
npx serve .
```

## Architecture

**Single-page static site** with client-side language switching:
- Content for both languages exists in the DOM (`.content-en`, `.content-th`)
- `switchLanguage()` function toggles visibility and updates `lang` attribute
- No JavaScript framework or build tools

**Design system:**
- Primary color: `#800020` (burgundy)
- Fonts: JetBrains Mono (body), Lora (headings), Inter (navigation)
- Frosted glass UI effects via `backdrop-filter: blur()`

## Deployment

Push to `main` branch deploys automatically via GitHub Pages.
