# noth.ch

Personal portfolio site for [Philippe Noth](https://noth.ch) — freelance translator, hiker, photographer, and math enthusiast from Valais, Switzerland.

Static, multilingual (EN / FR / DE / IT), no framework, no build step. Pure HTML and CSS, plus a few lines of inline vanilla JavaScript for the light/dark theme toggle, the Google Analytics loader and the analytics switch of the privacy page. Fonts are served by the site itself.

## Screenshots

<p align="center">
  <img src="docs/screenshots/desktop-home.png" alt="Desktop view of the homepage" width="90%">
</p>

<p align="center">
  <img src="docs/screenshots/mobile-home.png" alt="Mobile view of the homepage" width="32%">
  &nbsp;&nbsp;
  <img src="docs/screenshots/inner-translation.png" alt="Translation & Languages inner page" width="60%">
</p>

## Design

Dark, refined, restrained. Charcoal `#0E0E10` background with a subtle warm glow at the top of the page. Cormorant Garamond serif for the display name and card titles (its italic ampersands are the visual signature), Inter for body, JetBrains Mono for small uppercase labels. A muted brass accent (`#C8A06B`) for the period in `noth.ch`, italic `&` separators, hover states and focus outlines. A warm, light theme (`#F4F1EB`) is available via the toggle in the header.

The full design system (tokens for both themes, type scale, spacing, imagery, motion, and a checklist for new components) is documented in [design-system.md](design-system.md).

## Layout

- The page is a vertical flex column, and the footer is pushed down with `margin-top: auto`.
- The header is a single flex row: the brand on the left (portrait avatar + "Philippe Noth · Valais · Switzerland" in monospace), then the theme toggle and the language switch on the right. In the switch, the current language is set large and the other three are stacked small beside it.
- The card grid uses **CSS Grid**: 1 column on mobile, 2 from 640 px, 4 from 1024 px.
- Each card spans three grid rows with `grid-template-rows: subgrid`, so titles, images and footers (company name + social icons) line up across all four cards even when titles have different lengths.
- The footer row is stacked vertically on mobile and becomes a horizontal row from 640 px.

## Structure

The project follows [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md): the website lives in `site/`, and only that folder goes on the server.

```
/
├── site/                   # The website: its contents are what gets uploaded
│   ├── index.html          # English homepage (fallback when the .htaccess redirect doesn't apply)
│   ├── 404.html
│   ├── .htaccess           # Apache: https and no-www redirects, language redirect (Accept-Language → /fr/, /de/, /it/, else /en/), cache, security headers, 404
│   ├── robots.txt          # Points search engines to the sitemap
│   ├── sitemap.xml         # The 20 language pages
│   ├── favicon.ico         # Icon for programs that don't read the SVG one
│   ├── apple-touch-icon.png  # Icon for the iPhone and iPad home screen
│   ├── en/  fr/  de/  it/  # One folder per language, mirrored content
│   │   ├── index.html
│   │   ├── translation_languages.html
│   │   ├── travel_photography.html
│   │   ├── hiking_nature.html
│   │   ├── ai_it_mathematics.html
│   │   └── privacy.html    # What the site collects, with a switch to refuse analytics
│   ├── css/
│   │   └── style.css       # The single stylesheet
│   ├── js/
│   │   └── script.js       # Empty placeholder; the theme toggle is inline in each page
│   ├── fonts/              # The four font files (.woff2) and their OFL licences
│   └── images/             # Favicon, portrait, card images, book covers (web-ready WebP copies), sharing image
├── assets/                 # Source files (originals). Local only: not on GitHub, not on the server
├── archive/                # Kept for reference only (see archive/LISEZ-MOI.txt)
├── docs/
│   ├── screenshots/        # Screenshots for this README
│   └── wireframes/         # Lo-fi SVG wireframes (home desktop + mobile, detail page), importable into Adobe XD / Figma
├── CHANGELOG.md            # Version history, newest first
├── VERSIONING.md           # How versions are numbered and published
├── PROJECT_STRUCTURE.md    # How the project's files are organised
├── design-system.md        # Design reference (tokens, type, spacing, motion)
├── CLAUDE.md / AGENTS.md   # Guidance for AI coding agents
└── LICENSE
```

## Running locally

No build pipeline. Serve the `site/` folder with any static file server:

```powershell
# Python
python -m http.server 8080 --directory site

# Node
npx serve site
```

Then open <http://localhost:8080>. Local servers ignore `.htaccess`, so the root shows the English `index.html`; the language pages are under `/en/`, `/fr/`, `/de/` and `/it/`. Since internal links are relative, you can also open `site/index.html` straight from disk.

## Design touches

- Images sit at 35 % grayscale and are slightly dimmed by default. On hover the photo restores to full color, scales up gently, and the card frame border warms to brass.
- Subtle film grain across the whole page (SVG noise filter, `mix-blend-mode: screen`).
- Numbered cards (01–04) with monospace labels, placed in the top-left corner of each image.
- Staggered entrance animations (title, intro, then the four cards), disabled under `prefers-reduced-motion`.
- Hover underline animation on footer, navigation and language links.
- The portrait avatar in the header scales to 2.6× on hover, with a soft drop shadow.
- The light/dark choice is saved in `localStorage` and applied before the first paint, so there is no flash on page load.
- Pure-CSS tooltips on the social icons (with a mouse, from 1024 px).

## Responsive breakpoints

Mobile-first `min-width` breakpoints at 640 / 768 / 1024 / 1280 px. They widen the side gutters (24 → 40 → 64 px), scale the display title, and change the card grid from 1 to 2 to 4 columns.

## Deployment

Any static host works. Upload the **contents** of `site/` to the root of the domain, and nothing else from the project. The included `site/.htaccess` handles the redirects to `https://noth.ch` (from `http://` and from `www.`), browser-language redirection, the browser cache, a few security headers and the 404 page on Apache. For Netlify / Cloudflare Pages / Vercel, translate the rules to a `_redirects` file.

## License

MIT for the source code. Personal content (photos, portrait, prose, the *noth.ch* name) © 2026 Philippe Noth, all rights reserved. See [LICENSE](LICENSE).
