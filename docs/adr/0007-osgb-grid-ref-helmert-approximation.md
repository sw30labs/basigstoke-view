# 0007. OS grid references via Airy 1830 transverse Mercator and a 7-parameter Helmert approximation

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README promises "OS National Grid, properly … Not UTM wearing a costume."

## Decision

`src/geo.js` converts WGS84 to OSGB36 with the published 7-parameter Helmert transform, projects with the Airy 1830 transverse Mercator series, and formats a two-letter grid reference. The code comment states accuracy ~±5 m and calls it a Helmert approximation of OSTN15; the README describes it as a "Helmert 14-parameter OSTN15-transform approximation" (A-010). The status bar shows the cursor's grid reference live.

## Consequences

### Positive

- No dependency; good enough for a cursor read-out.

### Negative

- Not OSTN15-exact (metre-level error, per the code comment).
- From code reading, `osGridRef()` emits a four-letter prefix (500 km and 100 km letters) plus 10 km and 1 km digits, which does not match the README example "SU 85545 54120" or the standard two-letter OS format (A-010).

## Alternatives considered

Full OSTN15 grid-shift (needs the OS data file) — not adopted; the code says the formulas follow the Python `osgb` package.

## Evidence

- src/geo.js (wgs84ToOSGB, project, kmToGrid, osGridRef)
- src/main.js (mousemove -> #cursor-coords)
- README.md (OS National Grid)
- Commit 7f12b33
