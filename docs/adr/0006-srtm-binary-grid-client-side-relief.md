# 0006. Terrain as a gzipped Float32 grid with client-side hillshade and marching-squares contours

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README stresses "Real terrain, not a basemap" and that contours are extracted in the browser.

## Decision

`fetch_data.py terrain()` samples AWS SRTM z12 GeoTIFF tiles (nearest cell, needs rasterio) onto a ~120 m grid over a 20×20 km box and writes `terrain.bin.gz`: a 24-byte little-endian header (nx, ny as u32; latmax, lonmin, dlat, dlon as f32) followed by nx·ny Float32 heights (committed grid 168×167). The browser gunzips it with `DecompressionStream`, validates the sample count, renders a Lambertian hillshade with a per-mode palette into one offscreen canvas per mode, and builds 20 m contours with marching squares at boot.

## Consequences

### Positive

- 26 KB terrain asset; no tile server.
- Hillshade and contours stay consistent with the same DEM.

### Negative

- Relief is precomputed per mode at boot (four full-grid pixel loops).
- Nearest-cell resampling, not averaging.
- `DecompressionStream` limits browser support to modern engines.
- README says "10 m contour lines" while the code builds 20 m contours (A-009).

## Alternatives considered

Pre-rendered hillshade images or a terrain tile service (not used). A WebGL fragment-shader hillshade is proposed in TOP_IMPROVEMENTS.md.

## Evidence

- scripts/fetch_data.py (terrain, struct.pack)
- src/terrain.js (loadTerrain header comment, reliefCanvas, contours)
- src/main.js (boot: contours(20), relief per mode)
- README.md (Real terrain)
- Commit 7f12b33
