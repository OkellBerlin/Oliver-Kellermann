# Oliver Kellermann -- Executive Profile Website

## Project Overview

Static single-page portfolio website for Oliver Kellermann, a Berlin-based business development and hospitality professional. Serves as an online executive profile / CV targeting recruiters and business contacts.

Deployed at: Netlify (publishes repo root, no build step)
Repository: github.com/OkellBerlin/Oliver-Kellermann

## Tech Stack

- **HTML5** -- single `index.html` (all content + inline JS)
- **CSS3** -- single `styles.css` (custom properties, grid, glassmorphism, responsive)
- **Vanilla JS** -- inline in HTML (language toggle, scroll-reveal via IntersectionObserver)
- **Google Fonts** -- Outfit (body), IBM Plex Mono (declared)
- **No build tools, no bundler, no framework, no package manager**

## File Structure

```
index.html         -- entire website (~279 lines)
styles.css         -- all styling (~263 lines)
IMG_0666.JPG       -- profile photo
netlify.toml       -- Netlify deployment config (publish = repo root)
linkedin-kit.txt   -- pre-written LinkedIn copy (DE)
```

## Key Features

1. **Bilingual (DE/EN)** -- default German, toggle via header button. Translations stored in JS `translations` object, applied by element ID.
2. **Scroll-reveal animations** -- `.reveal` class + IntersectionObserver adds `.show` on viewport entry.
3. **Responsive** -- breakpoint at 720px collapses grids to single column.

## Design System

CSS custom properties in `:root`:
- `--accent: #0d8aa6` (teal), `--accent-2: #17b6a4` (green-teal)
- `--dark: #0f1e2a`, `--dark-2: #162433` (hero/contact backgrounds)
- `--ink: #0f1720`, `--ink-soft: #3d4f5b` (text colors)
- `--bg: #eef4f7`, `--white: #ffffff`, `--line: #d8e3ea`
- Glassmorphism: `--glass: rgba(255,255,255,0.62)` + `backdrop-filter: blur(12px)`

## Content Sections (in order)

Hero (dark) > Metrics (4 KPI cards) > Profile > Competency ratings (5-bar system) > Professional experience (timeline) > Selected projects (3 case cards) > Education & Strengths (dual glass panels) > Contact CTA (dark)

## Translation System

Adding translated content requires updating **both** the HTML default text (German) and both `de`/`en` entries in the `translations` JS object. Elements are matched by `id` attribute.

## Deployment

Push to `main` triggers Netlify auto-deploy. No build command -- files are served as-is from the repo root.

## Contact Info

- Email: okellermann@icloud.com
- Phone: +49 176 38539130
- LinkedIn: de.linkedin.com/in/oliver-kellermann
