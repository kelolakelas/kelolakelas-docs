# KEL-236: Rust Gateway integration (cutover) gate evidence

**Implemented for local parity:** [Gateway Rust PR #12](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/12) merged as `c5476520c6276609e24a82caf6f72d5c75885f8b`. The squash is reachable from `origin/main` and has the same Git tree as the measured PR head `f7c3f52407912cbcbf095d091ec1af44cdf908fb`. Go Gateway oracle: `656b584193615cbe175dabc6ed96e6c20565e638`. Inventory generator source: Go Gateway `eb446bfebd97b1d1f37b790df1806c5242c86823`. Every downstream service stayed on Go.

## What changed

- `src/gateway/proxy.rs`: a client that stalls its request body past `SERVER_READ_TIMEOUT_SECONDS` now gets `502` `Upstream service is unavailable` with `Connection: close`. Go behaves the same way: the server read deadline cancels the request context, and `classifyProxyError` (`internal/delivery/http/handler/proxy_handler.go`) maps that cancellation to `502`. Until this change Rust `c58b03c` returned `504` here. The exchange deadline (`PROXY_UPSTREAM_TIMEOUT_SECONDS`) still returns `504` `Upstream service timed out`.
- `tests/gateway_live.rs::stalled_client_body_is_502_but_exchange_deadline_stays_504` covers both orderings: read 1 s / upstream 3 s gives `502`, and read 3 s / upstream 1 s gives `504`. The implementer ran it with the fix stashed and recorded a `504` failure.
- `ops/local/launcher` answers the input-only `integration-inputs --issue 236` operation. It refuses any other issue. `ops/local/inventory.{py,json}` adds a top-level `integrationContracts` list holding six `gateway.integration.*` IDs. All existing inventory lists are byte-identical, and `tests/local_fixture.rs` checks that the launcher record and the inventory agree.

## What the sandbox measured

One isolated no-egress sandbox ran one Cargo build under one plan hash and one oracle. It re-ran the reviewed HTTP, auth, proxy and WebSocket/cutover comparators, then the integration runtime. Fresh and migrated legacy fixtures were reset separately for the Go arm and the Rust arm. The collector owned every stimulus; the candidate supplied only the input-only launcher record.

| Contract (prefix `gateway.integration.`) | Observable (Go = Rust on both fixtures) | Fresh / legacy |
| --- | --- | --- |
| `drain-active-http` | SIGTERM with an in-flight HTTP request: listener drains, request reaches the downstream once, reply `204`, exit 0, clean audit | PASS / PASS |
| `drain-active-ws` | Open WebSocket during drain: `101`, frame relayed in both directions with the same digest, process drained | PASS / PASS |
| `timeout-active` | Shutdown deadline with a held request: single arrival, bounded forced exit 1, no reply status | PASS / PASS |
| `nextjs-roundtrip` | Pinned web `2ca20fa`, built offline, served SSR through Gateway port 8000 across Go → Rust → Go. Three visits `200` with the seeded catalog rendered; SQL, schema, ledger and sink were unchanged | PASS / PASS |
| `config-limits` | Public limit `7`, register limit `2` (`400, 400, 429`), isolated limiter DB; header timer closes the connection, stalled body `502`, idle close; TLS and write-budget misconfiguration rejected at startup | PASS / PASS |
| `coverage-audit` | Every inventory route row, config key and runtime key maps to a measured ID: 189 mapped, `unmapped` = `[]` | PASS / PASS |

Run 153 (plan `b2e5eca559a10bd5f2f714fad95eea29727fd3e1152776af4fabb3cb73941d05`, capture `integration-live-2dc57b951e324a2fb302082062239bd8`, `contract-ledger.json` SHA-256 `12aaffa3a7652886189aa7939ff0d758213491d0046c94537174f584954f5098`) recorded 110/110 matching rows: 55 contract IDs across the earlier leaf families plus the six integration IDs, each on two fixtures. It also recorded 13/13 execution cases and 39 verified artifact hashes, and teardown reported no problems. The merge hook ran a separate deferred validation of the same head, which finished `READY` in 622 s. No earlier leaf ledger was imported.

## Gate lineage

These local checks passed on the final tree: `cargo fmt --check`, Clippy `-D warnings`, `cargo check`, `cargo test` (44 tests: lib 26, gateway_live 7, local_fixture 7, proto_client 4) and `cargo build --locked`. Linux `gate` and macOS `gate-macos` passed on the exact PR head. The post-merge `main` run for `c5476520` also passed. To reproduce, an operator runs `kel_execution_collect.py refresh --run N --issue 236` and then `prove`. Never execute the launcher on the host.

## Not claimed

This evidence does not cover downstream Rust domain parity, business writes through the Rust Gateway (the cutover fixture requests are validation rejections), live provider delivery, HTTP/2, a production deployment or a production cutover. The Rust binary remains local only. No separate manual browser pass was recorded for this gate: the Next.js round trip above is the collector-measured SSR check on the same URL.
