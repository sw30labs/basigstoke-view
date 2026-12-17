# 0010. Four console modes driven by one palette table

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README sells "one town, four lenses": TACTICAL, RELIEF, RADAR and NIGHT OPS.

## Decision

A `MODES` object holds colours per mode and `palFactory(mode)` gives a hypsometric palette for the hillshade. Mode tabs switch `state.mode` and mark the scene dirty; RADAR additionally shows a separate 560×560 PPI canvas with a 4 s sweep, 120 km range rings, motorway/trunk hints and sweep-synchronised flight blips.

## Consequences

### Positive

- Adding a mode is mostly data.
- Night mode preserves dark adaptation (stated design intent in README).

### Negative

- Radar PPI maths is inline in `drawRadar()`; from code reading, flight blips and road hints use a south-positive y and look mirrored north–south relative to the ISS marker (Q3).

## Alternatives considered

Not documented.

## Evidence

- src/main.js (MODES, palFactory, drawRadar, tab handlers)
- index.html (#mode-tabs, #radarbox)
- styles.css
- README.md
- Commit 7f12b33
