# 0002. No build step: vanilla ES modules and a custom Canvas 2D renderer, no map library

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README states "The entire app is a custom canvas engine — no Cesium, no Leaflet, no map library" and "No build step, no npm install, no API keys."

## Decision

The front end is plain HTML/CSS plus four ES modules (`src/main.js`, `geo.js`, `terrain.js`, `live.js`) loaded with `<script type="module">`. All drawing (relief, contours, vectors, live tracks, radar PPI) uses the Canvas 2D API with an explicit dirty flag and a requestAnimationFrame loop. The only third-party JS is a vendored copy of satellite-js (ADR-0009). Fonts come from Google Fonts at runtime.

## Consequences

### Positive

- Zero toolchain: `python3 server.py` is the whole install.
- Full control over rendering and look (CRT console aesthetic).

### Negative

- Every map feature (culling, labels, hit-testing, LOD) has to be hand-written; TOP_IMPROVEMENTS.md already lists WebGL, R-tree culling, LOD and tile dirty-tracking as needed work.
- `main.js` is a single ~950-line module mixing state, rendering, interaction and panels.
- Google Fonts is an external runtime dependency despite the "zero tracking" claim (see A-008).

## Alternatives considered

Cesium, Leaflet or another map library (named and rejected in the README). A WebGL2 renderer is proposed as future work in TOP_IMPROVEMENTS.md, not adopted.

## Evidence

- README.md ("no Cesium, no Leaflet", "No build step")
- index.html
- src/main.js (loop, draw, state.dirty)
- TOP_IMPROVEMENTS.md (Area 1)
- Commit 7f12b33
