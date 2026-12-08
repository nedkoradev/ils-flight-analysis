# ILS algorithms — implemented baseline v1.1.18

Source: [main analyzer](../index.html), [legacy analyzer](../ils-analysis/index.html), [shared GP module](../assets/gp-analysis.js). This is a description of code, not an operational procedure or a verified aeronautical reference. No formulas were modified. Data fields and units: [DATA-MODEL](DATA-MODEL.md).

## 1. Import

- FileReader.readAsText; extension kml selects KML, otherwise CSV. CSV preserves input order, simple comma parsing respecting quoted values, finite position required and at least five usable rows.
- KML DOMParser rejects malformed XML. Collect each coordinates block separately (not limited to LineString); collect gx:coord as one sequence and match when by index. Use the longest candidate. If missing or under five points, try timestamped Point Placemarks, sorting that fallback by Date.parse(utc). KML coordinates altitude is metres; description fallback assumes feet. Reject missing or under-five-point track before deduplication.
- Remove consecutive positions at distance ≤0.5 m, derive missing headings from adjacent bearings. Dedup may reduce count below five without a second explicit minimum validation. Multiple gx tracks may be combined; altitudeMode is not resolved. In the no-pass fallback only, orientKMLTrack checks median x changes in a near-approach corridor (previous x 0–10 NM, |y| <2500 m; next x −0.5–10 NM); positive median reverses order and recomputes headings. This occurs after runway selection, not a general reversal guarantee.

## 2. Geometry

Let threshold latitude/longitude be φ₀, λ₀; use radians and R=6,371,000 m. runwayCourse C is initial spherical bearing from threshold to opposite threshold (true north clockwise), not magnetic heading or a published LOC bearing. distanceMetres uses haversine; headingDifference uses shortest circular angular distance.

```text
N = R (φ − φ₀)
E = R cos(φ₀) (λ − λ₀)
x = −(E sin C + N cos C) / 1852      [NM]
y = E cos C − N sin C                [m]
```

Thus positive x is before DTHR, negative x is on/after threshold; positive y is right viewed in landing direction. Chart x direction is reversed when 0 < C < 180 degrees, without changing signs. Configuration is hardcoded RUNWAYS (threshold/opposite threshold, dimensions, ILS flag, optional LOC coordinates, angle, threshold elevation, TCH); not live surveyed or AIP-verified. Root has LOC coordinates for all five ILS directions; legacy only for Sofia 27, with length fallback for the others. No operational category, frequency or availability verification is implied.

## 3. Runway and separate passes

processFlight first calls findApproachPasses on each configured direction and selects the one with most detected passes (ties follow array order). If none, evaluateRunway scores each direction and takes the lowest finite score:

- minD = minimum haversine distance to threshold; finalCount counts points 0–12 NM, |y| ≤2000 m; aligned counts those with finite direction and heading difference ≤35°; avg is mean heading difference (180° if unavailable).
- Reject minD >10,000 m, finalCount <3, or at least three heading observations with avg >70°. Score = minD/100 + avg×4 − aligned×8 − finalCount×2.

findApproachPasses:
1. Candidate points satisfy −0.35 ≤ x ≤10.5 NM, |y| ≤ max(250,120+115x) m and headingDiff null or ≤40°.
2. End current segment on x increase >0.32 NM versus previous valid point, timestamp gap >90 s (both parseable), three consecutive misses, or end of array.
3. Keep segments with ≥5 accepted points, min x ≤0.7 NM, max x ≥1 NM and span ≥1 NM. Expand inclusive indices by two points each side, clamped to file.
4. Merge consecutive expanded segments when next start ≤ previous end+2; update end, near/far and last. This can unintentionally merge timestamp-separated adjacent passes.
5. If still no detected pass after runway selection and optional reversal, use one full-file segment. This is fallback, not proof of landing.

One runway direction per file, not multi-airport classification. Off-axis, sparse, reversed or unusual trajectories may be missed or misclassified.

## 4. Track extraction

findLandingIndex selects threshold crossing (previous x≥0, next x<0), with mean absolute lateral offset <1000 m, minimizing mean offset + |Δx|×50. Otherwise closest candidate within |x|≤0.75 NM and |y|≤1000 m minimizes |x|×1852+|y|.

buildFinalTrack walks backwards from landing index until x>10.5 NM; skips x<−0.3; accepts |y|≤120+60 max(0,x) metres, headingDiff null or ≤25° (x≤2), ≤35° (x≤5), else ≤50°, and x≥last accepted x−0.3. Stops after five consecutive rejected points; reverses result to input order. If fewer than three final points, fallback keeps segment points 0–10.5 NM within 120+60x m and headingDiff null or ≤50°. No interpolation to threshold, smoothing, resampling or fitted track.

buildRolloutTrack starts at landing index; accepts −(length/1852+0.03)≤x≤0.05 NM and |y|≤width/2. After first accepted point, stops on first lateral exit or two longitudinal misses. No taxiway geometry or touchdown detector; approximate runway box only, and segmentation can truncate rollout.

## 5. Localizer geometric comparison

LOC plotted y is lateral offset relative to extended runway centreline, with zero nominal reference. Internal threshold reference T: 3 m (CAT III), 7.5 m (CAT II), 10.5 m (CAT I). L is absolute projected longitudinal distance from LOC coordinate to threshold in metres, when finite and positive, otherwise runway length. At x NM, draw ±T( L + 1852x )/L from x=0 to selected range (201 samples). For non-ILS, reference envelopes absent.

These are the existing geometric visualization constants, not verified regulatory tolerance or a DDM measurement. No conversion between ADS-B offset and measured modulation or full-scale receiver deflection. Root auto-expands y from ±50 m using visible selected points (half-range = ceil(1.1×max|y|/10)×10 if max>50); legacy ±100 m fixed. Display may exclude filtered deviations.

## 6. Glide Path

Shared pure functions geometry, nominalHeight, validate, aircraftHeight, analyzePoint. Require finite 0<θ<10° and TCH>0; existing configured GP angle 3°, TCH 50 ft =15.24 m. Convert degrees to radians.

```text
tchM = tchFt × 0.3048
slope = tan(θ)
originNM = tchM / (1852 × slope)
nominalHeight(x) = tchM + 1852 × x × slope
rawM = altitudeFt × 0.3048
datumOffsetM = −thrElevFt × 0.3048 (MSL only); otherwise 0
aircraftHeightM = rawM + datumOffsetM + correctionM
gpDeviationM = aircraftHeightM − nominalHeight(x)
```

x=−originNM is a virtual straight-line zero-height intersection after DTHR, **not GP antenna position**. GP deviation is vertical, not angular or normal-to-path. Reference lines use same origin with angles 0.76θ and 1.24θ: max(0,(x+originNM)×1852×tan(angle)); nominal and envelopes sampled at 241 positions. Runway baseline y=0 from −originNM to threshold; flat model. Constants are unverified geometric references. Main and zoom use linear physical axes, zoom filters the same datasets at x≤0.50 NM. Aircraft GP only for 0≤x≤selected range, finite raw altitude, defined GP and validated declaration. Root computes separately per selected pass; legacy only active pass.

### Datum guardrails

Unknown type/reference suppresses aircraft GP tracks; LOC remains. Geometric/documented threshold height needs no subtraction; MSL must match configured threshold vertical datum. Ellipsoidal height is not MSL. Manual total conversion requires documented basis even for zero correction, and is mandatory for barometric input. Nonzero correction requires basis; optional finite nonnegative uncertainty retained, null means unknown. No automatic median fitting, weather/geoid conversion, altitudeMode normalization, calibration or uncertainty propagation. Declarations apply to all passes in current file only, reset on import. Mixed datums require external normalization. Constant offsets must remain visible.

## 7. Accuracy, sources and limits

Code uses an approximate spherical local frame rather than survey-grade geodesy; errors can come from source latency, sampling, quantization, GNSS/barometric altitude, receiver quality, datum mismatch, heading conventions, antenna/aircraft position and threshold/configuration uncertainty. No measured error budget, confidence level, ICAO compliance proof, independent facility calibration or integrity claim. Plot lines connect recorded samples; missing points may hide excursions. Unit test tolerances measure synthetic numerical consistency only, not real-world accuracy.

Authoritative verification belongs in a separate review using authorized, effective-date public AIP threshold/elevation/course/ILS parameters, published data provider format and datum documentation, and applicable ICAO Annex 10 / Doc 8071 flight inspection criteria. These references are verification targets, not sources already validated by the code. Do not reproduce restricted material or assume a displayed category equals current operational status.

This tool analyzes aircraft trajectories, **not ILS signal-in-space** (DDM, SDM, field strength, coverage, monitoring, continuity or certified facility performance). It cannot replace approved flight inspection equipment, procedures, licensed personnel and an authorized decision. Do not use for navigation, operational clearance, safety decisions or declaring ILS compliance.


## Incomplete approach handling (v1.1.18)

Data-quality guard: consecutive samples separated by >90 seconds (when known) or >3704 m are discontinuous. Threshold crossings over such gaps are rejected; the near-threshold fallback is suppressed for a plausible gapped crossing. Final/rollout extraction stops at gaps; fallback retains measured points only. Aircraft chart segments spanning a gap are hidden. Incomplete approach is flagged for absent accepted points within 10 NM, closest accepted point >0.7 NM, or a qualifying gap in the approach corridor. These are exploratory heuristics, not ILS standards.
