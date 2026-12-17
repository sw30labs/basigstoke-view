# 0003. Local stdlib Python server with an allowlisted CORS proxy bound to 127.0.0.1

## Status

Accepted (retrospective, inferred 2026-12-17)

## Context

Some feeds (CelesTrak, OpenSky) do not send CORS headers, so a browser page cannot fetch them directly. The README promises no pip packages to run.

## Decision

`server.py` is a `ThreadingHTTPServer` subclass of `SimpleHTTPRequestHandler` that serves the repo statically with `Cache-Control: no-store` and exposes `/proxy?url=`. The proxy only forwards to hosts in `ALLOW_HOSTS` (exact or subdomain match), returns the body as text/plain with `Access-Control-Allow-Origin: *`, and the server binds only to 127.0.0.1 (default port 8123). USGS and Open-Meteo are fetched directly from the browser; OpenSky and CelesTrak go through the proxy.

## Consequences

### Positive

- Runs on any Python 3.9+ with no dependencies.
- The host allowlist and loopback bind limit the proxy to a local, non-open relay.

### Negative

- The app cannot be served as pure static hosting (no Pages deploy) without replacing the proxy; TOP_IMPROVEMENTS.md calls this out.
- The allowlist includes hosts the code never uses (overpass-api.de, nominatim, `nomina.samfish.net`) — see A-007.
- No URL-scheme check; any allowlisted host over http or https is relayed.

## Alternatives considered

A third-party CORS proxy or a Cloudflare worker are suggested in TOP_IMPROVEMENTS.md as future options; not adopted.

## Evidence

- server.py (ALLOW_HOSTS, do_GET, bind 127.0.0.1)
- src/live.js (refreshFlights, refreshTLE via /proxy)
- src/main.js (refreshTlesLive via /proxy)
- README.md (Architecture)
- Commit 7f12b33
