# Architecture Decision Records

Retrospective ADRs for BASINGSTOKE·VIEW, written 2026-12-17 from a full read of `main` at b5454f6 (source, scripts, config, docs and git history; vendored `assets/satellite.es.js`, data files and PNG screenshots read by structure only). Rationale is only stated where the repo evidences it; anything inferred is logged in [../assumptions.md](../assumptions.md).

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence.

| # | Decision | Status |
|---|----------|--------|
| [0001](0001-single-town-fixed-origin.md) | Scope the console to one town with a hard-coded origin | Accepted (retrospective) |
| [0002](0002-no-build-vanilla-js-canvas-engine.md) | No build step: vanilla ES modules and a custom Canvas 2D renderer, no map library | Accepted (retrospective) |
| [0003](0003-local-stdlib-server-allowlisted-proxy.md) | Local stdlib Python server with an allowlisted CORS proxy bound to 127.0.0.1 | Accepted (retrospective) |
| [0004](0004-frozen-offline-data-snapshots.md) | Commit frozen offline data snapshots produced by one-time ingest scripts | Accepted (retrospective) |
| [0005](0005-local-enu-projection-preprojected.md) | Local equirectangular ENU projection, pre-projected once at boot | Accepted (retrospective) |
| [0006](0006-srtm-binary-grid-client-side-relief.md) | Terrain as a gzipped Float32 grid with client-side hillshade and marching-squares contours | Accepted (retrospective) |
| [0007](0007-osgb-grid-ref-helmert-approximation.md) | OS grid references via Airy 1830 transverse Mercator and a 7-parameter Helmert approximation | Accepted (retrospective) |
| [0008](0008-keyless-live-feeds-polling.md) | Keyless public live feeds polled on fixed intervals, failures tolerated silently | Accepted (retrospective) |
| [0009](0009-vendored-satellite-js-sgp4.md) | Vendor satellite-js v5 for in-browser SGP4, with an epoch-frozen catalogue | Accepted (retrospective) |
| [0010](0010-four-visual-modes-palette-table.md) | Four console modes driven by one palette table | Accepted (retrospective) |
| [0011](0011-rule-based-live-intel-fusion.md) | Rule-based "live intel fusion" with fixed thresholds | Accepted (retrospective) |
| [0012](0012-synthetic-traffic-flow-on-real-roads.md) | Label road traffic as a synthetic simulation on real geometry | Accepted (retrospective) |
| [0013](0013-curated-plus-osm-tall-structures.md) | Tall-structure layer from a hand-curated list plus OSM masts | Accepted (retrospective) |
| [0014](0014-headless-playwright-qa-and-screenshots.md) | Headless Playwright smoke check that also produces README screenshots | Accepted (retrospective) |
| [0015](0015-setup-and-run-launcher.md) | One-command launcher that only kills its own stale server | Accepted (retrospective) |

New decisions: add `NNNN-<slug>.md` with the next number and add a row here.
