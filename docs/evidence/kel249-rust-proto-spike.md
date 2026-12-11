# KEL-249 Rust stack validation and Identity protobuf contract spike

**Implemented:** Identity Rust [PR #4](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/4), squash `02d32c7cdab8c1be251f4b53e99a6ffbe674845d`, and Gateway Rust [PR #7](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/7), squash `18fa0e4f0e054a1da76b12d8ab7615538013bf62`. Both merged into `main`, are reachable from fetched `origin/main` (`merge-base --is-ancestor` PASS), and the branch trees equal the squash trees. No Go, SQL migration or web source changed.

## Delivered surface

- **Canonical contract (Identity Rust).** `proto/tenant.descriptor.json` is a projection of the Go `pkg/proto/tenant/tenant.pb.go` + `tenant_grpc.pb.go` at Go identity `0f8eae42a605eb25b4f8a3841e61d8b2a2c6619a` (file SHA-256 `35d00bb2…9ad3` and `508e8855…dc6a`), pinned by digest `801ea85a74e01c1e1de6481e493e5324e6af7337bf82d360395a39c50c08c830`. `src/contract.rs` holds hand-written prost derives for the five `tenant.*` messages and the two `tenant.TenantService` methods, so `cargo build` needs no `protoc` on PATH. Both crates assert the full 64-hex digest in a regression test; the Gateway consumes a transcribed copy and never reads another checkout at build time.
- **Identity fixture server** (`src/server.rs`, `src/store.rs`, bin `kel-proto-server`): typed `ValidateTenantStatus` with Go's exact messages (`Tenant is active`, `Tenant status is <s>`, `Tenant not found`, `Invalid tenant ID format`, `Database error: …`); bare-`google.protobuf.Struct` `tenant.MembershipService/CheckActiveMembership` (empty Struct → `InvalidArgument tenant_id is required`; non-UUID → `… must be a UUID`; member of another tenant, inactive or unknown member → `{active:false}`; store failure → status `Internal`, message `check membership: database error`); `grpc.health.v1.Health/Check` empty service `SERVING`; fixture-only Axum `GET /proto/tenant?tenant_id=` returning the same two fields. Queries mirror the Go repository, including the soft-delete filter. This is a spike fixture, not a production route.
- **SQLx fixture** (`src/fixture_sql.rs`, bin `kel-proto-sql`): one connection, `BEGIN` / bound `INSERT` / `SELECT` / `COMMIT` on the collector-owned `public.kel_proto_tx`; the report is built from decoded rows and SQLx column metadata (`int4`, `text`).
- **Gateway probe** (`src/client.rs`, bin `kel-proto-client`): exactly four unary calls in order (typed tenant, Struct membership for absent member `00000000-0000-4000-8000-000000000099`, empty Struct that must be `InvalidArgument`, health), each decoded and validated.
- **Launcher** (`ops/local/launcher`): 249 declares only the input-only `proto-inputs` operation, which names the three Cargo bins; it emits no argv, paths, SQL, expected values, observations or verdicts. 244/247 operations are unchanged.
- **Pins** (`ops/local/pins/proto.json`, new): descriptor digest and Go file hashes, Go/Rust base SHAs, crate family and feature flags, protoc provenance (`protoc v7.35.1`, `protoc-gen-go v1.35.1`, `protoc-gen-go-grpc v1.5.1` for the Go side). `toolchains.json` moves Go to `1.26.12`, matching the rebuilt oracle; `images.json` matches the sandbox catalog.

## Crate family and feature decisions

tonic / tonic-health / tonic-prost / prost / prost-types 0.14 (`transport`); axum 0.8; tower 0.5; hyper 1; tokio 1 (`full`); sqlx 0.9 (`postgres`, `runtime-tokio`, no TLS features; the fixture is plaintext loopback); reqwest 0.12 (`default-features = false`, `rustls-tls-manual-roots`, `json`; no OpenSSL); redis 1.8 (`tokio-comp`, no TLS); uuid 1 (`v4`, `serde`); Rust 1.100.1; cargo-audit 0.23.0. Lockfiles are committed and every gate runs with `--locked`.

## Observed validation

- Land re-run of the registry gates on the final trees: `cargo fmt --check`, `clippy --all-targets --all-features -D warnings`, `check`, `test --locked --all-features` (Identity 15 passed, Gateway 21 passed), `build --locked --all-features`, and `cargo-audit audit` (221 and 181 crates, no vulnerabilities): all exit 0.
- Collector `kel_execution_collect.py prove --run 147 --issue 249`, run on the committed PR heads (`5e0849a`, `d51b235`) inside the no-egress sandbox: `domainProof: true`. Per replay, the collector seeds a fresh random active tenant against the pinned Go Identity peer, then records:
  - Go→Rust captures for tenant, Struct, error and health;
  - the four Rust client frames as seen by the collector-owned relay to Go Identity, whose response digests equal the Go→Rust captures;
  - an Axum response of 200 with the same fields;
  - the SQLx row committed and read back with `psql`, with BEGIN/INSERT/SELECT/COMMIT on one Postgres backend PID taken from the database-owned log.

  No SQL leaked outside the fixture transaction, and Redis and the provider sink were unchanged. The two replays used distinct tenants and tokens, and their normalized semantics are equal.
- Independent land negative controls: the collector's own validators were run on mutated copies of the real captures, and 14/14 behaved as expected. Each of these mutations was rejected:
  - corrupted tenant message;
  - membership flipped to `active:true`;
  - empty Struct answered `OK`;
  - foreign tenant input;
  - uncommitted row;
  - missing `COMMIT`;
  - `SELECT` on another connection;
  - `int8` column type.

  The unmodified captures passed.
- `kel_execution_gate.problems(run 147, complete) == []`; the merge gate re-measured both PRs before merging.
- PR CI on the merged heads: `gate` and `gate-macos` passed in both repos. `gate-macos` ran on a GitHub-hosted `macos-26-arm64` image (`uname -m` = `arm64`), so macOS arm64 build and test evidence comes from CI on the exact head, not from Linux. Post-merge `main` CI passed `gate` and `gate-macos` in both repos (Identity run 48792784896, Gateway run 48793280326).

The run-147 evidence lives outside Git (`execution-evidence.json`, `proto-spike-proof-*`, `proto-live-*`). No credentials, DB dumps or provider payloads are copied here.

## Remaining limits and risks

- The Rust code is a spike fixture: no production Rust Identity or Gateway route exists, and `GetTenantPublicInfo` answers `Unimplemented`.
- Redis async and reqwest-rustls are pinned and constructed only in unit tests; they are not exercised end to end. That is intentional: it pins the crate family for later phases.
- `tests/fixture_sql.rs` talks to Postgres only when `KEL_PROTO_TEST_DATABASE_URL` is set. CI keeps it hermetic, and the real SQLx measurement is the collector's.
- gRPC cancellation and deadline behavior against the Go peer is not measured. The client bounds connect at 2 s and each call at 5 s.

## Current-state correction

Earlier docs said there was "still no Rust business server peer" and listed only the Gateway Rust repository in the snapshot. That remains true for production behavior. What changed is that a measured Rust fixture peer now exists for the tenant contract, Identity Rust has non-empty source, and its `main` revision is recorded.
