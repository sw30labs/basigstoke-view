# 0015. One-command launcher that only kills its own stale server

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

A previous `server.py` can outlive its terminal and hold the port.

## Decision

`setup_and_run.sh` (commit 04285d7) checks for Python 3.9+ (or `PYTHON_BIN`), supports `--port`, `BASINGSTOKE_PORT`, `--no-browser`, `rebuild-data` and `rebuild-tles`, kills a listener on the port only if its executable is python and its command line contains `server.py`, waits for the server and opens the browser with `open`.

## Consequences

### Positive

- Safe restart without touching unrelated processes.
- No pip install for the run path.

### Negative

- Relies on `lsof` and macOS `open` (browser auto-open is skipped elsewhere).
- The `server.py` match would also hit another project's server.py on the same port.

## Alternatives considered

Not documented.

## Evidence

- setup_and_run.sh
- Commit 04285d7
