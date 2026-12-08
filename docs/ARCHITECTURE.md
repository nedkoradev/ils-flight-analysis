# Architecture — CURRENT v1.1.18

Static HTML, inline CSS and vanilla JavaScript; Chart.js 4.4.7 loaded from jsDelivr on both analyzers. No application bundler, server API, Firebase, authentication, persistence or service worker. npm is for development tests only.

| Path | Responsibility |
|---|---|
| [index.html](../index.html) | Main analyzer: runway config, CSV/KML import, detection, projection, selection, chart creation/update and styling |
| [ils-analysis/index.html](../ils-analysis/index.html) | Legacy analyzer: similar inline pipeline but one selected approach and fixed range buttons; some LOC reference coordinates differ |
| [assets/gp-analysis.js](../assets/gp-analysis.js) | Pure GP geometry, validation, altitude conversion and point analysis; CommonJS for Node, global GPAnalysis for browser |
| [assets/gp-controls.js](../assets/gp-controls.js) | Shared altitude form; updates page-owned altitudeSettings and calls refreshAltitudeMessage/updateDisplay |
| [assets/gp-controls.css](../assets/gp-controls.css) | Shared form, status, responsive constraints |
| [assets/version.js](../assets/version.js) | ILS_VERSION and data-app-version badges |
| [ils/index.html](../ils/index.html) | Static educational ILS overview and links |
| [ils/localizer/index.html](../ils/localizer/index.html), [ils/glide-path/index.html](../ils/glide-path/index.html) | Educational placeholders, not analyzers |
| [tests/](../tests/) | Node and Chromium regression tests |
| [.github/workflows/tests.yml](../.github/workflows/tests.yml) | Regression tests workflow |

## Runtime pipeline

```mermaid
flowchart TD
  F[Local file] --> P[FileReader and CSV/KML parser]
  P --> R[Runway and pass heuristics]
  R --> T[Projection and track filters]
  T --> L[LOC and rollout charts]
  T --> G[Shared GPAnalysis]
  A[Altitude form] --> G
  G --> V[GP profile and zoom]
```

Each page owns transient globals (rawFlightPoints, detectedRunway, approaches, finalTrack, rolloutTrack, altitudeSettings). Root caches approachTracks and selectedApproaches; legacy builds tracks when selection changes. Both call GPAnalysis for each valid altitude point, render Chart.js datasets and update status. Chart ranges/selection change visibility, not source geometry. A new file resets altitude declarations; failure clears displayed datasets and visible selection.

Reference values are embedded separately in RUNWAYS arrays; there is no central airport registry. The legacy route lacks some root LOC coordinates, so reference envelopes may differ. No new module is implied by this documentation.

## Boundaries

Local file parsing is in memory; the Pages host serves app files and the external CDN delivers executable Chart.js. No upload service. See [SECURITY-PRIVACY](SECURITY-PRIVACY.md). Future shared import/projection extraction should preserve independent regression fixtures, both routes and error behavior; it is not part of this baseline.


## Incomplete approach handling (v1.1.18)

Both analyzer entry points implement gap-aware extraction and chart segment styling; per-approach quality summaries remain in memory and do not alter GP geometry.
