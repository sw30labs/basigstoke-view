# 0008. Keyless public live feeds polled on fixed intervals, failures tolerated silently

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The README's promise is "no keys, no signup" for live layers.

## Decision

`src/live.js` polls OpenSky state vectors for a fixed box (15 s), USGS M2.5+ day feed (2 min) and Open-Meteo current/daily/15-minute data (5 min); a live ISS TLE is refetched every 30 min. Each fetch has a 12 s abort timeout; background refresh errors are swallowed with `.catch(() => {})` and boot steps log OK/FAIL in the boot splash.

## Consequences

### Positive

- Works without accounts or keys.
- A failed feed never breaks the console.

### Negative

- No stale-data indicator: a dead feed just stops updating (TOP_IMPROVEMENTS.md proposes a STALE badge).
- OpenSky is under a research, non-commercial licence (README) — relevant because the repo is public with no licence file (A-011).

## Alternatives considered

Keyed commercial feeds (rejected by the no-keys goal); server-side aggregation (not used).

## Evidence

- src/live.js (jget, refreshFlights, refreshQuakes, refreshWx, refreshTLE)
- src/main.js (boot step(), setInterval refreshers, refreshTlesLive)
- README.md (Live feeds table)
- Commit 7f12b33
