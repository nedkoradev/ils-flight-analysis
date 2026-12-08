# UI component inventory — CURRENT

Sources: both analyzer HTML files, shared altitude controls and version script.

| Component / selector | Behavior |
|---|---|
| Header, [data-app-version] | Shared runtime badge from version.js; not duplicated literals |
| .topbar / #airportLabel / #runwayLabel / #catLabel | Inferred runway, configured CAT or NO ILS |
| #fileInput / .file-picker-button (root) | CSV/KML file chooser; root styled label and hidden input, legacy native control |
| #selectedFileName (root), #fileInfo | Filename and import summary; fileInfo hidden by dashboard CSS |
| #status | Live status: analyzing/success/error |
| #trackStrip | File, selected pass(es), runway, timestamps; legacy also retained point counts |
| [data-approach-controls] (root) | Four synchronized checkbox bars with pass colors; hidden when <2 passes, cannot deselect last |
| #approachPicker / #approachSelect (legacy) | Single-pass dropdown; hidden when <2 passes |
| [data-range-indicator] / LOC+GP wheel (root) | Shared 1–10 NM view, no separate range buttons |
| #btn5 / #btn10 (legacy) | Active 5/10 NM button controls |
| #altitudeControls / #altitudeForm | Shared type, reference, correction, basis, uncertainty, Apply reference |
| #altitudeMessage / #gpCorrection | Readiness, metadata and explicit uncertainty warnings |
| #finalChart | Lateral offset vs NM before DTHR, centreline and optional geometric reference |
| #gpChart / #gpZoomChart | Converted height vs NM relative to DTHR, nominal and upper/lower lines, shared data |
| #rolloutChart / runwayPlugin | Aircraft movement, runway box, centreline, threshold marker |
| .note | Explanatory chart caveats and counts |
| Educational nav / cards / diagram / links | Static ILS overview, links to placeholder and flight analysis pages |

Tooltips LOC/rollout: absolute lateral metres + CENTER (≤0.5 m)/RIGHT/LEFT, optional speed, heading, UTC. GP: distance, converted height, nominal and vertical delta (zoom omits nominal), optional UTC on main chart. No active geometry modal in analyzer markup despite residual CSS; don't document unused classes as features.

Future changes should retain control IDs used by tests or update tests together. Reuse styles and shared form rather than duplicating behavior. See [design system](UI-DESIGN-SYSTEM.md).


## Incomplete approach handling (v1.1.18)

The existing status region displays Incomplete Approach and gap/coverage details; no new dialog. Aircraft segments across large gaps are transparent.
