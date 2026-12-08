# Project context

**Baseline:** v1.1.17, reviewed against main commit `1e023b8ec0aead11153f604ad49632f922707563` (2026-12-06 review). This branch prepares v1.1.18; deployment is not implied.

## Purpose and scope

A lightweight browser tool for retrospective comparison of recorded aircraft approach geometry with nominal runway/ILS references; educational and exploratory use only. It is not a certified flight inspection system, navigation aid monitor, or operational decision tool.

## Implemented

- Static GitHub Pages application, no login, backend, cloud database, or mandatory build.
- CSV/KML import, local projection, heuristic runway/pass detection, LOC lateral plot, GP profile and threshold zoom, runway rollout.
- Eight configured directions at Sofia, Plovdiv, Varna and Burgas; ILS configuration in five directions. No live AIP/NOTAM/ATIS feed; the configured values are unverified.
- Root analyzer supports multiple selected passes, linked checkboxes and 1–10 NM wheel range. Legacy analyzer selects one pass and uses 5/10 NM buttons.
- Explicit per-file altitude reference and correction metadata; LOC independent of altitude readiness; no automatic GP fitting.
- Educational ILS overview and two placeholder technical pages.
- Node mathematical and Playwright browser regression suites; GitHub Actions on PR and main pushes.

## TARGET backlog (not implemented or committed by this document)

| Priority | Work | Acceptance evidence |
|---|---|---|
| P0 | Independently validate public runway/DTHR, LOC, TCH, GP and elevation data against authorized authoritative revisions | Document provenance, effective dates, uncertainty, dual review |
| P0 | Review altitudeMode, mixed datum, malformed records and coordinate range validation | Explicit rejection or normalization; synthetic KML/CSV regressions |
| P1 | Fix adjacent-pass merging and review reverse KML and mixed-runway detection | Timestamp-only, adjacent passes, opposite direction tests |
| P1 | Reduce duplicated parsing/detection and harmonize references without silent legacy changes | Both routes pass regression; intentional behavior differences documented |
| P1 | Expand LOC, rollout, KML and UI tests | Independent synthetic expected values, edge cases and viewport checks |
| P2 | Improve accessible chart summaries, keyboard/touch range controls and educational subpages | Reviewed UX and browser checks |
| P2 | Assess historical public ATIS/approach metadata and additional airport support | Authorized source, provenance, privacy and separate approval |

Do not treat these as implementation authorization. Known gaps are detailed in [ILS-ALGORITHMS](docs/ILS-ALGORITHMS.md) and [TESTING](docs/TESTING.md).


## Incomplete approach handling (v1.1.18)

v1.1.18 adds incomplete-approach warnings, automatic 10 NM range for otherwise empty partial traces, and gap-aware threshold-crossing and rendering guards. No ILS tolerance or GP formula change.
