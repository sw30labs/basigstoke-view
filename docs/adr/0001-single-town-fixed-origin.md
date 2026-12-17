# 0001. Scope the console to one town with a hard-coded origin

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README frames the project as gods-eye-view "inverted": instead of the whole Earth, everything about one place. Every module needs a reference point for projection, distances, bearings, weather queries and the radar centre.

## Decision

The app is permanently centred on Basingstoke town centre. The origin is a pair of constants (LAT0 = 51.2637, LON0 = -1.0909) duplicated in `src/geo.js` and `scripts/fetch_data.py`, and repeated as literals in the Open-Meteo URL in `src/live.js`. Bounding boxes for ingest (ROAD_BBOX, RAIL_BBOX, PLACE_BBOX), the OpenSky query box, the 120 km radar range, the station-distance table and the GOTO list are all Basingstoke-specific constants.

## Consequences

### Positive

- Simple: no location picker, geocoding or per-user config.
- All projection maths can use a local tangent-plane approximation (ADR-0005).

### Negative

- Re-pointing the app at another town means editing constants in at least three files plus re-running the ingest.
- The origin is duplicated rather than shared, so the copies can drift.

## Alternatives considered

Not documented. A configurable origin or a global map library (as in gods-eye-view) are the obvious alternatives; the README explicitly positions the project against the global approach.

## Evidence

- README.md (intro, "inverted")
- src/geo.js (LAT0, LON0)
- scripts/fetch_data.py (LAT0, LON0, *_BBOX)
- src/live.js (LOC box, Open-Meteo URL)
- src/main.js (GOTOS, hubDistanceTable, RANGE = 120000)
- Commit 7f12b33
