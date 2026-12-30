# noth.ch — Design System

Source of truth for the visual language of noth.ch. All values below are taken from [site/css/style.css](site/css/style.css); if the two ever disagree, the CSS wins and this file should be updated.

**Mood:** dark, refined, restrained. Editorial rather than "web app". Few colours, lots of space, serif display type, small monospace labels, slow and soft motion. When in doubt, remove rather than add.

---

## 1. Colour

### Tokens (`:root`, dark theme — default)

| Token     | Value     | Role |
|-----------|-----------|------|
| `--ink`   | `#0E0E10` | Page background (charcoal) |
| `--coal`  | `#16161A` | Surfaces behind images (card frame, gallery image) |
| `--bone`  | `#E8E4DC` | Primary text, active states |
| `--dust`  | `#9A968D` | Muted / secondary text, labels, inactive links |
| `--ember` | `#C8A06B` | Brass accent: brand dot, hover, focus, links |

### Light theme (`[data-theme="light"]`)

| Token     | Value     |
|-----------|-----------|
| `--ink`   | `#F4F1EB` |
| `--coal`  | `#E2DDD5` |
| `--bone`  | `#18181C` |
| `--dust`  | `#69655F` |
| `--ember` | `#8B5A2A` |

Tokens are semantic, so components should only reference `var(--…)`. Hard-coded rgba values exist only for **borders and translucent overlays**, and each one has a light-theme override at the end of the stylesheet.

### Rules
- Muted text is **always** `var(--dust)`. Never use raw `rgba(232,228,220,0.7)`.
- Ember is an **accent**, not a fill: it marks the dot in `noth.ch`, italic `&` separators, hover states, focus outlines and inline links like `.book-card-link`. Never use it for large areas or body text.
- In the light theme, `--ember` and `--dust` are as light as they may be: both give 4.6:1 on a book card, the least that its small text needs. Don't lighten them.
- Borders are hairlines (`1px`) in bone at low alpha:
  - `0.08` image frames · `0.10` footer rule, book card · `0.12` tags, book covers · `0.20` avatar
  - Hover border: `rgba(200,160,107,0.35)` (ember at 35 %). Light mode: `rgba(139,90,42,0.4)`.
- Long-form paragraphs on detail pages use bone at 80 % (`rgba(232,228,220,0.8)`); `<strong>` returns to full `--bone`.
- Tooltip is the one exception: solid `#BB9761` background, black text.

### Atmosphere
- **Top glow:** `.page` background is `radial-gradient(ellipse 80% 50% at 50% -10%, rgba(200,160,107,0.15), transparent 60%)`. In light mode it drops to `0.07` alpha.
- **Film grain:** `body::before` is a fixed SVG `feTurbulence` noise layer with `mix-blend-mode: screen` and `opacity: 0.5`. Light mode mirrors it: dark specks, `multiply`, the same `0.5` (white specks multiplied onto a light page would change nothing). It sits at `z-index: 1`, under `.page` (`z-index: 10`), and has `pointer-events: none`.

---

## 2. Typography

Served by the site from `site/fonts/` and declared with `@font-face` at the top of the stylesheet:
`Cormorant Garamond` (300, italic 400) · `Inter` (300 to 500) · `JetBrains Mono` (400 to 700).
Only the weights the stylesheet uses. A weight that is used but not declared is faked by the browser, which is why the active language code needs the real 700, and why the italic words in the light headings stay the regular italic.
The files hold Latin characters only. Anything else, like the arrows (← →) and the envelope (✉), comes from a system font.

| Family | Used for | Typical settings |
|--------|----------|------------------|
| **Cormorant Garamond** (serif) | Display title, card titles, section `h2`, book titles (`h3`), brand name | weight **300**, `letter-spacing: -0.01em`, tight line-height (0.95 for display, 1.2 for headings) |
| **Inter** (sans) | Body text, descriptions, tooltips | 13–17px, weight 300 for prose, line-height 1.5–1.8 |
| **JetBrains Mono** | Eyebrows, labels, card numbers, nav links, tags, footer, meta | **11–12px, UPPERCASE**, `letter-spacing` 0.15–0.25em, colour `--dust` |

### Type scale

| Element | Size |
|---------|------|
| `.title` (home display) | `clamp(3rem, 18vw, 10rem)` → 14vw (≥640) → 11vw (≥768) → 9rem (≥1024) → 11rem (≥1280); line-height 0.95 |
| `.detail-title` | 10vw → 8vw → 6vw → 4.5rem (≥1024) |
| `.card-title` | 24px → 26px (≥640) |
| `.detail-section h2` | 26px |
| `.book-card-title` | 20px · `.book-card-sub` 15px italic serif, `--dust` |
| `.intro p` | 16px → 17px, line-height 1.7, weight 300, max-width 36rem |
| `.detail-section p` | 15px, line-height 1.8, weight 300 |
| `.card-desc` / `.book-card p` | 13px / 14px, `--dust` |
| Mono labels | 12px (eyebrow, header, section-label) · 11px (footer, nav back-links, card number, tags, book meta/link). Nothing is smaller than 11px. |
| Active language (`.lang-link.active`) | 2.4rem, weight 700 — the one bold, oversized mono moment |
| Other languages (`.lang-others .lang-link`) | 11px, stacked 24px apart |

### Signature details
- **Italic ampersand:** `&` in titles is wrapped in `.italic` (often also `.ember`). The Cormorant italic `&` is the visual signature of the site.
- **Brand mark:** `noth<span class="ember">.</span>ch`. The ember dot is part of the brand, in the footer, in titles and in the favicon.

---

## 3. Layout & spacing

### Page skeleton
`.page` is a flex column with `min-height: 100vh`, and the footer is pushed down with `margin-top: auto`.
Header → `.intro` (centred) → content → `.site-footer` (hairline top border).

### Horizontal gutters (shared by header, intro, content, footer)

| Viewport | Gutter |
|----------|--------|
| < 640px  | 24px |
| ≥ 640px  | 40px |
| ≥ 1024px | 64px |

### Breakpoints
Mobile-first, `min-width`: **640 / 768 / 1024 / 1280 px**. Two `max-width` helpers (639px, 640–1023px) only add top spacing to wrapped card rows.

### Card grid (home)
- `.cards` is **CSS Grid**: 1 column → 2 columns (≥640) → 4 columns (≥1024). Gap `10px 24px`, then `10px 32px` on desktop.
- Each `.card` spans 3 rows with `grid-template-rows: subgrid`, so the **title / image / footer rows line up across all cards** even when titles differ in length.
- Card anatomy: `.card-body` (title link) → `.card-frame` (4:5 image + `.card-number` 01–04 at top-left 16px, light in both themes because it sits on the photo) → `.card-footer` (company + `.card-socials`). Card 04's footer is intentionally empty.

### Detail pages
- `.detail-nav` (top back-link) → `.intro` → `.detail-content` → `.detail-nav.detail-nav-bottom` → footer.
- `.detail-content` max-width is 760px, centred (`max-width: none` at ≥1024).
- At ≥1024 only the image rows and book rows use that full width. Text (`h2`, `p` and `.detail-tags` directly inside `.detail-section`) stays in a centred column of `32rem`, about 70 characters per line, as in `.intro p`.
- Vertical rhythm: sections are 52px apart, `h2` → text 16px, paragraphs 14px apart, image rows have a 36px margin.
- `.detail-img-row`: 2 columns, 16px gap, 3:2 images. It drops to 1 column below 640px.
- `.book-cards-row`: 2 columns of `.book-card` (bordered, translucent coal fill, 110px floated cover). It drops to 1 column below 640px.
- `.detail-tags`: flex-wrap chips, mono 11px, hairline border, `4px 10px` padding, **square corners**.

### Shape
Corners are **square everywhere**. The only rounded elements are the avatar (circle), the tooltip (2px) and the favicon (3px). No shadows, except the avatar hover lift and the soft dark edge that keeps the card number readable on a pale photo.

---

## 4. Imagery

- Default treatment: `filter: grayscale(35%) contrast(1.05) brightness(0.9)`.
- Hover: `grayscale(0%) contrast(1.05) brightness(1)` and `scale(1.03)`. The frame border warms to ember at 35 %.
- Images sit on `--coal` inside a hairline-bordered frame with `overflow: hidden`.
- Ratios: **4:5** for card images, **3:2** for gallery images.
- Home card images are CSS backgrounds (`.img-translation`, `.img-travel`, `.img-hiking`, `.img-ai`) pointing to `site/images/*.webp`. Swap the file or URL in the CSS, not in the HTML.
- Format: WebP at quality 80, in sRGB, 900px wide for the photos, with no JPEG fallback. `<img>` tags carry `width` and `height`; those further down the page also have `loading="lazy"`.

---

## 5. Motion

| Pattern | Spec |
|---------|------|
| Colour/hover transitions | `.2s ease` |
| Underline reveal (`.ulink`, nav links, inactive lang links, book link) | `::after` 1px `currentColor` line, `scaleX(0 → 1)` from the left, `.35s ease` |
| Image hover | filter + transform `.7s ease`; border `.4s ease` |
| Springy scale (avatar ×2.6, theme icon ×2.4) | `.35s cubic-bezier(0.34, 1.56, 0.64, 1)`. Only inside `@media (hover: hover)`; `:active` uses a smaller scale (×1.9 / ×1.6) for touch |
| Social icon hover | ember + `translateY(-1px)` |
| Entrance | `fade-up` (10px) for eyebrow 0.05s → title 0.12s → intro p 0.22s; `card-in` (18px) staggered 0.35 / 0.45 / 0.55 / 0.65s; easing `cubic-bezier(0.22, 1, 0.36, 1)` |
| Reduced motion | One `prefers-reduced-motion: reduce` block, last in the stylesheet. It removes the entrance animations, smooth scrolling, the zooms (theme icon, card and gallery images), the icon lift and the growing underlines. Colours, borders and filters still change on hover, and the avatar still enlarges, at once. Every new animation or moving transition must be added to this block. |

Motion should be slow, soft and decorative. Nothing should bounce except the two intentional "springy" hovers.

---

## 6. Interaction & accessibility

- Focus: `:focus-visible { outline: 1px solid var(--ember); outline-offset: 3px; }`.
- Tooltips: pure CSS, `.social-icon::after { content: attr(data-tooltip) }`, only inside `@media (hover: hover) and (min-width: 1024px)`. Below that width the icons sit against the page edge and there is no room for a tooltip. A tooltip also shows on keyboard focus, and the card in use is lifted (`z-index: 1`) so that the next card does not cover it.
- Touch targets are at least 24 × 24px. The small language links get there with padding, and `.lang-others` takes the padding back with a negative margin of the same size, so the header keeps its height and the codes stay on the gutter.
- Nothing may make the page wider than the screen. An element hidden with `opacity: 0` still counts, and a `1fr` grid column never gets narrower than a `nowrap` text inside it. Check 320px and 375px.
- Hover-only effects that move or enlarge things are wrapped in `@media (hover: hover)`, with an `:active` fallback for touch.
- Dark is the default theme whatever the visitor's system says: it is the site's signature, and the light theme is one click away. `color-scheme` is set next to the tokens so that the browser's own parts (scrollbar) match the theme.
- Theme: a `.theme-toggle` sun/moon button. An inline `<head>` script applies `data-theme="light"` from `localStorage` **before paint** to avoid a flash, and a script at the end of `<body>` handles the toggle. The button's `aria-label` is translated and its `aria-pressed` follows the theme.
- Text button (`.text-button`): mono 11px uppercase label in bone, hairline border at 25 % (30 % in the light theme), `12px 18px` padding, ember text and border on hover. Used once, for the analytics switch on the privacy page.
- Footer links wrap: on a phone the three links take two lines.
- Links in running text are bold (`<a class="ulink"><strong>…</strong></a>`). They have the colour of the text and their underline only appears on hover, so without the bold nothing shows that they are links.
- `aria-label` only on controls without visible text (theme button, social icons). The language codes keep their visible text as their name and give the full language name in `title`.
- Structure: one `<main>` between header and footer, one `<nav>` (the language switch), headings in order: `h1` page title, `h2` cards or sections, `h3` book titles.

---

## 7. Brand assets

- **Favicon** `site/images/favicon.svg`: serif "n." on an `#0E0E10` rounded square (rx 3), `n` in bone, `.` in ember. The file is XML: no `--` inside its comments, or browsers reject it. Pages link it with a version (`favicon.svg?v=2`), to be raised when the file changes.
- `site/favicon.ico` (16, 32 and 48px) and `site/apple-touch-icon.png` (180px, left square: iOS rounds it) are the same drawing, for programs that don't read SVG.
- **Avatar**: `site/images/portrait-ia-small.webp`, 36px circle, 1px border. The file is 288px wide, enough for the hover zoom on a sharp screen.
- **Sharing image** `site/images/og-image.jpg` (1200 × 630): the name, the title and the four card pictures, with no text to translate. Its source, `docs/og-image/og-image.html`, uses the site's stylesheet and says how to make the picture again.

---

## 8. Checklist for new components

1. Colours only from tokens (or a hairline rgba border **plus** its light-theme override).
2. Headings in Cormorant 300, labels in JetBrains Mono uppercase with letter-spacing, prose in Inter 300.
3. Square corners, 1px hairlines, no drop shadows.
4. Ember only on hover, focus or small accents.
5. Use the 24 / 40 / 64 gutters and the 640 / 768 / 1024 / 1280 breakpoints.
6. Images: 35 % grayscale by default, full colour on hover.
7. Animations: the existing easing curves, plus a `prefers-reduced-motion` guard.
8. Add the component to all four language folders (EN / FR / DE / IT).
