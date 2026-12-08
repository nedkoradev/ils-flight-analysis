# Data model — CURRENT v1.1.18

No database or persistence schema. These are JavaScript records in memory, primarily defined by the inline scripts of both analyzers and [gp-analysis.js](../assets/gp-analysis.js).

## Input contracts

| CSV header (case-sensitive) | Internal field | Units / handling |
|---|---|---|
| Position (required) | lat, lon | Decimal degrees; quoted comma-separated latitude,longitude |
| Direction | direction | Degrees; assumed true course for comparison; absent null, malformed may be NaN |
| Altitude | altitude | Feet; reference/type not established by importer |
| Speed | speed | Displayed as knots; not used in detection |
| Callsign | callsign | Text, default empty |
| UTC | utc | Text; Date.parse used for gap detection; empty accepted |

Blank lines skipped, invalid/nonfinite position rows skipped, at least five parsed points required. The simple quote-aware parser is not a full CSV implementation; no explicit geographic bounds, timestamp sorting or full schema validation. Never interpret absent altitude as zero.

KML coordinates are longitude, latitude, optional altitude in metres, converted to feet by multiplying 3.280839895. Standard coordinates use whitespace-separated tuples; gx:coord uses spaces and pairs with when by index. Timestamped Point Placemark fallback may use altitude/heading/speed from description; description altitude treated as feet, speed as knots, without unit verification. KML records use callsign KML; missing values are null/empty. See [ILS-ALGORITHMS](ILS-ALGORITHMS.md) for ordering and selection details.

## Derived records

| Record | Fields |
|---|---|
| Runway | airport, city, runway, lat/lon (threshold), oppositeLat/oppositeLon, length/width (m), ils (boolean), category, frequency (MHz string or null), optional locLat/locLon, gpAngle (deg), thrElevFt, tchFt |
| Projected point | index (zero-based source array), source (raw record), x (NM positive before DTHR), y (m positive aircraft-right on landing course), headingDiff (deg or null) |
| Pass | start/end inclusive raw indices, near/far (NM when detected), runway, first/last (UTC strings); fallback full-file pass omits near/far |
| Track | final/rollout arrays of {x,y,source}; root also caches segment |
| Altitude declaration | type: unknown/geometric/barometric; reference: unknown/threshold/msl/manual; correctionM; basis (text); uncertaintyM (nonnegative or null) |
| GP point | x, y (converted height), aircraftHeightM, gpHeightM, gpDeviationM, rawAltitude (ft), heightM, datumOffsetM, correctionM, basis, uncertaintyM, type, reference, source |
| UI state | currentRange (NM), activeApproach (zero-based), root selectedApproaches (Set of indices), loadedTrackName |

## Coordinates and lifecycle

Spherical local tangent-plane approximation, radius 6,371,000 m; degree-to-radian conversion; 1 NM = 1852 m, 1 ft = 0.3048 m. DTHR is the configured threshold (x=0); negative x is down runway, y=0 is extended centreline. GP y denotes height, not lateral deviation. GP deviation is vertical difference at equal x, not perpendicular distance. No geoid model, datum transformation or terrain lookup.

New file replaces active analysis and resets declarations. Source points are retained for chart tooltips; no export or persistent storage. Do not commit source files; use synthetic fixtures with known units, datum and independent expected values. Specific airport reference values remain in code rather than duplicating coordinates here; source provenance/verification is outstanding.


## Incomplete approach handling (v1.1.18)

Runtime source points carry a transient trackGroup integer, incremented at >90 s or >3704 m discontinuities. Quality summaries contain closest accepted distance (NM), gap duration (s, unknown if unavailable), distance (m), and incomplete flag.
