# KEL-244 isolated all-Go bootstrap

**Implemented:** Gateway Rust [PR #3](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/3), squash `50877281ad6adc0f219cac889d7e4c50be92a468`, adds only `ops/local/` and `tests/local_fixture.rs`. No application route, Go migration or worker changed.

## Source and execution boundary

- `ops/local/launcher`: sandbox-only POSIX adapter, fixed ABI/issue, all-Go mode; operations capabilities/up/reset/down. Sealed Go binaries/sources, explicit child environment and literal fixture database names. No developer dotenv/provider credentials inherited.
- `ops/local/README.md`: prerequisites, start/reset/stop, runtime map and override/error contracts. PG16 owns identity/billing/chat; PG15 owns academic; dedicated Redis and trusted loopback provider sink. Web is not launched.
- `ops/local/pins/{fixtures,images,toolchains}.json`: empty migrated business fixture, immutable images, Go 1.26.11/Rust 1.100.1/cargo-audit 0.23.0. Harness/proto pins intentionally absent for this phase.
- `ops/local/compose.yaml` is dependency topology documentation only, not a sanctioned isolation runner. Candidate launcher must never run on the host.

The automation-owned isolated collector uses immutable Go archives from pinned origin/main, internal network/egress denial, no host mounts/Docker socket, and independently measures results. Execution-plan/v1 and execution-evidence/v2 carry source SHA/content, fixture pins, contract case IDs and paired expected/actual artifacts; launcher PASS text is not authority.

## Observed validation (2026-12-07)

Land reran fmt, clippy (-D warnings), check, test and build with locked all-features inputs: PASS, 3 packaging/syntax/executable-bit tests, 0 failed. Compose config validation and git diff --check PASS. Implementation also ran Go reference tests in all five pinned repositories; env-dependent DB suites may skip there, so actual database acceptance comes from the collector, not that claim.

Collector refresh/prove PASS on final source and again on committed head `821c1564792fd96cc07cdccea7ffd0d06a41d8b3`: planHash `1d33b26f1edd36ec0d279352324857b2332230795a8fda2d1d98a4e30ce9d616`, domainProof=true. Measurements include two boot/reset/down cycles; kernel PID/socket ownership and actual health/readiness; fresh/legacy migrations and ledger; schema/full-table SQL comparisons; SQL/Redis injected marker removal; invalid-DB actual-up rejection; provider negative/zero unexpected requests; teardown and foreign-container preservation. Explicit content-equivalent-squash transition binds the fetched merged code to tested content.

PR CI [47798859053](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/47798859053) and main CI [47799240378](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/47799240378): Linux gate and macOS arm64 gate-macos PASS. Main Linux gate includes cargo-audit. No separate review session (owner decision); land self-checked all eight files.

Operational evidence remains outside Git in run-143 execution-plan.json/execution-evidence.json and `.kel-autopilot/kel244/manual-e2e.md`; no DB dump, credential or raw provider data is copied here.

## Limits and current-state correction

Positive custom HTTP port override cycles are **not measured**: installed collector accepts fixed fixture inputs plus invalid DB overrides and observes default sockets. Adapter documentation/wiring is not a positive runtime PASS. Extending that collector requires separately audited automation work, never a host-launch workaround.

This delivers bootstrap, not Rust business-route parity, web/login fixtures, mixed/all-Rust services or real provider/deployment validation. The migrated empty business state includes existing Go permission/configuration metadata, not a new login seed.

Previous local-development documentation described only a code-derived, unverified host-start path and had no Rust-repository bootstrap snapshot. That was incomplete after this delivery, not evidence that production behavior changed. The local guide now distinguishes measured sandbox bootstrap from still-unverified legacy host commands; snapshot, env inventory, residual risks and evidence index are updated. No new service-to-service API contract is introduced.
