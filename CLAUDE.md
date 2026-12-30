# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**noth.ch** is a static multilingual personal portfolio website for Philippe Noth. Pure HTML + CSS — no build step, no JavaScript framework, no package manager. JavaScript is limited to the inline light/dark theme toggle in each page and the Google Analytics `gtag` snippet (all pages except `404.html`). `site/js/script.js` is an empty placeholder.

## Project Layout

The project follows [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md). Read it before adding, moving or deleting files. In short:

- `site/`: the website itself. Only the **contents** of this folder are uploaded to the server (at the domain root). All paths below are inside `site/` unless stated otherwise.
- `assets/`: source material supplied by Philippe (originals, raw photos, GPS tracks…). Never published, neither on the server nor on GitHub (it is in `.gitignore`). Never modify or rename files there.
- `archive/`: things kept for reference only. The project must work without it. `archive/LISEZ-MOI.txt` describes its contents.
- `docs/`: README screenshots and wireframes (published on GitHub, not on the server).
- No `versions/` folder: versions are git tags and GitHub releases (see [VERSIONING.md](VERSIONING.md) and [CHANGELOG.md](CHANGELOG.md)).

## Development

No build pipeline. Open `site/index.html` directly in a browser or serve `site/` with any static file server:

```powershell
# Serve locally with Python
python -m http.server 8080 --directory site

# Or with Node (if installed)
npx serve site
```

No linting, no test suite. Validate HTML at validator.w3.org if needed.

## Architecture

### Multilingual Structure

All content is duplicated across four language folders:

```
site/en/   site/fr/   site/de/   site/it/
  index.html
  translation_languages.html
  travel_photography.html
  hiking_nature.html
  ai_it_mathematics.html
```

Language routing is handled by `.htaccess` via Apache `Accept-Language` detection (302 redirects from `/` to `/en/`, `/fr/`, `/de/` or `/it/`). The same file sends `http://` and `www.` requests to `https://noth.ch` (301 redirects). `site/index.html` is a standalone copy of the English homepage, served when the redirect doesn't apply (e.g. local servers, which ignore `.htaccess`). The real entry points are in `en/`, `fr/`, `de/`, `it/`. Keep `site/index.html` in sync with `site/en/index.html`.

When editing content, changes must be propagated to all four language folders manually.

### Favicon

The favicon lives at `site/images/favicon.svg` — an "n." monogram on a `#0E0E10` rounded rectangle, with the period in `--ember` (`#C8A06B`) echoing the `noth.ch` title motif.

### Single Stylesheet

All styling lives in [site/css/style.css](site/css/style.css). No CSS framework. Structure:
1. Reset + base
2. CSS custom properties (design tokens)
3. SVG film grain overlay (mix-blend-mode: screen)
4. Layout components: `.site-header`, `.intro`, `.interests`, `.card`, `.site-footer`
5. Detail page components: `.detail-nav`, `.detail-nav-bottom`, `.detail-content`, `.detail-img-row`, `.book-card`
6. Entrance animations (`card-in`, `fade-up` keyframes) with `prefers-reduced-motion` guard
7. Four media query breakpoints: 640px, 768px, 1024px, 1280px

### Design Tokens

> **Full design system:** [design-system.md](design-system.md) covers colour (dark + light themes), typography, spacing, imagery, motion and a checklist for new components. Read it before any visual or CSS change, or before adding a new component.

```css
--ink:   #0E0E10  /* charcoal background */
--bone:  #E8E4DC  /* primary text */
--dust:  #9A968D  /* muted/secondary text */
--ember: #C8A06B  /* brass accent (links, hover states) */
```

Typography: Cormorant Garamond (display), Inter (body), JetBrains Mono (labels) — all from Google Fonts CDN.

Muted text uses `var(--dust)` throughout — do not use raw `rgba(232,228,220,0.7)`.

### Card & Detail Page Patterns

Index pages use a 4-card CSS Grid with subgrid for aligned footers. Each `.card` contains `.card-body` (title link), `.card-frame` (image + number overlay 01–04), `.card-footer` (company + social icons). Card 04 (AI/IT) has an empty `.card-footer` — this is intentional.

Detail pages follow a consistent layout: `.detail-nav` (top back link) → `.intro` → `.detail-content` sections → `.detail-nav.detail-nav-bottom` (bottom back link) → footer. The bottom nav uses the same `.detail-nav` styles plus `.detail-nav-bottom` for top padding.

Gallery rows use `.detail-img-row` (2-column, grayscale by default). Tags use `.detail-tags` / `.detail-tag` chips.

Social icon tooltips are pure CSS via `::after` pseudo-elements using `data-tooltip` attributes. They only exist inside `@media (hover: hover) and (min-width: 1024px)`: on narrower layouts the icons sit against the page edge, and a tooltip there, even invisible, makes the page wider than the screen.

### HTML Conventions

- Internal links are **relative** (`../fr/index.html`, `css/style.css`), so the site also works from disk or in a subfolder. Only exception: `404.html` keeps root-relative links (`/css/style.css`), because the server shows it at any depth (e.g. for `/fr/missing`).

- `<body id="top">` on every language page (`en/`, `fr/`, `de/`, `it/`) — required for the footer `↑` scroll anchor (`href="#top"`). `site/index.html` and `404.html` have no `↑` link and no `id="top"`.
- Footer: `noth<span class="ember">.</span>ch vX.Y.Z, YYYY` on all 22 pages, `site/index.html` and `404.html` included. The ember dot is part of the brand. The version is the latest one in `CHANGELOG.md`: update it on every page with each new version.
- All language pages and `site/index.html` (`og:url` = `https://noth.ch/`) include Open Graph meta tags (`og:title`, `og:description`, `og:type`, `og:url`). `404.html` doesn't.
- Every language page has a `<link rel="canonical">` with the same address as its `og:url` (`https://noth.ch/fr/` for a home page, `https://noth.ch/fr/<page>.html` otherwise), followed by five `<link rel="alternate" hreflang>`: `en`, `fr`, `de`, `it` and `x-default` (`https://noth.ch/` for home pages, the English page otherwise). `site/index.html` only has a canonical, to `https://noth.ch/en/`. `404.html` has neither. A new page needs these links in all four languages.
- `<title>` and `og:title` are identical. Home pages: `Philippe Noth · <the four interests> · noth.ch`. Detail pages: `<card title> · noth.ch`.
- Language-specific back-link text: EN "← All interests" · FR "← Tous les intérêts" · DE "← Alle Interessen" · IT "← Tutti gli interessi".

### Images

Content images are referenced via CSS background-image classes (`.img-translation`, `.img-travel`, `.img-hiking`, `.img-ai`) and `<img>` tags. Image files live in `site/images/`: reduced, web-ready copies with personal data (EXIF/GPS) removed. Originals belong in `assets/`. Card images can be swapped in those CSS classes (local file or URL) without touching HTML.
