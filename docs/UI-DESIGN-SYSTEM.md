# UI design system

CURRENT: both analyzer pages use inline CSS and shared [gp-controls.css](../assets/gp-controls.css). The educational [ILS overview](../ils/index.html) has its own dark hero and engineering-reference layout. No component library or global design-token file. Values below document existing styles, not a redesign.

| Role | Current value |
|---|---|
| Analyzer background / text | #f4f7fb / #10233f |
| Header | gradient #071b30 → #104571 |
| Card / border | #fff / #dbe8f4 |
| Heading / secondary text | #0b315a / #52677c |
| Primary action | #0874d1 (hover #075ca5) |
| Category badge / no ILS | #143b66 / #777 |
| Success / error | #087b37 / #b42318 |
| Altitude warning / focus | #fff4d6 / #5ab6ff |
| Track strip | #eaf4ff / #25486b |
| Educational navy / blue / cyan | #041524 / #1687e8 / #64c9ff |

Typeface Arial/sans-serif; educational subpages Arial/Helvetica Neue. Header 30 px (24 px under 760 px), chart titles 25 px, GP zoom 20 px, status and controls 12–14 px. Analyzer max container 1500 px, 24 px padding; cards 15 px radius, 20 px padding, 22 px bottom margin. Primary buttons 8 px radius; form controls 6 px.

## Graph conventions

Actual samples: blue #0874d1 solid line and visible dots. Nominal reference: dashed red #d7263d. Positive/upper: dashed orange #ff7a00; negative/lower: dashed green #18a448. Runway grey #777 with white dashed centreline; GP baseline #555. Legend below each chart; explicit units and directional signs, not color alone. No animation; linear physical axes. Root approach palette cycles blue, #e55340, #16a085, #8b5cf6, #d08a13, #cc3f91, #367c4a, #5768b4, #a45527, #12a4b6, #b33b48, #56677a. Use same pass color across charts, never imply pass/fail from color.

LOC and main GP canvas wrappers 480 px high; zoom 360 px; rollout 420 px. At ≤700 px main wrappers 400 px. At ≤760 px header and upload controls adapt, form wraps, approach chips can scroll horizontally. Shared form prevents overflow; visible focus and live status for upload and altitude feedback.

## TARGET for changes

Reuse existing styles and chart semantics; do not silently change scales, signs, references or units. Preserve readable legend and status at 320, 390, 768 and 1440 CSS px, keyboard focus, accessible labels and non-color identification. Aim for WCAG 2.2 AA; no claim of audited compliance. Do not add unused CSS or redesign legacy/educational pages as incidental work. See [UX](UX-SPECIFICATION.md) and [components](UI-COMPONENTS.md).


## Incomplete approach handling (v1.1.18)

Partial data warnings use the existing wrapping analysis status region; gap segments are not drawn. Reference lines remain unchanged.
