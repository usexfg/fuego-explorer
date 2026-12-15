## [2026-12-15] Fuego brand dark re-theme

**Started**: 2026-12-15
**Agent**: Claude Sonnet 5.5 subagent
**Branch**: claude/elegant-clarke-1ok499
**Status**: DONE

| # | Task | Owner | Date | Status |
|---|------|-------|------|--------|
| 1 | Add :root token block (surfaces, borders, text, accent #c9a44c, firegold, positive/negative, radius, spacing) to css/themes/slim.css and route Bootstrap and slim.one.css colors through var(--*) | agent | 2026-12-15 | DONE |
| 2 | Remove Orbitron (@font-face, font-family, inline style, chart titleFontFamily) and delete orbitron-400/700.woff2 | agent | 2026-12-15 | DONE |
| 3 | Self-host IBM Plex Sans 400/500/600 and IBM Plex Mono 400/500 (TTF from fuego-valise/assets/fonts); drop unused Roboto, Open Sans, Montserrat, Lato WOFF2 files and Google font links | agent | 2026-12-15 | DONE |
| 4 | Dark component layer appended to css/themes/slim.one.css; IBM Plex Mono on hashes, heights, amounts, dashboard figures | agent | 2026-12-15 | DONE |
| 5 | Chart colors retuned to brand palette (colors only, no logic) | agent | 2026-12-15 | DONE |
| 6 | Light/Dark badge now switches gold and firegold accents on the same dark surfaces (JS unchanged) | agent | 2026-12-15 | DONE |

### Sign-off

| Check | Result |
|-------|--------|
| Build compiles | Static files only, no compile step |
| Tests pass | N/A; Playwright screenshots of index, dashboard, ledger pages show no CSS/font 404 or console errors beyond the offline API |
| All tasks done | Yes |
| No Orbitron or googleapis strings | grep -ri finds none outside this changelog |

## [2026-12-11] Wave 5a: Self-host Google Fonts

**Started**: 2026-12-11
**Agent**: Claude Sonnet 4.6 subagent
**Branch**: claude/elegant-clarke-1ok499
**Status**: DONE

| # | Task | Owner | Date | Status |
|---|------|-------|------|--------|
| 1 | Download 34 WOFF2 font files (latin + latin-ext subsets) for Roboto/Open Sans/Montserrat/Lato/Orbitron from fonts.gstatic.com | agent | 2026-12-11 | DONE |
| 2 | Create css/fonts/ directory and place downloaded WOFF2 files | agent | 2026-12-11 | DONE |
| 3 | Replace 5 Google Fonts @import CDN URLs with local @font-face rules in css/themes/slim.css | agent | 2026-12-11 | DONE |

### Sign-off

| Check | Result |
|-------|--------|
| Build compiles | Static files only — no compile step |
| Tests pass | N/A |
| All tasks done | Yes |
| No @import google fonts remaining | Verified: grep finds no googleapis.com in slim.css |
| Local font files present | 34 WOFF2 files in css/fonts/ |
| OKOC gates applied | GATE-1: n/a (no security/migration), GATE-2: this entry, GATE-3: latin+latin-ext subset assumption stated, GATE-4: grep verification run |
