# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**noth.ch** is a static multilingual personal portfolio website for Philippe Noth. Pure HTML + CSS — no build step, no JavaScript framework, no package manager. JavaScript is limited to the inline light/dark theme toggle in each page, the Google Analytics loader (all pages except `404.html`) the analytics switch on the four privacy pages, and one line on the home pages that writes the current year. There is no script file.

## Project Layout

The project follows [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md). Read it before adding, moving or deleting files. In short:

- `site/`: the website itself. Only the **contents** of this folder are uploaded to the server (at the domain root). All paths below are inside `site/` unless stated otherwise.
- `assets/`: source material. `assets/input/` holds what Philippe supplies (originals, raw photos, GPS tracks…): never modify, rename or add files there. `assets/generated/` holds full-size originals made by an image tool, each listed in `assets/generated/SOURCES.md`. Never published, neither on the server nor on GitHub (it is in `.gitignore`).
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
  privacy.html
```

Language routing is handled by `.htaccess` via Apache `Accept-Language` detection (302 redirects from `/` to `/en/`, `/fr/`, `/de/` or `/it/`). The same file sends `http://` and `www.` requests to `https://noth.ch` (301 redirects), sets the browser cache (pages and stylesheet checked at every visit, images kept a month) and adds a few security headers. `site/index.html` is a standalone copy of the English homepage, served when the redirect doesn't apply (e.g. local servers, which ignore `.htaccess`). The real entry points are in `en/`, `fr/`, `de/`, `it/`. Keep `site/index.html` in sync with `site/en/index.html`: it is the same page moved up one folder, and nothing else may differ. Its addresses lose `../` or gain `en/` (`css/style.css`, `images/…`, `en/translation_languages.html`, brand link to `en/index.html`), its `og:url` is `https://noth.ch/`, and it has no `hreflang` links (only the canonical link to the English home).

When editing content, changes must be propagated to all four language folders manually.

### Favicon

The favicon lives at `site/images/favicon.svg` — an "n." monogram on a `#0E0E10` rounded rectangle, with the period in `--ember` (`#C8A06B`) echoing the `noth.ch` title motif. `site/favicon.ico` and `site/apple-touch-icon.png` are raster copies of the same drawing, for programs that don't read SVG; every page links the Apple icon.

An SVG file is XML, and XML forbids `--` inside a comment: one such comment made every browser reject the favicon until v1.3.3. So never write a CSS variable name like `--ink` in an SVG comment, and after any change to the file check that it opens on its own in a browser. Pages link it as `favicon.svg?v=2`: browsers keep images for a month, so raise that number in the 26 pages whenever the file changes.

### Single Stylesheet

All styling lives in [site/css/style.css](site/css/style.css). No CSS framework. Structure:
0. `@font-face` rules for the fonts in `site/fonts/`
1. Reset + base
2. CSS custom properties (design tokens)
3. SVG film grain overlay (mix-blend-mode: screen)
4. Layout components: `.site-header`, `.intro`, `.interests`, `.card`, `.site-footer`
5. Detail page components: `.detail-nav`, `.detail-nav-bottom`, `.detail-content`, `.detail-img-row`, `.book-card`
6. Entrance animations (`card-in`, `fade-up` keyframes)
7. Four media query breakpoints: 640px, 768px, 1024px, 1280px
8. Light theme overrides
9. The `prefers-reduced-motion` block, last so that it wins: every new animation or moving transition gets a line there

### Design Tokens

> **Full design system:** [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) covers colour (dark + light themes), typography, spacing, imagery, motion and a checklist for new components. Read it before any visual or CSS change, or before adding a new component.

```css
--ink:   #0E0E10  /* charcoal background */
--bone:  #E8E4DC  /* primary text */
--dust:  #9A968D  /* muted/secondary text */
--ember: #C8A06B  /* brass accent (links, hover states) */
```

Typography: Cormorant Garamond (display), Inter (body), JetBrains Mono (labels). The site serves them itself from `site/fonts/` (four `.woff2` files, Latin characters only, with their OFL licences next to them); nothing is loaded from Google Fonts. The `@font-face` rules declare only the weights the stylesheet uses (Cormorant 300 and italic 400, Inter 300 to 500, JetBrains Mono 400 to 700): a weight that is used but not declared gets faked by the browser.

Muted text uses `var(--dust)` throughout — do not use raw `rgba(232,228,220,0.7)`.

### Card & Detail Page Patterns

Index pages use a 4-card CSS Grid with subgrid for aligned footers. Each `.card` contains `.card-body` (title link), `.card-frame` (image + number overlay 01–04), `.card-footer` (company + social icons). Card 04 (AI/IT) has an empty `.card-footer` — this is intentional.

Detail pages follow a consistent layout: `.detail-nav` (top back link) → `.intro` → `.detail-content` sections → `.detail-nav.detail-nav-bottom` (bottom back link) → footer. The bottom nav uses the same `.detail-nav` styles plus `.detail-nav-bottom` for top padding. Both are plain `<div>`s. Section headings are `<h2>`, book titles `<h3>`.

Gallery rows use `.detail-img-row` (2-column, grayscale by default). Tags use `.detail-tags` / `.detail-tag` chips.

Social icon tooltips are pure CSS via `::after` pseudo-elements using `data-tooltip` attributes. They only exist inside `@media (hover: hover) and (min-width: 1024px)`: on narrower layouts the icons sit against the page edge, and a tooltip there, even invisible, makes the page wider than the screen.

### HTML Conventions

- Internal links are **relative** (`../fr/index.html`, `css/style.css`), so the site also works from disk or in a subfolder. Only exception: `404.html` keeps root-relative links (`/css/style.css`), because the server shows it at any depth (e.g. for `/fr/missing`).

- `<body id="top">` on every language page (`en/`, `fr/`, `de/`, `it/`) — required for the footer `↑` scroll anchor (`href="#top"`). `site/index.html` has both as well, being a copy of the English home; `404.html` has neither.
- Footer: `noth<span class="ember">.</span>ch vX.Y.Z, YYYY` on all 26 pages, `site/index.html` and `404.html` included. The ember dot is part of the brand. The version is the latest one in `CHANGELOG.md`: update it on every page with each new version. The footer also links to the privacy page of the page's language (`site/index.html` and `404.html` link to the English one).
- All language pages and `site/index.html` (`og:url` = `https://noth.ch/`) include Open Graph meta tags (`og:title`, `og:description`, `og:type`, `og:url`, `og:image` with its width and height) and `twitter:card`. `404.html` doesn't. The image is the same everywhere: `https://noth.ch/images/og-image.jpg`.
- Every language page has a `<link rel="canonical">` with the same address as its `og:url` (`https://noth.ch/fr/` for a home page, `https://noth.ch/fr/<page>.html` otherwise), followed by five `<link rel="alternate" hreflang>`: `en`, `fr`, `de`, `it` and `x-default` (`https://noth.ch/` for home pages, the English page otherwise). `site/index.html` only has a canonical, to `https://noth.ch/en/`. `404.html` has neither. A new page needs these links in all four languages.
- On the home pages the year of the surtitle sits in `<span id="year">`, and a one-line script before the theme script replaces it with the current year. The year written in the HTML is what a visitor without JavaScript sees: update it with the first version of a new year.
- `<title>` and `og:title` are identical. Home pages: `Philippe Noth · <the four interests> · noth.ch`. Detail pages: `<card title> · noth.ch`.
- For screen readers and keyboards: everything between header and footer sits in one `<main>`; the language switch is the only `<nav>` and has a translated `aria-label`; each language link has `lang`, `hreflang` and a `title` with the language's own name, and the active one `aria-current="true"`; the theme button has a translated `aria-label` and an `aria-pressed` that the script keeps up to date. Headings never skip a level (`h1`, then `h2`, then `h3`). `aria-label` is only for controls that show no text (the icons): a control that shows text keeps that text as its name, or voice control stops working (WCAG 2.5.3). A link inside a sentence is wrapped in `<strong>`: its colour is the text's and its underline only appears on hover, so the bold is what shows that it is a link. On home pages the picture link of a card repeats its title link, so it has `tabindex="-1"` and `aria-hidden="true"`.
- Home pages and `site/index.html` carry a `Person` block in JSON-LD at the end of `<head>`. Its description is the page's meta description: change both together.
- `site/sitemap.xml` lists the 24 language pages and `site/robots.txt` points to it. A new page goes into the sitemap, once per language.
- Language-specific back-link text: EN "← All interests" · FR "← Tous les intérêts" · DE "← Alle Interessen" · IT "← Tutti gli interessi".

### Privacy page and analytics

`privacy.html` in each language folder says what the site collects: Google Analytics, the host's server logs, and the two settings kept in the browser (`theme` and `analytics` in `localStorage`). It must stay true. When a service that receives visitor data is added, changed or removed (analytics, fonts, embedded content, forms, a new host), update the four pages and their "last updated" line in the same version.

Google Analytics is loaded by a small inline script in `<head>`, which does nothing when `localStorage` has `analytics` set to `off`. The button on the privacy page sets and clears that value and deletes the `_ga` cookies. Keep the loader identical on every page.

### Images

Content images are referenced via CSS background-image classes (`.img-translation`, `.img-travel`, `.img-hiking`, `.img-ai`) and `<img>` tags. Image files live in `site/images/`: reduced, web-ready copies with personal data (EXIF/GPS) removed, in WebP with no JPEG fallback. The one JPEG is `og-image.jpg`, because sharing previews need that format; its source is `docs/og-image/og-image.html`. `<img>` tags have `width` and `height`, and `loading="lazy"` when they are further down the page. Browsers keep images for a month: to replace one, give the new file a new name. Originals belong in `assets/`. Card images can be swapped in those CSS classes (local file or URL) without touching HTML.
