# 0013. Tall-structure layer from a hand-curated list plus OSM masts

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README advertises curated UK giants (Emley Moor, Belmont, Winter Hill) drawn as height-scaled spikes.

## Decision

`fetch_data.py` merges a hard-coded `TOWERS` list (name, lat, lon, height, kind, note; `src: curated`) with OSM nodes tagged `tower:type` in a GB-wide box. The app draws curated items and anything ≥ 120 m as spikes, colour-coded above 250 m. One curated row is removed by filtering on a stray CJK character in its note.

## Consequences

### Positive

- Adds landmarks OSM height tags often miss.

### Negative

- Several curated rows look inaccurate or invented (for example "Skrdon Wood transmitting station", "London Watchtower One (under constr.)", "High Heathers Jorge radar site"), so the layer's provenance claim is weaker than the README's "every pixel is drawn from real data" (Q5).

## Alternatives considered

OSM only (not chosen).

## Evidence

- scripts/fetch_data.py (TOWERS, towers())
- src/main.js (drawTowerMarkers)
- README.md (Tall-structure layer)
- assets/data/towers.geojson (10,818 features)
- Commit 7f12b33
