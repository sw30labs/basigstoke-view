# 0004. Commit frozen offline data snapshots produced by one-time ingest scripts

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The app needs terrain, roads, rail, POIs, water, land use, coastline, admin lines, tall structures, submarine cables and a satellite catalogue. Fetching these live on every load would be slow and rate-limited (the ingest code already backs off on Overpass 429s).

## Decision

Static layers are produced once by `scripts/fetch_data.py` (SRTM via AWS elevation-tiles-prod, OSM via rotating public Overpass endpoints with an 8 s gap, Natural Earth 10m via GitHub with OSM fallbacks) and `scripts/build_tles.py` (CelesTrak groups), then committed under `assets/data/` (~16 MB). The README calls them "snapshots — refresh anytime"; `setup_and_run.sh rebuild-data|rebuild-tles` wraps the refresh. Geometry is rounded to 5 decimal places (4 for coast/admin) and coastline/admin lines are Douglas-Peucker simplified.

## Consequences

### Positive

- Instant, offline-capable static layers; no keys.
- Reproducible in principle from public sources.

### Negative

- Snapshots age silently (TLE epoch 2026-08-29).
- Several committed files are not produced by any script in the repo: `cables.geo.json` (listed in the fetch_data docstring but no function writes it), `marine.json`, `regions.json`, `retail.raw.json`, `food_pubs.raw.json` (A-003).
- Four of those files (marine, regions, retail.raw, food_pubs.raw — about 2.7 MB) are not loaded by the app (A-004).
- `build_tles.py` lists 11 groups but the committed `tles.json` has 7 GROUP headers; README says ~11,700 sats while the script docstring says ~600 (A-005).

## Alternatives considered

Live tile/vector services (rejected implicitly by the no-keys goal). TOP_IMPROVEMENTS.md proposes a Service Worker + IndexedDB cache and progressive TLE refresh as future work.

## Evidence

- scripts/fetch_data.py
- scripts/build_tles.py
- assets/data/* (structure only)
- setup_and_run.sh (rebuild-data, rebuild-tles)
- README.md (Rebuilding the frozen layers, Data provenance)
- Commit 7f12b33
