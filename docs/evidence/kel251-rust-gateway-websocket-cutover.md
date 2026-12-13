# KEL-251: Rust Gateway WebSocket relay and cutover evidence

**Implemented for local parity:** [Gateway Rust PR #11](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/11) merged as `c58b03c8a3421d5e185ca0645dd7eb0039a24578`. The squash is reachable from `origin/main` and has the same Git tree `00d1cc3ad2c9cd18ea8255c8520455fb301dd851` as the measured PR head `65c82c271684fba6619a302ffabb4e37954c8545`. Go Gateway oracle: `656b584193615cbe175dabc6ed96e6c20565e638`; Chat oracle: `2ddc1be448accd14353ec82a534e4eab6d2faa03`.

## What changed

- `src/gateway/routes.rs` is the route table generated from the pinned Go manifest: 155 entries, each with its guard (public, authenticated, tenant, platform) and upstream. `src/gateway/api.rs` forwards every entry behind the existing JWT, session and tenant guards. Service-owned behaviour behind those routes is not measured here.
- `GET /api/v1/chat/ws` is the only `Upgrade` route. It is public at the Gateway because Chat owns the ticket (ADR 0047/0048). The global CORS check in `src/gateway.rs` rejects a foreign `Origin` with `403` before anything reaches Chat. The route stays behind the global rate limiter and context-header stripping. Without `CHAT_SERVICE_URL`, every chat route returns `503` `Chat service is unavailable`.
- `src/gateway/proxy.rs` forwards a WebSocket upgrade on a dedicated transport with no REST exchange deadline. The relay accepts only an upstream `101` with a single `Upgrade: websocket`. Any other upgrade returns the `502` envelope. After the handshake it copies opaque bytes in both directions with bounded buffers and half-close (`tokio::io::copy_bidirectional`). The caller and upstream sockets drop together, so no producer is left running.
- `src/gateway_server.rs`: upgraded connections keep relaying while HTTP drains on SIGTERM, but they do not extend the shutdown. This mirrors Go `http.Server.Shutdown` after a hijack.
- `ops/local/{inventory.py,inventory.json,launcher,README.md}` adds the input-only contract IDs for WebSocket and cutover. Inventory and route table regenerate byte-for-byte from Go Gateway `eb446bfebd97b1d1f37b790df1806c5242c86823`.

## What the sandbox measured

The trusted collector owned the TCP/WebSocket clients, Chat and other Go downstreams, fixtures, SQL/Redis snapshots and the sink journal. Each fresh or migrated legacy arm reset its state and started its own Go or Rust Gateway. The launcher supplied only bounded inputs.

| Contract (prefix `gateway.`) | Observable | Fresh / legacy |
| --- | --- | --- |
| `ws.ticket.issue` | Ticket issue through the guarded REST route for member, parent and another tenant: `200` with the same response shape | PASS / PASS |
| `ws.ticket.unauthorized` | Missing, empty or unknown ticket (also with a JWT): Chat's `401` passes through unchanged | PASS / PASS |
| `ws.ticket.replay` | Reused ticket returns `401`; with two concurrent attempts exactly one gets `101` and the other `401` | PASS / PASS |
| `ws.ticket.expired` | Issued ticket `200`; after expiry it returns `401` | PASS / PASS |
| `ws.upgrade` | Wire `101` with a valid ticket and subprotocol negotiation; normal `1000` close | PASS / PASS |
| `ws.origin` | Absent, empty or same `Origin` upgrades (`101`); foreign `Origin` returns `403` | PASS / PASS |
| `ws.chat.unconfigured` | Without `CHAT_SERVICE_URL`, REST chat routes still apply JWT checks first (`401`); an upgrade with a ticket returns `503` | PASS / PASS |
| `ws.frames` | Ordered text, binary and control frames: opcode, FIN, size and digest match | PASS / PASS |
| `ws.close` | Close initiated by the caller or the peer carries its code (e.g. `4001`) to the other side | PASS / PASS |
| `ws.cancellation` | Dropping the caller or the peer ends the other side | PASS / PASS |
| `ws.backpressure` | A burst of 64 KiB binary frames arrives complete and in order | PASS / PASS |
| `ws.deadline` | Frames keep flowing after the REST upstream deadline has elapsed | PASS / PASS |
| `ws.drain` | During SIGTERM drain an open socket still relays a frame and the process exits | PASS / PASS |
| `ws.logs` | Supervised Gateway output checks pass with Chat configured and unconfigured | PASS / PASS |
| `cutover.manifest` | Every manifest entry matches by mode, status class, request-ID count and downstream arrivals | PASS / PASS |
| `cutover.listener-switch` | Listener stays healthy through Go → Rust → Go. Six marked callback/mutation requests each reached the original downstream once with the same status (`400` fixture rejection) | PASS / PASS |

Run 152 (plan `439020f699bd72e0a5ef3cace014dce3f14f283f1bb6da7c072db5627b0b2a6e`, capture `leaf-live-1debdd7a25c44e54b20b2b311ae054fa`, `contract-ledger.json` SHA-256 `2c118ba02fb4eb46094ef7c8e0aa2f6263d7f1689af02b7e55b7281411605216`) recorded 32/32 matching contract rows, 11/11 execution cases and 33 verified artifact hashes against the exact PR head. Two negative controls failed as expected: a changed frame digest, and a removed downstream arrival. The six cutover requests are fixture requests that validation rejected, not business writes. Fixture SQL and sink state did not change. The only Redis writes observed came from the existing `/api/` limiter.

## Browser cutover smoke

A local stack ran with unchanged Web (`2ca20fa`) and Go Identity/Academic/Billing/Chat on one published Gateway port. Chrome opened `/dashboard/parent/chat` and read the conversation list over REST in three phases: Go, then switch to Rust, then roll back to Go. Each phase showed `Koneksi chat` = `Terhubung` and REST `200`. Gateway logs contained no `ticket=` value. Go logs `200` after hijack, which is not its wire status; the socket collector measured wire `101` for both Go and Rust.

## Gate lineage

Local checks passed: format, Clippy, Cargo check/test/build and `git diff --check` (42 Rust tests, 15 nested Python tests). Also passed: pinned Go Gateway and Chat `go test ./...`, and 35 trusted WebSocket comparator tests. Linux `gate` and macOS `gate-macos` passed on both the [exact PR head](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/49144299872) and the [exact squash on main](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/49145124477). To reproduce, an operator runs `kel_execution_collect.py refresh --run N --issue 251` and then `prove`. Never execute the launcher on the host.

## Not claimed

Not covered: downstream Rust domain parity, successful business writes through the Rust Gateway, live provider delivery, HTTP/2 or extended CONNECT WebSockets, or any production deployment or cutover. The Rust binary remains local only.
