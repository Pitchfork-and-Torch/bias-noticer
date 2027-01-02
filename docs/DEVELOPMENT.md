# Development guide

## Stack

- **Node.js 22 or newer** - required by WXT 0.21  
- **WXT 0.21** - MV3 extension framework. Vite is a direct dev dependency (WXT no longer bundles it). `web-ext` is not installed: `npm run dev` rebuilds the extension and does not launch a browser. Load `.output/chrome-mv3-dev` yourself. `giget` is pinned to 3.3.1 so the build tool does not install the vulnerable `tar` 6 line. `domutils` is overridden to `^4.1.2` because `linkedom` still depends on `htmlparser2` 10, which pins a vulnerable `domutils` 3 and only re-exports it.  
- **React 18** - popup, side panel, options  
- **TypeScript** - strict  
- **Tailwind CSS** - UI  
- **@mozilla/readability** - article extraction  
- **xAI Chat Completions** - BYOK analysis  

## Scripts

| Command | Purpose |
|---------|---------|
| `npm run dev` | Chrome dev build + reload. Does not open a browser (see Stack). |
| `npm run build` | Production Chrome build |
| `npm run compile` | `tsc --noEmit` |
| `npm run validate` | Vision + gold + version + score/calibration smokes |
| `npm run validate:score` | Production scoring, calibration, merge, gold-heuristic suite, heuristic pattern regressions |
| `npm run zip` | Store-ready Chrome zip (human CWS upload) |
| `npm run dev:firefox` | Firefox target |

## CI and GitHub releases

- `.github/workflows/ci.yml` runs `npm ci`, `npm run compile`, `npm run validate`, and `npm run build` on pull requests and pushes to `main`.
- `.github/workflows/release.yml` runs when a GitHub release is published. It builds the tagged commit and attaches `bias-noticer-<version>-chrome.zip` to the release. The tag must be `v<version>` and match `package.json`, or the workflow fails without attaching anything. It does not publish to the Chrome Web Store.

## Message protocol

See `lib/types.ts` → `MessageType`. All async handlers return `{ ok: true, data } | { ok: false, error }`.

## Letter grades & scoreboards

| Module | Role |
|--------|------|
| `lib/grades.ts` | Neutrality 0 - 100 → A+...F |
| `lib/grade-card.ts` | Local PNG/JPEG share cards (no network) |
| `lib/site-cache.ts` | `bn_site_*`, `bn_jour_*`, `bn_scan_history`; byline parse |
| Side panel **Outlets** tab | Dual scoreboard + clickable audit history |

See [GRADES.md](./GRADES.md) and the infographic under `docs/assets/infographic-letter-grades.*`.

## Testing highlights without Grok

1. Leave API key empty  
2. Open any long article  
3. Put on shades → heuristics + toast  
4. Or temporarily call `runHeuristicAnalysis` / inject `MOCK_ANALYSIS` from `lib/mock-analysis.ts`

## Content script safety

- Only wrap text nodes under article-like roots  
- Skip `script/style/textarea/contenteditable` and `.bn-ui`  
- `surroundContents` failures are skipped (no throw to page)  
- MutationObserver re-applies if SPA wipes marks  

## Prompt iteration

1. Edit `DEFAULT_SYSTEM_PROMPT` in `lib/prompt.ts`  
2. Or use Settings → Advanced custom lens  
3. Compare false positives on the same article with Conservative vs Thorough  

## Packaging checklist

- [ ] Bump version in `package.json` **and** `lib/version.ts` (WXT reads package.json)  
- [ ] `npm run validate` (includes `validate:version`)  
- [ ] Privacy policy URL live (`docs/site/privacy/` → jonbailey.xyz)  
- [ ] Icons 128/48/16  
- [ ] Screenshots  
- [ ] No secrets in zip  
- [ ] Human CWS upload - see [`store/CWS-DROP.md`](./store/CWS-DROP.md)  
- [ ] Publish a GitHub release tagged `v<version>` to attach the built zip  
