# Changelog

## 2.1.4 - Heuristics, tooltips, and shortcut (2027-01-02)

Patch on 2.1.3. Permissions and the letter-grade scale are unchanged.

### Fixes
- Local heuristics now match "undeniable" and "undeniably" on their own.
- Local heuristics now match "soared 40%" and "dropped 12%" before spaces, punctuation, and the end of the text.
- Highlights now appear for every signal in a paragraph. Before, text after the first highlight in the same text run was skipped.
- Hovering or focusing a highlight shows its tooltip again. The tooltip follows the page while scrolling and closes with Escape.
- The default shortcut for turning shades on and off is now `Ctrl+Shift+X` (`⌘+Shift+X` on macOS). Chrome reserves the old `Ctrl+Shift+B` for the bookmarks bar and never assigned it.
- `Ctrl+Shift+Y` and `Ctrl+Shift+X` now open the side panel. Chrome had rejected the request because it came too late after the keypress.

### Build and release
- Build tool upgraded to WXT 0.21 with Vite 8. Building requires Node.js 22 or newer. `npm run dev` no longer opens a browser.
- CI builds the extension. Publishing a GitHub release attaches the built zip to it.
- README and support page name the zip attached to each release.

### Version
- `package.json`, the in-app label, the README badge, this changelog, and the site labels say **2.1.4**.

## 2.1.3 - Labels and small fixes (2026-12-10)

Patch on 2.1.2. Detection, permissions, and the letter-grade scale are unchanged.

### Fixes
- The privacy page and the share-card template still said 2.1.1. They now match the extension version.
- Slippery-slope notes said "a evidenced chain". They now say "an evidenced chain".
- Popup previous and next signal buttons have names for screen readers. Scan progress exposes a progress bar.
- Product pages: footer text is easier to read, keyboard focus is visible, and the privacy and support pages include the share image.

### Version
- `package.json`, the in-app label, the README badge, this changelog, and the site labels say **2.1.3**.

## 2.1.2 - Card refresh (2026-10-11)

The shades infographic prints 2.1.2. It had been left on v2.0.
Extension behavior is unchanged from 2.1.1. Chrome Web Store upload stays manual.

Bias Noticer - They Live - inspired critical-reading extension. Highlights rhetorical techniques with BYOK Grok; privacy-first; no paywall bypass. Local letter grades, Signal Radar, Technique Academy, and outlet/journalist scoreboards from your own scans.

## 2.1.1 - Honest zero, production gold

Patch on 2.1. Scoring honesty and local heuristics. Host permissions unchanged.

### Scoring
- Model neutrality **0 stays 0**. Grok JSON parse no longer treats 0 as missing (`|| 50`)
- `finiteNeutrality` is the single 0-100 clamp; missing or NaN still fall back to 50
- Toolbar badge, outlet/journalist scoreboards, and the popup gauge use `displayNeutrality` (calibrated when present)

### Local calibration
- Heuristic path loads on-device calibration, then finalize (same as the Grok path)
- Two "wrong" marks on a type can drop a typical 0.50 heuristic hit (the old 0.35 floor never fired)

### Gold / heuristics
- Production gold suite **20/20** against `lib/heuristics.ts` (`npm run validate:score`)
- Offline rules for appeal-to-authority and hasty generalization; "it is undeniable" hits unsubstantiated-claim
- Media-diet recurring technique counts no longer double-count the same scan (`signals` preferred over `topTypes`)

### Honesty
- Chrome Web Store remains a **human zip upload** (`docs/store/CWS-DROP.md`). This GitHub cut is `v2.1.1`.

## 2.1.0 - Shareable grades, honest docs

Visible upgrades on top of 2.0. Detection engine and host permissions are unchanged.

### Grades card (local)
- Export a **1200×630 PNG or JPEG** of the current scan grade (or an outlet / journalist scoreboard row)
- Built with Canvas 2D in the popup / side panel - **no upload**, no new network calls
- Card shows title, hostname, letter grade, neutrality, technique *names* - never article body or span quotes
- Copy a tweet caption that stays directionally agnostic

### Product pages & AEO
- Source-of-truth pages in `docs/site/`: product, privacy, support, install hop, `llms.txt`, share-card HTML
- Install hop keeps Open Graph / X large-image previews (CWS URLs still have no custom OG tags)
- Chrome Web Store listing draft URLs now match the live item (homepage / support / privacy on jonbailey.xyz)

### Honesty
- Privacy policy dated **2026-09-01** - documents http(s) page hosts + `api.x.ai`, scoreboards, local grade cards
- Settings → Privacy lists the permissions we actually ship (no extra hosts)
- CWS drop is a **human zip upload** (`docs/store/CWS-DROP.md`) - we cannot auto-publish the store

### Version
- `package.json`, `lib/version.ts`, README badge, changelog, and site files all say **2.1.0**
- `npm run validate:version` fails the build if those labels drift

## 2.0.0 - Exceptional sunglasses (next-gen)

### Detection excellence
- **Multi-pass analysis engine** (default on when API key present):
 - Pass 0: local structure extraction (quotes, named sources, genre guess)
 - Pass 1: primary technique detection (Grok / heuristics)
 - Pass 2: verification - span grounding, author vs quoted voice, under-flag merge
 - Pass 3: missing context / source diversity / headline-body (LLM on Thorough depth; local hints on Standard)
- **Prompt v2.0.0** with voice fields, verify + context system prompts, public methodology
- **Local calibration** from Wrong / Too strong / Too weak / Helpful feedback (device-only)
- **Calibrated neutrality**: severity × confidence × voice weights, content-type aware

### Signal Radar 2.0
- Severity layer filters, timeline scrub reveal, richer tooltips (why flagged, rephrase, voice)
- Verification badges on jump list

### Technique Academy 2.0
- Adaptive drills (weak techniques + SRS + live scan examples)
- Mastery levels, badges, streaks
- Live "spot the technique" quiz on current page signals

### Research & longitudinal
- Premium research brief Markdown (evidence table, methodology, pipeline meta)
- Side-by-side comparison helpers (`lib/compare.ts`)
- Personal media-diet summary from local scan history only

### Quality & product
- Gold-example suite + `npm run validate:gold` / `npm run validate`
- Settings: multi-pass toggle, analysis depth, local calibration
- Firefox build path unchanged (`npm run build:firefox`)
- Principles unchanged: techniques over tribes, privacy-first, no paywall bypass, under-flag, user control

## 1.6.1

- Settings key save hardening (no empty overwrite on blur)
- Test key saves first; scan lock watchdog + force re-scan

## 1.6.0 - They Live Vision

- Signal Radar, Technique Academy, outlet/journalist sparklines
- Expanded offline heuristics; Vision docs + validate script
