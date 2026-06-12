# Cultureful OptiMode — Project Handoff

**Path:** `C:\Users\PMLS\Desktop\Claude\Sessions\cultureful-optimode\`
**Files:** `index.html` (single-file site, ~2505 lines), `will-scott.jfif` (founder photo, hero), `CLAUDE.md` (build rules/skills), `.gitignore`
**Status:** Initial 17-section build committed (`4a35292`). Working tree has substantial **uncommitted edits** to `index.html` (423 insertions / 457 deletions vs. the commit) — not yet committed to git. Treat the current `index.html` on disk as the latest/correct version.

---

## What the site is

Marketing homepage for **Cultureful OptiMode** — a "Culture Operating System" for founder-led companies, built on Will Scott's *The Culture Fix®* methodology. Dark, premium, data-driven B2B SaaS aesthetic.

## Design system (do not deviate — see CLAUDE.md for full rules)

**Colors**
| Token | Value | Usage |
|---|---|---|
| `--bg-dark` | `#0D0F12` | Page background |
| `--surface-dark` | `#141720` | Cards, nav, sections |
| `--border-dark` | `#1E2330` | Borders/dividers |
| `--text-on-dark-muted` | `#A0A8B8` | Body copy, labels |
| `--orange` | `#F5821F` (hover `#E06D0A`) | Primary accent/CTAs |
| `--teal` | `#00C9B1` | Secondary/data accent |
| `--bg-light` / `--text-on-light` | `#F7F4EF` / `#231F20` | Light-mode tokens (defined, mostly unused on dark sections) |

**Typography**
- `Bricolage Grotesque` — h1-h4, `.display` (h1: 800, h2/h3: 700, h4: 600)
- `DM Sans` — body, nav, labels
- `JetBrains Mono` — stat numbers (`.stat-num`, `.outcome-num`, `.cost-big`, `.auth-micro-num`)
- `.eyebrow` — 11px/600/0.12em uppercase, orange

**Layout/components**
- `.container` = max-width 1200px, 48px horizontal padding
- `.section` = 100px vertical padding, `.section-sm` = 64px
- Buttons: `.btn` base + `.btn-primary` / `.btn-ghost` / `.btn-text`; sizes `.btn-lg` / `.btn-xl`
- Cards: `--radius-card: 16px`, layered shadows via `--shadow-card-light`
- All tokens live as CSS variables (`:root`) at top of `<style>` — no Tailwind, hand-written CSS only
- No JavaScript; FAQ accordion uses native `<details>/<summary>`

## Page structure (in order)

1. **Announcement bar** — rebrand banner ("The Culture Fix® is now Cultureful™")
2. **Nav** — logo (C mark + wordmark), menu (Organizations/Coaches/Speaking/Resources), Login + 2 CTAs
3. **Hero** — full-bleed `will-scott.jfif` background, headline "Culture Is Already Driving Performance. Now you can lead it intentionally.", 2 CTAs, trust row, 3 bottom product cards (Culture Clarity™, Culture Fulfillment™, Cultureful OptiMode™ — currently all reuse `will-scott.jfif` as placeholder imagery)
4. **Trust bar** — logos: EO, Harley-Davidson, Accenture, BMW/MINI, Kellanova, Crowe, Regeneron, SHRM, CultureCon
5. **Stats band** — 9,985+ surveyed / 167+ diagnostics / 23+ countries / 5,000+ leaders trained
6. **The Mirror** — "This is for you if your company has grown faster than your culture" + 3 pain-point cards + CTA into Product
7. **Reframe** — "Motivation problem" vs "Alignment problem"; two-column Traditional vs OptiMode approach (4 rows each)
8. **Doctrine quote** — Will Scott pull-quote
9. **Hidden Cost** — 2025 Cultureful Workplace Culture Report stats (50–200% replacement cost, 60–70% disengaged capacity, $10T Gallup, 4× retention)
10. **Authority** — Will Scott bio/credibility (3× bestselling author, 92% speaking booking rate, 30+ countries, 5K+ leaders trained), books listed (The Culture Fix®, The Glorious Book of CoreCharts, The Gift of Culture)
11. **Product Intro** (`id="product"`) — 3 pillars (Measure/Reinforce/Operationalize) + 4-step process row (Diagnose→Configure→Reinforce→Measure)
12. **Modules** — 6 module cards: **Notice & Nominate™** (featured), **CoreScore™** (360 feedback), **Pulse Surveys**, **Points & Rewards**, **BOSS Module** (goals/OKRs), **People Foundation**
13. **Transformation** — 3 before/after rows (Without OptiMode → With OptiMode)
14. **Hero Testimonial** — featured quote (Patrick Cheo, EO) + 6-card testimonial grid (Crowe, BMW NA, Kellogg's, St. Luke's Hospital, EO Boston, CultureCon)
15. **Pricing** — 3 tiers: Culture Core (🥉), Culture + Talent (🥈, "Most Popular"), Culture + Talent Power (🥇); all start with 3-month free trial, pricing discussed at demo
16. **FAQ** — 6 objection-handling questions (native `<details>` accordion)
17. **Closing CTA** — final push + trust row
18. **Footer** — 4-column (brand/Product/Resources/Company) + bottom bar

## CSS structure
- Lines ~1–1668: `<style>` block, organized in `/* === SECTION === */` fenced blocks matching HTML section order
- Lines ~1670–2505: HTML body

## Build/preview workflow (from CLAUDE.md)
- Run `node serve.mjs` → `http://localhost:3000` (fallback: `python -m http.server 3456`)
- Screenshot via `node screenshot.mjs http://localhost:3000 [label]` (Puppeteer at `C:/Users/PMLS/AppData/Local/Temp/puppeteer-test/`), saved to `./temporary screenshots/`
- **Invoke the `frontend-design` skill before any frontend work, every session**
- Anti-generic guardrails: no default Tailwind colors, layered/tinted shadows, no `transition-all`, animate only `transform`/`opacity`, distinct heading/body fonts, gradient overlays on images, intentional spacing/depth layering

## How to resume in a new session
1. Open the project at `C:\Users\PMLS\Desktop\Claude\Sessions\cultureful-optimode\`
2. Read `CLAUDE.md` (build rules) and this `HANDOFF.md` (content/status)
3. `index.html` is the live source of truth — current on-disk version has uncommitted changes beyond the initial commit
4. Likely next steps: replace placeholder hero product-card images (currently all `will-scott.jfif`) with real product screenshots/mockups; consider committing the pending `index.html` changes; continue refining any section per new direction
