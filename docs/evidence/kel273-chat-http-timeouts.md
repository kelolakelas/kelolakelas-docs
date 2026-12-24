# KEL-273: Chat Rust HTTP listener timeouts and public REST JSON decoding

[Chat Rust PR #7](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/7) merged as `c5480fd97b78da0faa39c5ffc64ba8e7126796a0` (tested head `6e586e89c78e6255e93f3fac7c528b665351af03`, base `330f643afa8cdf56698e8f8a1494ea10603e1d14`). Go Chat reference: `2ddc1be448accd14353ec82a534e4eab6d2faa03`.

## What changed

- `src/limits.rs` adds the listener's deadline clock and a limited stream wrapper. `src/serve.rs` wires the four Go `net/http` timeouts onto real connections: `ReadHeaderTimeout` from the first byte of a request head, `ReadTimeout` and `WriteTimeout` from the request start, `IdleTimeout` on kept-alive connections after a response. A `101` upgrade disarms the clock, because after the upgrade the socket belongs to hyper, as Go's hijack clears its deadlines.
- `src/main.rs` reads `SERVER_READ_HEADER_TIMEOUT_SECONDS`, `SERVER_READ_TIMEOUT_SECONDS`, `SERVER_WRITE_TIMEOUT_SECONDS` and `SERVER_IDLE_TIMEOUT_SECONDS` with Go `seconds()` semantics: defaults 5/30/60/120 s, and an empty, non-integer or non-positive value falls back to the default.
- `src/http.rs` public REST `decode()` now matches Go `handler.go:124-136`: the first 8192 bytes are read as a prefix-EOF body, field names match case-insensitively, `DisallowUnknownFields` applies, duplicate keys keep the last value in document order, a truncated prefix or a second top-level object is rejected, and every rejection keeps the existing 400 `{"data":null,"message":"Invalid request","status":"error"}` envelope. `decode_internal` is unchanged.
- No route, contract ID or SQL schema change.

## Validation

- Run 164 plan `7be3fba00193faadb918f1ec6b1702764ab7065edd5648220e7a892d1f829b65`, collection `leaf-parity-live-23185b8bc990407c80cab4e224650e17`: 12/12 contract-ledger rows PASS (six KEL-246 REST IDs on fresh and migrated legacy fixtures) with Go `2ddc1be448ac` and Rust `6e586e89c78e`, path/result/PASS. Differential 54/54 rows PASS (27 cases x fresh/legacy). Teardown `problems=[]`, `networkAbsent=true`.
- The 27 differential cases cover slow header 2 s, slow body 4 s, idle 2 s, write 2 s (identity lock plus the control), env fallback `abc`/`0`/`-1`, health, Go/Rust switch both ways, close/idle/timeout races, and the decode cases: over-8192 padding, exact 8192, cut at 8192, leading whitespace prefix, capitalised field names, duplicate keys, unknown field, two objects, and a WebSocket upgraded across HTTP timeouts.
- Real-listener captures show the idle keep-alive connection closed at 2.003 s on a 2 s limit, the slow header closed with no response at 2.001 s, the slow body answered 400 with `connection: close` at 4.002 s, and the 3 s write deadline ending a blocked handler with a dropped connection (`RemoteDisconnected`) and a healthy follow-up `200`.
- Local gates on the final tree: `cargo fmt --all -- --check`, `cargo clippy --locked --all-targets --all-features -- -D warnings`, `cargo check --locked --all-targets --all-features`, `cargo test --locked --all-features` (40 lib + 2 bin passed) and `cargo build --locked --all-features` all exit 0.
- Required PR `gate` passed on tested head `6e586e89c78e`. Post-merge main CI is recorded in the merge evidence.

## Limitations

- Local parity only. Go remains the deployed owner; no production routing, migration or load claim.
- PostgreSQL TLS is not supported by this Rust service (`sqlx` without TLS features; `SSLMODE=prefer` falls back to plaintext). See the known-gaps row.
- The 5/30/60/120 s defaults are covered by the Go defaults arm and the shortened-limit tests; a full 60 s Rust lock wait was not run outside the collector budget.
- No separate review session (owner decision).
