# KEL-245 Rust Gateway leaf: config, route inventory, health and lifecycle

**Implemented:** Gateway Rust [PR #8](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/8), squash `a6f804a61dee93b24c908b926c5f15b613c5ed10` (PR head `3ca4e30538e09149396f149ce72bc3a3db1848b6`). Merged into `main`, reachable from fetched `origin/main` (`merge-base --is-ancestor` PASS). No Go, SQL migration or web source changed.

## Delivered surface

- **Binary `kel-gateway`** (`src/bin/kel-gateway.rs`, `src/gateway_server.rs`): Axum on hyper http1. It loads config, binds the listener, and serves until SIGTERM/SIGINT. On the signal it drops the listening socket, lets in-flight requests finish within `SERVER_SHUTDOWN_TIMEOUT_SECONDS`, and exits 0. A config error or a bind conflict exits 1 before or without listening, as the Go gateway does.
- **Config** (`src/gateway_config.rs`): the Go gateway's environment variables, defaults and `.env` fallback. Validation fails before listening on: empty `JWT_SECRET`, an out-of-range shutdown timeout, a non-boolean `REDIS_TLS`, invalid rate-limit values, and the trusted-proxy rules (`TRUSTED_PROXY_CIDRS` and `TRUSTED_CLIENT_IP_HEADER` must be set together; no `0.0.0.0/0`/`::/0`; the header name must be valid).
- **Owned routes** (`src/gateway.rs`, `src/gateway/assets.rs`, `src/gateway/proxy.rs`), GET only, as Gin registers them (no automatic HEAD, no `Allow`/405):
  - `/health` (liveness) and `/ready` (Identity, Academic and Billing are required peers, Chat is optional, plus Redis `PING`);
  - `/swagger` → 301 to `/swagger/index.html`, and `/swagger/*` serves the Swagger UI embedded from swaggo/files v1.0.1 (vendored gz assets; provenance and licenses in `src/swagger/README.md`);
  - `/identity/swagger/*`, `/academic/swagger/*`, `/billing/swagger/*` proxy the service Swagger documents. Each upstream reply is buffered in memory, capped at 16 MiB, and no rate limiter applies, matching Go.
- **Unowned routes stay unmounted.** Every business or protected Gateway route returns the Gin-compatible 404 from the Rust binary. None of them is claimed as ported; the Go gateway remains the production implementation.
- **Inventory** (`ops/local/inventory.json`): the seven owned rows carry `rustSource` and a read-only `state` description. The rows for other routes are unchanged.
- **Launcher** (`ops/local/launcher`): the input-only `leaf-inputs` operation, declared for this issue only, names the `kel-gateway` binary and the seven contract IDs (`gateway.http.get.009b20c407d1acd6`, `…0587c50e302cd55b`, `…2acf0fbfc73b5769`, `…4005d642dddb0351`, `…9b3d87a2245c1067`, `…b1eeee2c92de2c74`, `…e8f81419cb7fd7da`). The 244/247/249 operations and the earlier fixture pins are unchanged.

## Observed validation

- Land re-run on the final tree: `cargo fmt --all -- --check`, `cargo clippy --locked --all-targets --all-features -- -D warnings`, `cargo test --locked --all-features` (26 passed, 0 failed: lib 13, gateway_live 3, local_fixture 6, proto_client 4) and `cargo build --locked --all-features`, all exit 0.
- Collector `kel_execution_collect.py refresh` + `prove --run 149 --issue 245` on the committed PR head, inside the no-egress sandbox: `domainProof: true`. The newest contract ledger has 14 rows (7 contract IDs × fresh/legacy replay), all `PASS` with expected digest equal to actual. The observations' `failures` is `[]` and the teardown's `problems` is `[]`. Go and Rust were started as separate processes against the pinned Go peers. The measurements cover 7 config-error variants and 6 readiness variants (all peers up, Chat empty, peer down, peer timeout, invalid peer URL, Redis down). SQL, Redis and sink state digests stayed unchanged and equal on both sides, because the leaf is read-only.
- Lifecycle, also measured by the collector: a bind conflict exits 1 without listening; on SIGTERM an in-flight request completes, no connection is accepted after the signal, and the process exits 0.
- PR CI on head `3ca4e30`: `gate` and `gate-macos` passed. The first head (`5e21480`) failed `gate-macos` in `startup_rejects_config_and_occupied_listener`. The test occupied `127.0.0.1` while the gateway binds the wildcard address, and macOS/BSD with `SO_REUSEADDR` lets a wildcard bind sit beside a loopback-only listener. The test now occupies the wildcard address itself. Production bind code did not change. Post-merge `main` CI run 48898870857 passed `gate` and `gate-macos`.
- The merge gate re-validated the run-149 evidence against the committed head before the merge.

The run-149 evidence lives outside Git (`execution-evidence.json`, `leaf-live-*`). No credentials, DB dumps or provider payloads are copied here.

## Remaining limits and risks

- Only the seven owned leaf routes exist in Rust. Authentication, the rate limiter, context-header stripping and every service proxy route remain Go-only.
- The Swagger proxy buffers up to 16 MiB per reply. Streaming arbitrary routes belongs to a later leaf.
- No separate review session ran (owner decision). The land card self-checked the diff and audited the ledger, observations and teardown.

## Current-state correction

Earlier docs said there was "still no Rust business server peer" and "no production Rust route". For the Gateway this is now narrower: a Rust binary serves the health, readiness and Swagger leaf with measured Go parity. It is not deployed, and no business route is ported.
