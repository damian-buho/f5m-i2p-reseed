<!--
SPDX-FileCopyrightText: 2026 Damián Búho <damian.buho@proton.me>

SPDX-License-Identifier: MIT
-->

# f5m/i2p-reseed

Docker image built on [b19/go](../../b19/go/AGENTS.md) and [b19/ubuntu](../../b19/ubuntu/AGENTS.md)

I2P reseed server ([go-i2p/reseed-tools](https://github.com/go-i2p/reseed-tools)) — serves signed SU3 seed bundles to routers joining the network. Sibling of [f5m/i2p](../i2p/AGENTS.md) (the router).

## Key facts

- Builder: `b19/go` → Final Base: `b19/ubuntu:resolute`
- Arch: amd64 only
- Pinned version: `.container/compile-go/deps/reseed-tools/version.deps` (hash-verified via `b19-fetch`)
- Source is our fork (`damian-buho/reseed-tools`), not upstream: it carries the unthrottled `/health` liveness endpoint blackbox probes need. Switch `url.deps` back to `go-i2p` once upstream merges the PR and releases past it.
- `CGO_ENABLED=0` static build

## Keys (bootstrap.d)

`100-generate-keys.sh` generates the SU3 signing key on FIRST boot only (`reseed-tools keygen`, RSA-4096, takes ~1 min), under a `flock` lock so two containers sharing the volume cannot race. Existing keys are never overwritten. All key material (`<signer>_at_<host>.pem/.crt/.rl`) lands in `F5M_I2P_RESEED_KEYS_DIR`; publish the `.crt` when registering the reseed server with zzz. The entrypoint passes `--key` explicitly and starts `reseed reseed` from the same directory, because upstream writes its unpacked homepage (`content/`) and the `<tlsHost>.crt`/`.pem` defaults relative to its working directory; from `/app` they would land in the image layer, which a read-only root refuses. `F5M_I2P_RESEED_SIGNER` empty → startup aborts with a clear log (upstream refuses empty/placeholder signers anyway).

## Ports

- `8080` — reseed HTTP (plain behind Traefik via `--trustProxy`; upstream default is 8443, we follow the fleet convention)

Routes: `/` web homepage (rate-limited 40/h per IP), `/i2pseeds.su3` seed bundles (rate-limited 4/h per IP; requires the I2P router User-Agent `Wget/1.11.4` — anything else gets 403), `/health` liveness (unthrottled, `200 text/plain ok`, no UA check — the blackbox target).

## netDb source

The server signs whatever it finds in `F5M_I2P_RESEED_NETDB` (default `${B19_HOME}/.i2p/netDb` — exactly where a co-running router writes). The dev compose runs a sibling `f5m/i2p` router and mounts ONE named volume (`i2p-shared-config`) at `/app/.i2p` in BOTH containers — that dir is the router’s default config dir, so no path translation. Alternatively mount any populated netDb at the same path, or let upstream pull one (`F5M_I2P_RESEED_ARGS="--share-peer=…"`; needs SAM). An empty netDb starts fine but serves nothing.

`150-seed-netdb.sh` synthesises a minimal netDb when the real one is empty so the strict `/i2pseeds.su3` healthcheck can still pass in the pipeline (which has no sibling router). It counts live `routerInfo-*.dat` files younger than `F5M_I2P_RESEED_ROUTER_INFO_AGE` and, if below `ceil(F5M_I2P_RESEED_NUM_RI × 4/3) + 4`, generates the shortfall via the `reseed-fixture` helper (valid Ed25519 RIs with `caps=R` / `router.version=0.9.67`, i.e. `Reachable` + `GoodVersion` + `UnCongested`). In dev the shared volume is already populated, so this is a no-op (flock-guarded, idempotent).

## Upstream startup probe quirk

Every `reseed-tools` subcommand probes `$HOME/.i2p` at startup (`getmeanetdb.WhereIstheNetDB`) and Fatals when absent — even `version`. `volumes.deps` therefore pre-creates `${B19_HOME}/.i2p` at build time; it doubles as the shared-volume mountpoint above.

## Volumes

- `i2p-shared-config` → `/app/.i2p` (shared with sibling router: its config + the served netDb)
- `i2p-reseed-data` → `/app/data` (= `${XDG_DATA_HOME}`) — persists the SU3 signing key (`keys/`)

## Healthcheck

`1100-check-reseed-health.sh` fetches `/i2pseeds.su3` with the I2P router User-Agent (`Wget/1.11.4`, the upstream `I2pUserAgent` constant — anything else is 403 by `verifyMiddleware`) and validates the response:

1. HTTP 200, `Version` response header non-empty (the right binary answered).
2. SU3 magic `I2Psu3` (hex `493250737533`) at bytes 0..5 — wrong header fails.
3. `FileType = 0` (ZIP) at byte 25 and `ContentType = 3` (Reseed) at byte 27 — wrong payload fails.
4. ZIP local-file-header magic `PK\x03\x04` (`504b0304`) somewhere in the first 256 bytes — the embedded payload is a real routerInfo archive, not garbage.

A non-200 response (e.g. 500 when the SU3 cache is empty before the first rebuild) fails closed — a reseed server that boots but serves nothing is broken from the user’s perspective, exactly the regression to catch.

`--ratelimit` is upstream’s public per-IP anti-abuse bucket for `/i2pseeds.su3` (`throttled`, `VaryBy: RemoteAddr`) — the same bucket a real I2P router draws from. `5000-start.sh` passes it through unscaled; it must never be multiplied by `NUMPROCS` or any other infra knob, since that would silently change the public rate limit for every client, not just localhost. Docker’s inherited `HEALTHCHECK` (`b19/ubuntu`, `--interval=10s`) would otherwise drain that bucket from localhost alone within a minute and read the resulting `429` as unhealthy — `1100-check-reseed-health.sh` avoids this by caching a *successful* fetch for `3600 / F5M_I2P_RESEED_RATELIMIT` seconds (plus margin) and skipping the real request while it is fresh. A failure is never cached: it never reached the rate limiter (startup, empty netDb, connection refused all cost it nothing), so every probe retries for real until the server actually answers — this also matters for `b19/ubuntu`’s `test.d`, which polls `healthcheck.d` directly every ~1 s while waiting for the container to come up.

## Not included

No docker-in-image, no systemd, no cron (the guide’s systemd/crontab steps are replaced by bootstrap.d + entrypoint.d + container restart policy). No onion/I2P listeners by default — enable via `F5M_I2P_RESEED_ARGS` (`--onion`, `--i2p`) if a Tor/SAM endpoint is reachable.

## Documentation

[Project goals and objectives](@docs/goal.md)
[Fitness criteria and acceptance](@docs/fit.md)
[Completed features and milestones](@docs/done.md)
[Known limitations and caveats](@docs/caveats.md)
[Future development plans](@docs/roadmap.md)
[Available make targets](@docs/MAKEFILE.md)
