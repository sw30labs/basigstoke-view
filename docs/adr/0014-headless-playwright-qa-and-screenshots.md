# 0014. Headless Playwright smoke check that also produces README screenshots

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

The repo has no unit tests or CI. The screenshots in the README needed to be generated.

## Decision

`scripts/qa_headless.py` launches Chromium via Playwright against a running server, waits 16 s for boot, captures console/page errors and panel text, zooms, switches modes, and writes `docs/shot_*.png`. Commit b5454f6 refreshed those screenshots and embedded them in the README.

## Consequences

### Positive

- One script gives both a smoke check and documentation images.

### Negative

- Manual: needs a running server and Playwright installed; not wired into CI.
- It prints state but asserts nothing, so failures need a human to read the JSON.

## Alternatives considered

Not documented.

## Evidence

- scripts/qa_headless.py
- docs/shot_*.png
- README.md (images)
- Commits 7f12b33, b5454f6
