# 0012. Label road traffic as a synthetic simulation on real geometry

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

There is no keyless live road-traffic feed; the README still wants moving traffic for the console feel.

## Decision

`drawFlowSim()` seeds random dots (10 per motorway segment, 5 otherwise) moving at random speeds along real OSM geometry of M3, M4, A30, A33, A34 and A3, and the UI labels the layer "Road flow sim". The README calls it "Synthetic traffic flow".

## Consequences

### Positive

- Honest labelling: users are told it is simulated.

### Negative

- `loop()` only redraws when `state.dirty` is set, and only interaction (pan, zoom, resize, tab or layer change) sets it, so the flow dots — and from the same reading, live aircraft, quakes and the ISS marker on the main map — appear to update only when the user interacts (A-012).

## Alternatives considered

A live traffic API (would need keys).

## Evidence

- src/main.js (drawFlowSim, loop)
- index.html (data-layer="trafficflow")
- README.md (Synthetic traffic flow)
- Commit 7f12b33
