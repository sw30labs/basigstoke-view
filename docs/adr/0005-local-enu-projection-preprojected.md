# 0005. Local equirectangular ENU projection, pre-projected once at boot

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

With a single fixed origin (ADR-0001) and a ~20 km working area, a full map projection is unnecessary. TOP_IMPROVEMENTS.md records that projecting every vertex every frame cost measurable frame time.

## Decision

`toWorld(lon, lat)` maps to metres east/south of the origin with constant scale factors KX = 111320·cos(LAT0) and KY = 110574 (screen-down y). Since commit 2c91e04, all static GeoJSON, towers, cables and contour segments are converted once at boot into `geometry._p` arrays, and static draw functions use a fast `pxs()` path; only live data (flights, quakes, ISS) uses `px()` per frame.

## Consequences

### Positive

- About half the per-vertex arithmetic for static layers (claim in TOP_IMPROVEMENTS.md, not measured here).
- Simple maths that matches the radar and distance features.

### Negative

- Distortion grows with distance from Basingstoke; the same projection is used for coastlines and admin lines across the British Isles and for global quakes and the ISS ground track.
- The refactor dropped the satellite functions, restored a few minutes later in commit 38435d7; there are no automated tests to catch that kind of regression.

## Alternatives considered

Web Mercator or OSGB as the screen projection (not used). WebGL batching proposed as future work.

## Evidence

- src/geo.js (toWorld, KX, KY)
- src/main.js (projectFC, projectFCTowers, projectFCCables, projectContourENU, pxs, px)
- TOP_IMPROVEMENTS.md (Improvement 1)
- Commits 2c91e04, 38435d7
