# Update Notes

## Version 0.0.01

Release Date: 2026-02-27

This is the first packaged release of the static Partee website clone effort.

## Executive Summary

The live WordPress/Elementor homepage was reimplemented into a static, local-first HTML/CSS/JS version with owned media stored inside this repository. The release prioritizes:

- Visual parity with the live homepage structure.
- Removal of hidden Elementor toggle/state complexity.
- Deterministic rendering and easy source-code readability.

## Detailed Change Log

### 1) Repo and baseline setup

- Initialized local website repository and connected it to:
  - `https://github.com/mlambert831/Partee-Website.git`
- Added and committed the initial static scaffold.
- Evolved scaffold into an iterative clone aligned to provided screenshots.

### 2) Local media migration

All currently used hero, logo, splash, intro, and tile assets were brought under `media/`:

- `favicon.png`
- `hero-track.jpg`
- `intro.mp4`
- `logo.png`
- `splash-desktop.mp4`
- `splash-mobile.mp4`
- `tile-blog.jpg`
- `tile-forum.jpg`
- `tile-store.jpg`

Outcome:

- Removed external runtime dependency for these assets.
- Ensured reproducible local rendering.
- Prepared the codebase for future static hosting migration.

### 3) Homepage structural replication

Implemented a static homepage flow mirroring the live page composition:

1. Splash overlay
2. Hero with logo/nav/cart and "What..." headings
3. On-hero copy panel for section text
4. Intro video + right-side intro copy
5. Full-width Store/Blog/Forum feature grid
6. Multi-column dark footer

Compared to WordPress behavior:

- Removed dynamic hidden-state dependencies from Elementor widget logic.
- Replaced with explicit semantic markup and deterministic JS state transitions.

### 4) Navigation and hash behavior

- Added stable anchor behavior for:
  - `#home`
  - `#portal`
  - `#team`
  - `#store`
  - `#blog`
  - `#contact`
- Prevented problematic "self-linking" section jumps that caused whitespace/offset issues in local previews.
- Added hash-aware hero tab activation logic for the three "What..." content blocks.

### 5) Styling and color matching pass

Performed multiple visual passes with screenshot-driven adjustments and live CSS token extraction.

Live-aligned color tokens and themes now include:

- Main dark backgrounds near `#262626`
- Nav panel near `#262732`
- Active blue near `#116DFF`
- Divider palette near `#DDDDDDD9`
- Footer muted text near `#8E8785`
- Hero overlay tuned toward live darkness and blend characteristics

Adjusted areas:

- Header/nav panel, shadow, active/hover text
- Hero tab text colors and active state line
- Intro strip text contrast
- Feature grid overlays and title/description contrast
- Footer background, separators, heading tone, and body/link tone

### 6) JavaScript behavior stabilization

`script.js` currently handles:

- Dynamic year injection in footer
- Splash overlay dismissal and fade-out
- 24-hour splash skip via `localStorage`
- Hero tab activation logic
- Hash-sensitive tab activation and smooth top scroll when switching "What..." panels

This keeps interactions explicit and inspectable without plugin-level hidden toggles.

## Files Added

- `README.md` (project overview, run instructions, structure, behavior notes)
- `UPDATE_NOTES.md` (this file)

## Files Updated

- `index.html`
- `styles.css`
- `script.js`

## Current Known Gaps to 100% 1:1

- Final pixel-level typography matching across every desktop viewport is still in progress.
- Exact iconography for account/cart currently uses lightweight placeholders rather than full live icon set.
- Some micro-spacing (line heights, vertical rhythm, panel offsets) may vary by browser rendering and OS font rasterization.

## Verification Notes

Local run command:

```powershell
python -m http.server 8080
```

Primary checks used during iteration:

- `http://localhost:8080/`
- `http://localhost:8080/#store`
- `http://localhost:8080/#blog`
- `http://localhost:8080/#what-is`
- `http://localhost:8080/#what-does`
- `http://localhost:8080/#different`

## Intent for Next Version

Target for next release:

- Continue color/typography parity to near pixel-perfect desktop match.
- Replace remaining placeholder iconography with local SVG assets.
- Expand clone to additional pages/flows while preserving static performance and maintainability.

