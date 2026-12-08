# UX specification — CURRENT

## Entry points

- Root: primary analyzer, English interface.
- /ils-analysis/: legacy analyzer, same GP module and version, different controls.
- /ils/: educational overview; Localizer and Glide Path links open placeholders; Flight Analysis opens legacy analyzer.

## User flow

1. Open analyzer: airport waiting, runway/category unset, no file, empty aircraft datasets, GP datum unknown.
2. Select local CSV or KML via file input. Status shows analysis progress, then inferred runway, category (configured, not operational), and selected track/approach summary. No manual runway picker is implemented.
3. Review LOC lateral deviation and rollout. Root offers linked approach checkboxes if multiple passes; first is selected initially, at least one remains selected. Legacy dropdown chooses one pass.
4. Declare documented altitude type and reference, optional correction and uncertainty, basis when required. Apply reference; invalid or unknown settings show warning and suppress aircraft GP only. Never guess datum from filename or shape of trajectory.
5. Review main GP and linear zoom to 0.50 NM; tooltip gives height and vertical deviation. Reference lines are unverified, no compliance conclusion.
6. Root wheel over LOC/GP changes shared range in 1 NM steps between 1 and 10 (starts 5); legacy 5/10 NM buttons. LOC chart scales dynamically in root, fixed in legacy. Rollout always fixed ±50 m. No zoom/pan promise beyond implemented range.
7. New file resets altitude form; import failure clears chart data, displayed selection and status. Reload loses in-memory data. No login, save, export or cloud sync.

## Error states and limitations

Missing Position, insufficient points, malformed KML, no supported runway or FileReader error yield visible error and no displayed analysis; no stale plotted flight. Unknown altitude is not a failed LOC import. Non-ILS directions show no ILS envelope and GP unavailable. Filename may truncate; long status wraps. Do not infer successful certified measurement from success message.

## TARGET UX checks

Use clear source/units labels, keyboard/touch-operable range selection (wheel is currently desktop-dependent), accessible chart summaries, focus visibility, no horizontal page overflow at narrow widths. Do not promise unimplemented touch controls or accessibility conformance. Validate all four canvases and both routes on desktop/mobile. See [TESTING](TESTING.md).


## Incomplete approach handling (v1.1.18)

Incomplete Approach status reports nearest accepted point and qualifying ADS-B gap. If the selected initial approach has no points in the current range but has accepted points within 10 NM, widen to 10 NM. No interpolation; user can still change range.
