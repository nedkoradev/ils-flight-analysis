# Testing and regression

## CURRENT automated suites

Prerequisites: Node.js 22+ (CI 22), npm, Chromium/Playwright, reachable Chart.js CDN. Run from repository root:

```sh
npm ci
npm test
npx playwright install --with-deps chromium
npm run test:browser
```

Browser harness starts its own loopback HTTP server. CHROMIUM_PATH overrides executable; otherwise /usr/bin/chromium if present or Playwright's Chromium. Inherited HTTPS_PROXY is used with local bypass and normal TLS verification. Do not disable TLS to pass tests.

| Suite | Coverage |
|---|---|
| [gp-analysis.test.cjs](../tests/gp-analysis.test.cjs), 14 cases | RWY 09/27 synthetic nominal and ±15 m across 0–10 NM; MSL subtraction, unknown datum/type, manual barometric conversion, required basis, invalid finite values, configured TCH and virtual origin |
| [browser.cjs](../tests/browser.cjs) | Both routes and v1.1.18 badge; 12 synthetic single-approach uploads, GP/zoom consistency, LOC with unknown datum, correction/uncertainty and missing basis; two multi-pass uploads, root overlay and legacy switch; invalid CSV/KML, no stale chart data, width 390 px, no uncaught page errors |
| [tests.yml](../.github/workflows/tests.yml) | Regression tests on pull_request and main push: Node 22, npm ci, unit, Chromium install, browser |

Synthetic tolerance 1e-9 m for unit offsets and 1e-5 m for browser fixture deviations verifies arithmetic, not field accuracy. Browser synthetic trajectories generated using configured runway frame are not independent surveys. No dedicated comprehensive successful KML suite, LOC numeric suite, rollout suite, accessibility audit or real flight validation is present.

## Manual / additional regression checklist (not automated unless above)

| Test | Expected |
|---|---|
| Both routes, valid synthetic CSV and KML (coordinates, gx:Track, timestamped Placemark) | Correct parser, inferred runway, file status, expected retained points |
| Synthetic opposite directions and off-centre points | Right/left signs stable, correct axis orientation |
| Nominal GP and known vertical offsets, MSL/manual/unknown | Expected heights and unchanged offsets, no automatic fitting |
| Invalid datum, missing basis, missing altitude, non-ILS | No unsupported GP aircraft curves; LOC available for valid data |
| Separate approaches, adjacent passes, >90 s gap | Preserve overlays/selection; timestamp-only merge is known gap, not a passing requirement yet |
| Range changes and rollout exit | Root 1–10, legacy 5/10, correct labels, scale and runway bounds |
| New import, bad file after valid import | Reset reference; no stale plotted flight |
| Keyboard, focus, long filename, narrow screens 320/390/768/1440 | Usable controls and no page overflow; document any gap |
| Educational routes | Links and placeholders load; no claim of completed subpages |

Only synthetic/public authorized data. Never add real operational trajectories, screenshots or logs containing sensitive information. For math changes use independently calculated fixtures, under separate review. For docs-only verify Markdown paths, facts, unchanged runtime and badge, and run existing suites if requested. Record exact head SHA and results; do not treat missing/failed CI as pass.


## Incomplete approach handling (v1.1.18)

Added synthetic timestamped KML regression on both routes: 252-second discontinuity, eight accepted LOC points at 8–10 NM, automatic 10 NM range, suppressed fabricated threshold crossing/rollout and unknown-datum GP, transparent gap segment.
