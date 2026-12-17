# 0009. Vendor satellite-js v5 for in-browser SGP4, with an epoch-frozen catalogue

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README promises the next visible ISS pass "computed over your town" with real SGP4, not an embedded website.

## Decision

satellite-js v5.0.0 (MIT) is vendored as `assets/satellite.es.js` and imported as an ES module. At boot the app parses the frozen `tles.json` into satrecs, draws a ±48 min ISS ground track, and searches the next 48 h in 20 s steps for a pass above 10° elevation. The ISS TLE is refreshed live every 30 min through the proxy.

## Consequences

### Positive

- Real orbital mechanics offline; no npm.

### Negative

- From code reading (not executed), the integration looks broken in two places — see Q1/Q2 in the assumptions register: `lookAngles()` passes an ECF object where `ecfToLookAngles` expects a geodetic observer, and `satPos()` passes 6378.137 as the `gmst` argument of `eciToGeodetic` after already converting to ECF.
- Only the ISS is used; the other catalogue satellites only feed the SAT count chip.
- Vendored library must be updated by hand.

## Alternatives considered

Loading satellite-js from a CDN or npm (rejected by the no-build goal).

## Evidence

- assets/satellite.es.js (header; eciToGeodetic, ecfToLookAngles signatures)
- src/main.js (loadTles, satPos, groundTrack, lookAngles, refreshTlesLive)
- src/live.js (computePass)
- Commits 7f12b33, 38435d7
