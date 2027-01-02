# Bias Noticer

**See through the propaganda.**

![Bias Noticer hero](docs/assets/hero-they-live.jpg)

[![Live](https://img.shields.io/badge/demo-jonbailey.xyz%2Fbias-noticer-111111)](https://jonbailey.xyz/bias-noticer/)
[![Store](https://img.shields.io/badge/store-Chrome%20Web%20Store-1a1a1a)](https://chromewebstore.google.com/detail/bias-noticer/fomgclbljaghhlnnemplpobaipegkkfc)
[![Version](https://img.shields.io/badge/version-2.1.3-1a1a1a)](https://github.com/Pitchfork-and-Torch/bias-noticer/releases/latest)

Privacy-first Chrome / Chromium extension that acts like critical-reading sunglasses: it highlights **rhetorical techniques** and framing choices in news and long-form writing. It never censors a page, never sells your data, and never hands down a partisan "bias score."

> AI-assisted analysis. Not infallible. Designed to augment critical thinking, not replace it.

![How Bias Noticer works](docs/assets/infographic-put-on-shades.svg)

---

## Why

Opaque left/right meters are a dead end. Bias Noticer names **techniques** instead:

- Loaded language · omission · cherry-picked stats · false dichotomies · and more  
- Directionally agnostic: same rules for every tribe  
- Tooltips + side panel with evidence, counterpoints, optional rephrases  
- **You** stay in control (sensitivity, categories, privacy, custom prompt)

Inspired by the *They Live* "put on the sunglasses" moment as a metaphor for media literacy. **Not** affiliated with the film or its rights holders.

---

## Features (v2.1)

| | |
|---|---|
| **Multi-pass shades** | Structure → detect → verify → optional missing-context (BYOK Grok or local heuristics) |
| **Signal Radar 2.0** | Severity layers, scrub reveal, tooltips with why / rephrase / voice |
| **Technique Academy 2.0** | Adaptive drills, mastery + streaks, live spot-the-technique · local progress |
| **Side panel** | Detected · Summary · Evidence · Research · **Outlets** · **Academy** · Feedback |
| **Letter grades** | Calibrated neutrality 0-100 → **A+...F** (severity × confidence × voice) |
| **Grades card** | Local **PNG / JPEG** (1200×630) for tweets - title, host, grade, technique names only |
| **Outlet scoreboard** | Running averages by hostname · sparklines · clickable audit history |
| **Journalist scoreboard** | Same grades by byline · multi-author split · local scan timelines |
| **Research brief** | Premium Markdown / print export with evidence table + methodology note |
| **Reader extract** | Reformats text **already in the page DOM** (`Alt+R`) - not a paywall crack |
| **Research paste** | Lawful full-text audit path (works without a prior scan) |
| **Local calibration** | Mark flags wrong / too strong - thresholds adjust on-device only |
| **Themes** | Light / Dark / System / They Live retro |
| **Privacy** | Key stays in `chrome.storage.local` · optional cache · clear-all-data · no extra hosts |
| **Default model** | `grok-4.3` (configurable) |
| **Firefox** | `npm run build:firefox` / `npm run zip:firefox` |

---

## Letter grades

Grades summarize **framing / bias-signal load** from *your* scans - not "truth," not left vs right.

![Letter grades for outlets and journalists](docs/assets/infographic-letter-grades.png)

| Grade | Neutrality | Meaning |
|-------|------------|---------|
| **A+** | 97-100 | Exceptionally even |
| **A** | 93-96 | Very even |
| **A−** | 90-92 | Mostly even |
| **B+** | 87-89 | Light framing |
| **B** | 83-86 | Some framing |
| **B−** | 80-82 | Noticeable framing |
| **C+** | 77-79 | Mixed |
| **C** | 73-76 | Mixed / lean |
| **C−** | 70-72 | Clear lean |
| **D+** | 67-69 | Heavy framing |
| **D** | 63-66 | Strong bias signals |
| **D−** | 60-62 | Very heavy signals |
| **F** | 0-59 | Extreme bias signals |

**Outlets** roll by hostname (`bn_site_*`). **Journalists** roll by byline name (`bn_jour_*`).  
Demo mode and thin paywall shells are excluded from rankings. Click any row in the side panel for full local audit history (compact report - no article body stored).

Source HTML for the poster: [`docs/assets/infographic-letter-grades.html`](docs/assets/infographic-letter-grades.html).

---

## Install (Chrome / Brave / Edge)

### Chrome Web Store

[Add from the Chrome Web Store](https://chromewebstore.google.com/detail/bias-noticer/fomgclbljaghhlnnemplpobaipegkkfc) (id `fomgclbljaghhlnnemplpobaipegkkfc`). For X/Twitter previews, share the [install hop](https://jonbailey.xyz/bias-noticer/chrome/) - the store listing has no custom Open Graph tags.

Store version lags GitHub until a human uploads the next zip. We cannot auto-publish CWS from this repo. See [`docs/store/CWS-DROP.md`](docs/store/CWS-DROP.md).

### From source

```bash
git clone https://github.com/Pitchfork-and-Torch/bias-noticer.git
cd bias-noticer
# Node.js 22 or newer
npm install
npm run build
```

1. Go to `chrome://extensions` (or `brave://extensions` / `edge://extensions`).
2. Enable **Developer mode**.
3. Click **Load unpacked** → select `.output/chrome-mv3` (the folder that contains `manifest.json`). Keep that folder in place; Chrome loads the extension from it.
4. Pin **Bias Noticer** from the puzzle menu.
5. Open Settings in the extension → paste your [xAI](https://console.x.ai/) API key (optional; heuristics work offline).

### From GitHub Release

The `v2.1.3` release has no built extension zip. The "Source code (zip)" file GitHub adds to every release cannot be loaded into Chrome as-is. Until a newer release includes a built zip, use the Chrome Web Store or build from source above.

Releases published after `v2.1.3` get a built zip named **`bias-noticer-<version>-chrome.zip`**, attached automatically a few minutes after the release is published.

1. Open the latest [**Release**](https://github.com/Pitchfork-and-Torch/bias-noticer/releases) and download **`bias-noticer-<version>-chrome.zip`** from its Assets.
2. Unzip to a permanent folder (Chrome needs the folder to stay put).
3. Follow the steps under **From source**, selecting the unzipped folder (the one that contains `manifest.json`).

### Shortcuts

| Keys | Action |
|------|--------|
| `Ctrl+Shift+B` | Put on / take off shades |
| `Ctrl+Shift+Y` | Open side panel (also: popup → **Panel**) |
| `Alt+[` / `Alt+]` | Previous / next signal |
| `Alt+R` | Local reader extract |

---

## Ethics

- Does **not** bypass paywalls or fetch paid content for you.  
- Reader / paste paths only use text **you already have access to**.  
- Support journalism you value.  

---

## Development

```bash
# Node.js 22 or newer
npm install
npm run dev      # WXT + HMR. Load .output/chrome-mv3-dev yourself.
npm run build    # production MV3
npm run compile  # tsc --noEmit
npm run validate # smoke and regression checks
npm run zip      # packaged zip via WXT
```

CI runs `compile`, `validate`, and `build` on every pull request. Publishing a GitHub release tagged `v<version>` attaches the built zip to that release.

Stack: **WXT · TypeScript · React · Tailwind · Mozilla Readability**.

Key modules: `lib/grades.ts` (letter scale), `lib/grade-card.ts` (local PNG/JPEG share cards), `lib/site-cache.ts` (outlet + journalist scoreboards), `lib/signal-radar.ts` + `components/SignalRadar.tsx` (document heat map), `lib/academy.ts` + `components/TechniqueAcademy.tsx` (lessons & drills), `entrypoints/sidepanel/` (main UX). Product pages: `docs/site/`.

---

## Related Pitchfork-and-Torch tools

| Tool | Role |
|------|------|
| [Socialism Destroyer](https://github.com/Pitchfork-and-Torch/socialism-destroyer) ([site](https://destroyer.jonbailey.xyz/)) | Sourced liberty argument engine |
| [The Edit Bay](https://editbay.jonbailey.xyz/) | Long-form media criticism |
| [ghost-continuum](https://github.com/Pitchfork-and-Torch/ghost-continuum) ([site](https://ghost.jonbailey.xyz/)) | Local-first defense plane |

## Support the work

Bias Noticer is **free and open source**. Bug reports and feature requests are welcome via [GitHub Issues](https://github.com/Pitchfork-and-Torch/bias-noticer/issues).

---

## License

MIT - see [LICENSE](LICENSE).
