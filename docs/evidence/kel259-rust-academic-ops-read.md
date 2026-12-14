# KEL-259: Academic Rust operational and internal reads

**Implemented for local parity:** [Academic Rust PR #5](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/5) merged as `99ba1e49601e207693265543a54e50173d7e575b`; [Gateway Rust PR #13](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/13) merged as `9c305669535b593469a53e1e4c522e9c3e7f5414`. Both are reachable from `origin/main` and their trees match the measured PR heads `efecf2d9ab3ff22f275d868deb8da66c18870e6b` and `0cf6a390273d2b1d1df687e58ce0ac12427939b5`, respectively. The Go Academic oracle is `b5b197a062971e165b73ff9163ca4483514251ac`.

## Scope and behavior

- `src/ops_routes.rs` and `src/ops_store.rs`: 13 protected `GET /api/v1` routes for students, attendance (including by-session through the existing attendance detail contract), reports, sessions and attendees, enrollments, and schedule requests. The existing tenant/parent scopes, error envelopes, pagination, ordering, and legacy null/omission rules are preserved. Parent Progress composes existing reads; it has no separate route.
- Four credential-only `GET /internal` routes cover private-request-chat events and deliveries, and chat context for schedule requests and reports. Missing or invalid credentials return 401, and none of these routes are exposed by Gateway. The Gateway inventory and its generator declare the four contracts as metadata without changing runtime routing.
- `src/ops_billing.rs` uses Billing's scoped internal invoice lookup for the private-request-chat event. It preserves the observed 503 codes `invoice_missing`, `event_dependency_unavailable` and `invoice_or_decision_not_ready`. The local Rust client uses plain HTTP/1; an HTTPS Billing URL fails closed as unavailable. Reports deliberately retain the pinned Go behavior: reversed dates return 200 with an empty result, and date filters parse at UTC midnight.
- `ops/local/launcher` declares the 17 contract IDs with `leaf-inputs --issue 259` without changing the earlier catalog leaf. Use the trusted collector, never run the launcher on the host. Rust does not run migrations, make SQL writes, or run workers.

## Validation

- Run 155, exact-head plan `b9e7a1a801ebadb0244ab30631f76f144f34bb4a1b7fdc750f937fefbbe226a8`: `domainProof: true`; 34/34 contract ledger rows passed (17 IDs × fresh and migrated legacy, 668 cases). Independently reset Go, second Go, and Rust arms captured HTTP status, headers and typed responses; cases include cross-tenant access, legacy nulls, report date boundaries, credential checks, and Identity/Billing failures. SQL/migration/sink snapshots were unchanged in the read arms. Redis changes were limited to the Go Gateway rate limiter.
- The test-only splitter routed the 13 assigned GETs to Rust during the split and writes to Go before and after rollback. PostgreSQL logged 19 SELECTs for the Rust reader. Go state and readback showed one report insert per write phase, one schedule-request rejection and corresponding chat outbox change, and an attendance update with its parent outbox entry after rollback. Workers stayed disabled; this measures outbox persistence, not external delivery.
- The real local stack switched Academic Go → Rust → Go behind unchanged Gateway and web URLs. Seven web pages and six Gateway GETs passed in each epoch; the API body hashes matched. This whole-upstream smoke is separate from the splitter validation.
- Local Cargo fmt, Clippy, check, test and build passed (Academic: 17 tests; Gateway: 44 tests). The merge gate independently repeated measurement for each code PR. Linux `gate` and `gate-macos` passed on both exact PR heads and on the corresponding `main` commits. No separate review session ran (owner decision).

## Not claimed

No production deployment, upstream switch, provider delivery, performance claim, or port of Academic writes or workers. Go retains all write and worker ownership.
