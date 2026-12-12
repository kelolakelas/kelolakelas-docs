# Rust Gateway auth middleware parity (KEL-248)

**Implemented for local parity:** Gateway Rust [PR #9](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/9) squashed to `eea3987a5b4e7b927fbb13f71b917fbc0481ebec`. That tree matches the tested PR head `33504e6d7e0bbf32627d7c1bdcb523918a711805` and is reachable from fetched `origin/main`. Pinned Go Gateway: `656b584193615cbe175dabc6ed96e6c20565e638`. No Go source, web source or SQL migrations changed.

## What the collector measured

The input-only `leaf-inputs` operation in `ops/local/launcher` declares the Cargo binary and the 11 IDs added to `ops/local/inventory.json`. The trusted collector builds Rust and runs the pinned Go Gateway and Rust Gateway as separate processes in an isolated, no-egress sandbox. Fresh and migrated legacy fixtures are independently reset for each side. Do not run the launcher on the host.

| Contract area | Observation on both fixtures |
|---|---|
| Scope and Identity session | Public, session, platform, parent and member verdicts matched on the representative route matrix. Revoked and stale sessions returned 401. An unreachable Identity or an approximately 3 s session-check timeout returned 503; an expired JWT was rejected with 401 before the dependency call. `/api/v1/internal/session/check` is not mounted as a public Gateway route. |
| Tenant and request boundary | The echo observed the tenant from the validated JWT and no caller-supplied internal credential. Request IDs and CORS short-circuiting matched, and forwarded IP was taken only according to configured proxy trust. The Rust revision normalizes CIDRs before matching; unit tests cover mapped and native families, non-byte-aligned prefixes and invalid lengths. |
| Redis | Go-first and Rust-first sequences used separate live Gateway processes and a shared Redis. The same IP/method/path/window counter advanced 1 → 2 → 3 without changing expiry; the third same-key request returned 429. Redis-down verdicts were 204/401/204: the limiter failed open without skipping auth. Redis-down response latency is not claimed to match. |
| Logs | The supervisor found one access marker per audited request and no fixture tokens, tickets, raw queries or credentials. The local relay regression also verified correlated 502/504 error/access events and no raw query marker in stdout or stderr. |
| SQL and provider sink | Collector checks found no domain SQL mutation or unexpected provider-sink request. The loopback echo was the only forwarding target driven by this parity test. |

Run 150, committed head: **22/22 contract ledger rows** (11 IDs × 2 fixtures), **11/11 execution cases**, and **40/40 sandbox Rust tests** passed in 148.114 s, with no sandbox resources left by the measurement. Each ledger row records the Go and Rust SHAs, fixture, expected and actual digests, and verdict. Ledger SHA-256: `83b62554a94b1c3f8e4c11aa326e92bbd1d24a361bfa44308a5d854db6d8ec16`. Evidence index SHA-256: `07e7789b476a27537826a2d9d208b4799fd3bd76eea0496379067c1c22c7b406`.

Local `cargo fmt --all -- --check`, `cargo clippy --locked --all-targets --all-features -- -D warnings`, `cargo check --locked --all-targets --all-features`, `cargo test --locked --all-features` (40 Rust tests and 15 nested Python tests), `cargo build --locked --all-features`, and `git diff --check` passed. Both `gate` and `gate-macos` passed on the [exact PR head](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/48970976213) and on the [exact squash SHA on main](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/48971460528). The sandbox measurement itself ran on Linux.

## Limits

The application mounts only representative API routes for this leaf; full reverse proxy routing, streaming, callbacks, WebSocket relay and production deployment remain outside scope. No new environment keys are required. Some non-ASCII printability details of malformed-JWT error text are approximated. Source: `src/gateway.rs`, `src/gateway/{api,jwt,limit,log}.rs`, `src/gateway_config.rs`, and `tests/gateway_live.rs` in Gateway Rust.
