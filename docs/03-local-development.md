# Local development

**KEL-235 local verification.** Use the [isolated runbook](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/be15eb2334b6ea6cb3957bc7644551df42eb2328/ops/local/final/README.md) for the all-Rust candidate. Use the same PostgreSQL and Redis state on rollback. Keep reset separate from rollback. The [decision](adr/0091-local-rust-stack.md) and [evidence](evidence/kel235-local-stack.md) describe the boundaries.

The legacy host commands below remain a code-derived local-start guide, not a verified end-to-end procedure. Do not run migration/seed commands against an unknown database.

**Implemented (KEL-244):** a separate sandbox-only all-Go bootstrap is now delivered in `kelolakelas-api-gateway-rust/ops/local/` at `50877281ad6adc0f219cac889d7e4c50be92a468`. Its audited collector independently verified two boot/reset/down cycles, readiness, original migrations, SQL/Redis reset and negative DB/provider controls. Never execute its launcher on the host or use its reference Compose topology as an isolation runner. See [bootstrap evidence and limitations](evidence/kel244-isolated-bootstrap.md). This is not Rust route parity or a web/login fixture.

**Implemented (KEL-247), measured corrective:** the same `ops/local/` tree at `9ec1e22342c1c01adbd701235619e13377bcac0a` replaces assertion-only observations with sealed measured evidence — the launcher prints input-only drivers, the audited collector executes them with reset-separated replays, and phase reports consume only the sealed receipt plus genuine comparator controls (56 captures: 14 scenarios x 2 cycles x before/after). See [measured harness evidence and limits](evidence/kel247-harness-inventory.md). Still no Rust business server peer or web/login fixture.

**Implemented (KEL-249), protobuf contract spike:** Identity Rust `02d32c7cdab8c1be251f4b53e99a6ffbe674845d` and Gateway Rust `18fa0e4f0e054a1da76b12d8ab7615538013bf62` add a measured Rust fixture peer for the Go `tenant` gRPC contract (descriptor digest `801ea85a…c830`, hand-written prost derives, no `protoc` needed to build), a single-connection SQLx transaction fixture and a Gateway probe client. The launcher's `proto-inputs` operation only names the three Cargo bins; the audited collector builds and measures them against the pinned Go Identity inside the no-egress sandbox. Toolchain pins move Go to `1.26.12`; Rust stays `1.100.1`. See [spike evidence and limits](evidence/kel249-rust-proto-spike.md). Fixture only: no production Rust route.

**Implemented (KEL-245), Gateway HTTP/lifecycle leaf:** Gateway Rust `a6f804a61dee93b24c908b926c5f15b613c5ed10` adds the `kel-gateway` binary, Go-compatible config validation, `/health`, `/ready`, and Swagger UI/proxies. A bind conflict exits 1, and SIGTERM drains in-flight requests and exits 0. See [HTTP/lifecycle evidence](evidence/kel245-rust-gateway-leaf.md).

**Implemented (KEL-248), Gateway auth middleware leaf:** `kel-gateway` also mounts representative `/api/v1` routes for local parity. The input-only `leaf-inputs` launcher operation declares 11 middleware IDs; the trusted collector builds and compares the gateways in a no-egress sandbox against independently reset fresh and migrated legacy fixtures. Do not run the launcher on the host. Full proxy routing and production deployment are out of scope. See [auth middleware evidence](evidence/kel248-rust-gateway-auth.md).

**Implemented (KEL-258), Academic Rust catalog reads:** the input-only `leaf-inputs --issue 258` launcher in Academic Rust declares eight read-only route contracts. The trusted collector builds Go and Rust Academic in the sandbox and compares them behind the Gateway; `kel_e2e_stack.py up 258 --services academic --web --mode academic-cutover` plus `switch 258 rust|go` runs the same switch on a local browser stack. Never run the launcher on the host. See [catalog read evidence](evidence/kel258-rust-academic-catalog-read.md).

**Implemented (KEL-259), Academic Rust operational reads:** the same input-only launcher operation with `--issue 259` declares 17 read contracts. The collector compares fresh and migrated legacy fixtures and independently checks a read split and rollback without moving Go writes or workers. For a separate local browser smoke, use `kel_e2e_stack.py up 259 --mode academic-cutover --services academic,billing --web`, `seed 259`, `ops-smoke 259` before and after each `switch 259 rust|go`, then `down 259`. See [operational read evidence](evidence/kel259-rust-academic-ops-read.md).

**Implemented (KEL-239), combined Academic read cutover:** for a selected run, use `kel_e2e_stack.py academic-cutover 239 --run <run>` after refreshing the execution plan. This mode owns fixture setup, all four per-group rollbacks, three browser epochs, and teardown. It is not the older `up`/`seed`/`switch` flow. Do not run the `integration-inputs` launcher on the host. See [read integration evidence](evidence/kel239-rust-academic-read-integration.md).

**Implemented (KEL-236), Gateway integration gate:** the input-only `integration-inputs --issue 236` launcher operation declares six `gateway.integration.*` contracts. The trusted collector re-measures every Gateway family in one sandbox (about 10.5 min per side), then active drain/timeout, config/limits, the Next.js SSR round trip and the coverage audit. Run it only with `kel_execution_collect.py refresh|prove --run N --issue 236`, never on the host. See [integration gate evidence](evidence/kel236-rust-gateway-integration-gate.md).

**Implemented (KEL-251), Gateway WebSocket relay and cutover:** `leaf-inputs` also declares 16 WebSocket/cutover contracts. The trusted collector compares ticket issue/replay/expiry, upgrade, Origin, frames, close, cancellation, backpressure and drain, then switches one listener Go → Rust → Go. A local browser smoke ran the same switch with the parent chat page. See [WebSocket/cutover evidence](evidence/kel251-rust-gateway-websocket-cutover.md). Local only; no deployment.

**Implemented (KEL-250), Gateway HTTP proxy leaf:** `leaf-inputs` declares 15 proxy contracts. The trusted collector launches separate Go/Rust gateways on separately reset fresh and migrated legacy fixtures and observes raw HTTP through its local Go peer, PostgreSQL, Redis, and the isolated sink. The launcher remains sandbox-only; use the collector as described in [proxy evidence](evidence/kel250-rust-gateway-proxy.md). This is not a complete Rust stack or a live provider check.

1. Provide isolated PostgreSQL databases for identity, academic, and billing; optionally Redis for gateway rate limiting/identity cache.
2. Configure the shared `JWT_SECRET` consistently and set `INTERNAL_SERVICE_CREDENTIAL` consistently between academic and billing. See [environment variables](reference/environment-variables.md).
3. Start identity before academic (academic needs identity gRPC), billing before academic enrollment payment flows, then gateway and web.

| Repository | Safe local command | Notes |
|---|---|---|
| web | `npm run dev` | dependencies are already present only if local install exists; web default API URL is not the gateway port |
| gateway | `make run` | defaults to `:8000` |
| identity | `make run` | HTTP `:8080`, gRPC fixed `:50051` |
| academic | `make run` | defaults `:8081`; requires internal credential |
| billing | `make run` | defaults `:8082`; requires JWT/internal credentials |

`make test` maps to `go test ./...` in each Go repository. Migration helpers (`migrate-up`, `migrate-down`, `seed`) execute database mutations and are intentionally not validation steps. Evidence: each Go `Makefile`; web `package.json`.

Each repository ships a `.env.example` with placeholder-only values; copy it to `.env` and fill real credentials locally. No Compose file or setup automation exists. Database requirements are inferred from `internal/config/config.go` and `pkg/database/db.go` in each service.

## Workspace-local setup (2026-10-14)

**Configured:** the workspace helper `scripts/run-local.sh <component>` exports
service `.env` files before running `make run` or `npm run dev`; Next.js reads
`.env.local`. Exporting is necessary for chat (`cmd/server/main.go`, `loadConfig`)
and orchestrator (`src/index.ts`, `main`), which read process environment directly.
The workspace `LOCAL_DEVELOPMENT.md` lists commands and ports.

**Observed:** all five Go server binaries and the orchestrator TypeScript build
compiled locally. PostgreSQL TCP at `103.120.173.68:35432` and Redis TCP at
`103.120.173.68:36379` were reachable. Redis PING without credentials returned
`NOAUTH Authentication required`. Database authentication, migrations, and full
application integration remain **Unknown** until development credentials are
provided. Local billing worker flags are disabled to avoid background processing
while validating startup. No migrations or seeders were executed.

**Observed (follow-up 2026-10-14):** PostgreSQL authentication succeeded with
`DB_SSLMODE=require`; unencrypted connections were rejected by the server HBA.
Redis authentication succeeded. Billing `/health` and `/ready`, chat `/health`,
and web `/login` returned 200. Academic liveness returned 200 but readiness
returned 503 without identity gRPC. Gateway readiness confirmed healthy Redis,
billing and chat, but returned 503 without identity and academic. Identity startup
requires `PLATFORM_FACTOR_KEY` (identity `cmd/server/main.go`, factor key validation).
A read-only aggregate confirmed existing encrypted TOTP factors, so the original
key is required; full integration is still **Unknown**. Orchestrator runtime also
requires its database URL and Linear API key. No migrations or seeders were run.
All test servers were stopped.

**Observed (final local verification 2026-10-14):** the existing factor key was
supplied through the local identity environment. Identity, academic and billing
`/health` and `/ready`, chat `/health`, and gateway `/health` and `/ready` returned
200. Gateway readiness reported every configured downstream and Redis healthy.
Gateway `/api/v1/catalog/classes` returned 200 with 11 items; web `/login` and
`/kelas` returned 200; unauthenticated gateway chat returned 401. Local gRPC targets
were set to `127.0.0.1:50051` and verified after restart, following initial transient
localhost connection timeouts. These observations supersede the earlier blocked
startup results above. AI orchestrator was excluded at the user's request.
No migrations or seeders were run. Every test server was stopped and all application
and gRPC ports were checked for absence of listeners. Authenticated login/TOTP,
payment and email flows remain **Unknown** from this smoke test.
