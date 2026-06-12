# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Always Do First

Invoke the `frontend-design` skill before writing any frontend code, every session, no exceptions.

## Local Server

```powershell
node serve.mjs
```

Serves the project root at `http://localhost:3000`. Start it in the background before taking any screenshots. If it is already running, do not start a second instance. Never screenshot a `file:///` URL.

Fallback (if `serve.mjs` is not present): `python -m http.server 3456 --directory .` → `http://localhost:3456`.

## Screenshot Workflow

Puppeteer is installed at `C:/Users/PMLS/AppData/Local/Temp/puppeteer-test/`.

```
node screenshot.mjs http://localhost:3000
node screenshot.mjs http://localhost:3000 label   # saves as screenshot-N-label.png
```

Screenshots auto-increment to `./temporary screenshots/screenshot-N.png` and are never overwritten. After each screenshot, read the PNG with the Read tool and analyze it directly.

**Comparison rounds:** When a reference image is provided, do at least 2 comparison rounds. Be specific when logging mismatches: "heading is 32px but reference shows ~24px", "card gap is 16px but should be 24px". Stop only when no visible differences remain or the user says so.

**What to check each round:** spacing/padding, font size/weight/line-height, colors (exact hex), alignment, border-radius, shadows, image sizing.

## Reference Images

- **Reference provided:** match layout, spacing, typography, and color exactly. Swap in placeholder content (`https://placehold.co/WIDTHxHEIGHT`, generic copy). Do not improve or add to the design.
- **No reference:** design from scratch with high craft (see Anti-Generic Guardrails below).

## Output Defaults

- Single `index.html` file, all styles inline, unless the user says otherwise.
- **This project** uses hand-written CSS in a `<style>` block — do not introduce Tailwind here.
- **New standalone projects** default to Tailwind CSS via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Placeholder images: `https://placehold.co/WIDTHxHEIGHT`
- Mobile-first responsive.

## Brand Assets

Check the `brand_assets/` folder before designing. It may contain logos, color guides, style guides, or images. Use real assets where they exist — do not use placeholders in their place. If a color palette is defined there, use those exact values and do not invent brand colors.

**This project's assets:** `will-scott.jfif` — hero section founder photo, referenced in `.hero-photo-card img`.

## Architecture

Single-file static site — everything lives in `index.html`:

- **Lines 1–1668**: `<style>` block — full design system and all component CSS
- **Lines 1670–2516**: HTML body — all page sections

No JavaScript. The FAQ accordion uses native `<details>`/`<summary>` elements.

## Design System

All tokens are defined inline in the `<style>` block. Do not introduce CSS variables; maintain the existing pattern.

**Colors**
| Token | Value | Usage |
|---|---|---|
| Base bg | `#0D0F12` | Page background |
| Surface | `#141720` | Cards, nav, sections |
| Border | `#1E2330` | All borders, dividers |
| Muted text | `#A0A8B8` | Body copy, labels |
| Orange | `#F5821F` | Primary accent, CTAs |
| Teal | `#00C9B1` | Secondary accent |

**Typography**
- `Bricolage Grotesque` — headings (`h1`–`h4`, `.display`), weights 800/700/700/600
- `DM Sans` — body, navigation, labels
- `JetBrains Mono` — stat numbers (`.stat-num`, `.outcome-num`, `.cost-big`, `.auth-micro-num`)
- `.eyebrow` — 11px, 600 weight, 0.12em letter-spacing, uppercase, orange

**Buttons**: `.btn` base + `.btn-primary` / `.btn-ghost` / `.btn-text` modifiers; `.btn-lg` / `.btn-xl` sizes

**Layout**: `.container` = max-width 1200px, 48px horizontal padding. `.section` = 100px vertical padding.

## Page Sections

CSS blocks follow the same order as HTML sections, each wrapped in `/* === SECTION NAME === */` fences. When adding a section, insert its CSS block directly above the corresponding HTML.

Order: Announcement Bar → Nav → Hero → Trust Bar → Stats Band → The Mirror → Reframe → Doctrine Quote → Hidden Cost → Authority → Product Intro → Modules → Transformation → Hero Testimonial → Pricing → FAQ → Closing CTA → Footer

## Anti-Generic Guardrails

- **Colors:** Never use default Tailwind palette (indigo-500, blue-600, etc.). Use the brand color and derive from it.
- **Shadows:** Never use flat `shadow-md`. Use layered, color-tinted shadows with low opacity.
- **Typography:** Never use the same font for headings and body. Apply tight tracking (`-0.03em`) on large headings, generous line-height (`1.7`) on body.
- **Gradients:** Layer multiple radial gradients. Add grain/texture via SVG noise filter for depth.
- **Animations:** Only animate `transform` and `opacity`. Never `transition-all`. Use spring-style easing.
- **Interactive states:** Every clickable element needs hover, `focus-visible`, and active states — no exceptions.
- **Images:** Add a gradient overlay (`bg-gradient-to-t from-black/60`) and a color treatment layer with `mix-blend-multiply`.
- **Spacing:** Use intentional, consistent spacing tokens — not random Tailwind steps.
- **Depth:** Surfaces must have a layering system (base → elevated → floating), not all at the same z-plane.

## Hard Rules

- Do not add sections, features, or content not in the reference.
- Do not "improve" a reference design — match it.
- Do not stop after one screenshot pass.
- Do not use `transition-all`.
- Do not use default Tailwind blue/indigo as primary color.
