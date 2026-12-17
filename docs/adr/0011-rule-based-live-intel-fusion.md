# 0011. Rule-based "live intel fusion" with fixed thresholds

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

TOP_IMPROVEMENTS.md says the app was "a data dashboard, not an intelligence console" and needed cross-referencing of feeds.

## Decision

Commit 2c91e04 added `analyseSituation()`, run every 3 s inside `renderPanels()`. It derives nearest aircraft (distance, ETA), nearest quake (distance, ~6 km/s wave travel time), a pressure-based weather trend, and alerts for low overflight, M5+ within 500 km, lightning potential > 60 and an ISS pass within an hour. Alerts replace the static ticker text, rotating every 8 s.

## Consequences

### Positive

- Deterministic and explainable; no model or key needed.

### Negative

- Thresholds are hard-coded; the low-overflight check compares `geoAlt` (metres) with 1000 while the docs say 1000 ft (Q4).
- "ETA" is distance/speed regardless of heading.
- An LLM briefing is listed as the next horizon but is not built.

## Alternatives considered

LLM-generated briefing (future work in TOP_IMPROVEMENTS.md).

## Evidence

- src/main.js (analyseSituation, renderPanels, alert ticker interval)
- TOP_IMPROVEMENTS.md (Improvement 2)
- Commit 2c91e04
