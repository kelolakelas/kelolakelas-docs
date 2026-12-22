# KEL-254: Chat Rust WebSocket tickets, fan-out and reconnect

[Chat Rust PR #6](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/6) merged as `330f643afa8cdf56698e8f8a1494ea10603e1d14` (tested head `8aeabbed697ec0b2ce5d4b88375bfa14637eeafd`, base `c81972d807cb2ee1f924bae903e87d277ff0a903`). [Gateway Rust PR #20](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/20) merged as `00d521853c95e6c087bd4fdb2dc4f9f1478ff47a` (tested head `cd1d9a2031e7a1f11c2400e92c20a4bd02360e18`, base `7de9bd547557657ef61dc608b3edbc0c7ebaf2d8`). Both squash trees equal their measured heads and are reachable from fetched `origin/main`. Go Chat reference: `2ddc1be448accd14353ec82a534e4eab6d2faa03`.

## What changed

- `src/ticket.rs` and `src/http.rs` add `POST /api/v1/chat/ws-tickets` and `GET /api/v1/chat/ws?ticket=`. A ticket is 32 random bytes, single use, valid for 60 seconds and bound to the actor and token expiry. Only its SHA-256 is kept, in process memory. It is spent before the handshake is checked, so a failed upgrade cannot reuse it.
- `src/hub.rs` fans out `message.created` and `conversation.read` after the REST or internal write commits. A replayed internal event is not published again. Resending a REST `client_message_id` publishes the stored message again, as in Go. A user holds at most 5 connections, and a reader that fills its 16-event buffer is evicted without blocking others.
- `src/ws.rs` implements the server side of the protocol with the limits and close codes of the pinned gorilla version. It rechecks access before each queued frame and closes with 1008 when access is denied or the check fails.
- `src/main.rs` opens all 16 database connections before it listens and keeps them open. On SIGTERM it closes sockets normally, waiting at most 5 seconds for their close frames.
- Gateway Rust `ops/local/inventory.{json,py}` attributes the two existing contract IDs to KEL-254. Gateway routes and runtime are unchanged.

## Failure found before merge

The first comparison run on a committed head (`d3460347a297318472677fb23adc7cd55566c3ff`) failed: a healthy reader stopped receiving events in the Rust service. The access recheck uses the database, and the pool started with one connection. In a local reproduction (debug build), a recheck that had to open a connection took 61 to 146 ms, long enough to fill the 16-event buffer.

The failed run did not save the failing case, so this cause rests on the reproduction and on lag measurements. Before the fix, one passing Rust run was 14 events behind with a delay of 76.7 ms. In the run on the merged content, the healthy reader was never behind; its longest delay was 7.7 ms in Rust and 6.2 ms in Go.

## Validation

- Run 163 plan `1aff0894a77b6bfb29567b9b241a3d7043b612b638862206b850d46d6255ecef`, collection `leaf-parity-live-98a2055ffec34de89c634e9880078869`: 4/4 contract-ledger rows PASS (2 IDs x fresh/migrated legacy) with equal digests, and 29 cases per arm across Go/Rust and fresh/legacy. Cases cover ticket misuse, revocation before a queued frame, outage, slow readers, reconnect, connection and frame limits, shutdown and Go/Rust switches. Four cases (`slow-resumed`, `slow-blocked`, `race-evict`, `identity-timeout`) connect to Chat directly, so they are compared in the proof but not listed in the per-contract ledger.
- Chromium smoke `chat-ws-smoke-4a3fd2745df84030b34adf1ddc08c58e`: 9/9 checks through the Go Gateway while Chat ran as Rust, Go, then Rust on one database. Messages written during an outage appeared once after reconnect, each socket used a new ticket, and the run added exactly 8 rows.
- Before each merge, an independent validation repeated the comparison and ended READY: Chat `ea2b69baca674e44840de114dcd92ee6` (597.5 s) and Gateway `cb8e7e194e7f46a7b89b40640e86eb48` (613.1 s).
- Local gates on the final trees: fmt, Clippy (`-D warnings`), check, test and build exit 0 in both repositories (Chat 32 tests, Gateway 44).
- `gate` and `gate-macos` passed on both tested heads: [Chat PR CI](https://github.com/kelolakelas/kelolakelas-chat-service-rust/actions/runs/51041123290) and [Gateway PR CI](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/51027951157). The first Gateway `gate-macos` attempt never got a hosted runner and passed when rerun. Post-merge main CI: [Chat](https://github.com/kelolakelas/kelolakelas-chat-service-rust/actions/runs/51046584486) passed; [Gateway](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/51048958670) passed on its second attempt (see below).

## Gateway main CI: first attempt failed

On the Gateway merge commit, `gate` failed in `sigterm_stops_accepting_and_finishes_live_readiness` (`tests/gateway_live.rs:659`), and `gate-macos` was cancelled after 15 minutes without a runner. Both passed when rerun once on the same commit. The merge changed only `ops/local/inventory.{json,py}`.

The test allows 500 ms for the closed port to refuse connections. The likely cause is that Linux can drop a connection attempt made while a listener is closing, and the client retries only after about 1 second. The same test failure appeared locally in 1 of 1,020 runs under parallel load. A plain socket script without Gateway code saw 17 such delays of about 1 second in 20,000 closes, with 17 SYN retransmissions.

Gateway Rust PR #21 bounds each connect attempt to 50 ms and opens a fresh connection, so one dropped attempt no longer consumes the 500 ms bound; only a connection error ends the loop. Under 24-copy local load it failed 1 time in 10,000 runs against 4 in 10,000 unchanged; that one run kept accepting for the whole 500 ms (oversubscribed host), and an instrumented copy saw a timed-out attempt then a refusal a few ms later and passed.

## Limits

- Local parity only. Go remains deployed; no migration, production routing change or load claim.
- Each Chat Rust instance holds 16 PostgreSQL connections all the time. Check the database connection limit before running several instances.
- A database that is slow for another reason can still delay the recheck and cause an eviction.
- Tickets and connections live in one process, as in Go. A restart drops them, and clients reconnect with a new ticket.
- The full 30-minute connection lifetime was observed on Go only. For Rust, token-expiry closure was measured on a real socket, and the lifetime timer was tested on a paused clock.
- No separate review session (owner decision).
