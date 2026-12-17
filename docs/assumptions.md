# Assumptions register

Assumptions made while writing the retrospective ADRs on 2026-12-17 (reviewed commit b5454f6). Items marked "from code reading" were not executed.

| ID | Assumption | Why it was needed | Evidence / source | How to verify | Confidence | Status |
|----|------------|-------------------|-------------------|---------------|------------|--------|
| A-001 | The single-town scope and "no map library / no build" choices were deliberate design goals, not accidents of a quick prototype. | ADR-0001, ADR-0002 rationale | README.md intro and Architecture | Ask Pedro | high | open |
| A-002 | All six commits were made in one session on 2026-09-17 (19:31–20:10 -04:00) and the repo has not been touched since; inferred to be a finished prototype rather than active work. | Status framing of all ADRs | git log | Ask Pedro whether it is still maintained | high | open |
| A-003 | `cables.geo.json`, `marine.json`, `regions.json`, `retail.raw.json` and `food_pubs.raw.json` were produced outside this repo (by hand or by a script not committed). | ADR-0004 provenance | scripts/fetch_data.py has no writer for them; initial commit 7f12b33 adds them | Ask Pedro / search other repos | high | open |
| A-004 | `marine.json`, `regions.json`, `retail.raw.json` and `food_pubs.raw.json` are unused leftovers (about 2.7 MB). | ADR-0004 consequences | No reference in src/ or index.html (grep) | Confirm and delete or wire in | high | open |
| A-005 | The committed `tles.json` came from an earlier version of `build_tles.py` (7 GROUP headers vs 11 groups in the script; README ~11,700 sats vs docstring ~600). | ADR-0004, ADR-0009 | assets/data/tles.json header; scripts/build_tles.py | Re-run build_tles.py and compare | medium | open |
| A-006 | Repo name `basigstoke-view` is a misspelling of Basingstoke rather than intentional. | Naming in ADR index | GitHub repo name vs README title and app text | Ask Pedro | medium | open |
| A-007 | Allowlisted proxy hosts overpass-api.de, nominatim.openstreetmap.org and nomina.samfish.net are leftovers; the app never calls them through the proxy. | ADR-0003 | server.py ALLOW_HOSTS vs src/*.js | Ask Pedro; remove if unused | medium | open |
| A-008 | "Zero tracking" in the README does not consider Google Fonts loaded from fonts.googleapis.com. | ADR-0002 | index.html <link> to Google Fonts | Self-host fonts or reword README | high | open |
| A-009 | README "10 m contour lines" is stale; the code builds 20 m contours. | ADR-0006 | src/main.js contours(20); README.md | Ask Pedro which is intended | high | open |
| A-010 | The OS grid reference formatter does not produce standard two-letter OS references, and the README overstates both the transform ("14-parameter OSTN15") and the precision. | ADR-0007 | src/geo.js kmToGrid/osGridRef and comment (~±5 m Helmert); README | Run in a browser and compare with an OS converter | medium | open |
| A-011 | The repo is public with no licence file while bundling OSM (ODbL), OpenSky (non-commercial) and MIT satellite-js content; whether that is acceptable is for Pedro. | ADR-0008 | GitHub API: visibility public, license null; README provenance | Ask Pedro | high | open |
| A-012 | Live layers and the flow sim on the main map refresh only when the user interacts, because nothing outside interaction sets `state.dirty`. | ADR-0011, ADR-0012 | src/main.js loop(), draw(), setInterval handlers | Open the app and watch without interacting | medium | open |
| A-013 | The ISS pass search never finds a pass because `lookAngles()` passes an ECF object to `ecfToLookAngles`, which reads `.latitude/.longitude` (undefined → NaN elevation). | ADR-0009 (Q1) | src/main.js lookAngles; assets/satellite.es.js topocentric() | Run the app and read the ISS panel, or unit-test lookAngles | medium | open |
| A-014 | ISS position and ground track are shifted in longitude (by about 40°) because `satPos()` passes 6378.137 as the `gmst` argument of `eciToGeodetic` after converting to ECF. | ADR-0009 (Q2) | src/main.js satPos; assets/satellite.es.js eciToGeodetic(eci, gmst) | Compare with a live ISS tracker | medium | open |
| A-015 | Radar flight blips and road hints are mirrored north–south relative to the ISS marker (they negate an already south-positive y). | ADR-0010 (Q3) | src/main.js drawRadar | Compare radar blips with the main map | medium | open |
| A-016 | The low-overflight alert threshold is meant to be 1000 ft but the code compares metres; the popup labels OpenSky vertical rate (m/s) as ft/min. | ADR-0011 (Q4) | src/main.js analyseSituation, click popup; TOP_IMPROVEMENTS.md | Ask Pedro / check OpenSky docs | medium | open |
| A-017 | Some curated TOWERS rows (and boot QUOTES such as the Everinghame line) were generated without fact-checking. | ADR-0013 (Q5) | scripts/fetch_data.py TOWERS; src/main.js QUOTES | Check against public sources | medium | open |
| A-018 | The submarine cables layer is never drawn because there is no `data-layer="cables"` checkbox, so `state.layers.cables` is undefined. | ADR-0004 / README claim | index.html layer list; src/main.js draw() | Open the app | high | open |
| A-019 | `refreshTLE()` in live.js is dead code; main.js imports it but uses its own `refreshTlesLive()`. | ADR-0009 | src/live.js; src/main.js | grep | high | open |
| A-020 | PNG screenshots under docs/ were not opened; vendored satellite-js and the large data files were read by structure only (header, signatures, keys and counts). | Read coverage | docs/*.png, assets/satellite.es.js, assets/data/* | n/a | high | open |

## Open questions for the maintainer

- Q1 (A-013) ISS next-pass panel: from code reading `lookAngles()` hands `ecfToLookAngles` an ECF object instead of a geodetic observer, so elevation is NaN and no pass is ever found. Not run — can you confirm whether the ISS panel always says "no pass above 10°"?
- Q2 (A-014) `satPos()` passes 6378.137 as `gmst` to `eciToGeodetic` after converting to ECF, which would shift the ISS marker and ground track by about 40° of longitude. Fix, or was this already noticed?
- Q3 (A-015) Radar flight blips and motorway hints look mirrored north–south versus the ISS marker. Which should be authoritative?
- Q4 (A-016) Low-overflight alert: 1000 ft (docs) or 1000 m (code)? Popup shows m/s vertical rate labelled ft/min.
- Q5 (A-017) Several curated tall-structure rows and a boot quote look inaccurate. Keep, fix, or drop the curated list?
- Q6 (A-012, A-018) Should live layers redraw on a timer, and should the cables layer get a toggle (the README advertises it)?
- Q7 (A-003, A-004, A-006, A-011) Unused data files (~2.7 MB), the repo-name spelling, and the public repo having no licence while bundling ODbL/non-commercial data — want any of these cleaned up?
