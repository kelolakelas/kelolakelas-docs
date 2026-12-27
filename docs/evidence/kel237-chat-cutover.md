# Chat cutover and rollback on the local stack

**Verified locally.** One listener owns REST, WebSocket ticket minting,
upgrade and internal delivery at any instant. The switch uses the same
Gateway host and PostgreSQL state. Go remains the deployed owner.

The [Gateway fixture](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/fa053d29927b87d9b96e67890bcc05e64aad39bf/ops/local/chat/README.md)
documents the local run. The [Gateway PR](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/26)
adds the six integration IDs and preserves the eleven existing IDs.

| Component | Go | Rust |
| --- | --- | --- |
| Chat | `2ddc1be448accd14353ec82a534e4eab6d2faa03` | `c5480fd97b78da0faa39c5ffc64ba8e7126796a0` |
| Identity | `b38991a1c95295262061973f97867901958c135c` | — |
| Academic | `b5b197a062971e165b73ff9163ca4483514251ac` | `594d553986cd48c16a3c8544b5535d4d992fdf90` |
| Gateway | `656b584193615cbe175dabc6ed96e6c20565e638` | `91ababcfe006aa97845dc2132cad134ddf8d4323` |
| Web | `2ca20fabe286e35d9872da3f80224b299a925076` | — |

## Live drill

Gateway Rust `ops/local/chat/cutover.mjs` started Go Identity and exercised
both Academic peers in separate runs. The Node WebSocket client used
`lib/chat.ts` for the URL, event application and message merge. Each
switch drained the old listener, observed close 1000 with reason
`shutdown`, rejected the unused ticket with 401 and minted a new one.
A replay of a spent ticket also returned 401.

The first staff message was delivered to the socket. The sender discarded
the HTTP body and retried with its original client ID after the switch.
The second message made the reverse trip. The client merged both frames
with the stored timeline and fetched the older row with a cursor. The
read event carried the correct user, room and timestamp. The staff room
reported zero unread messages. After revocation the read returned 404.

The Academic event was replayed on both switches. Chat fetched the
committed projection and delivered the parent actor. The system
notification stayed visible to the parent with a null sender and one
unread message. Both replays kept the original message IDs. Each run
ended with three rooms, four messages, one read marker and one non-null
`source_event_id`. The database persisted through both transitions.

## Sealed cases

The isolated collector used Go Gateway, Identity, Academic and Billing
peers. Go-only baseline outcomes came from the reviewed C7 work copy.
The fresh fixture started at Chat migration 4. The legacy fixture retained
the v3 rows through migration 4. Reset occurred between cases only.
The Go seal for the five cutover cases has SHA-256
`cfbfb769e7ae735399c23e66ad8b9e9347d2081f49ce7db34ebbf13712b18d10`.

| Integration case | Expected and observed |
| --- | --- |
| switch-go-rust-go | One listener, socket shutdown, old ticket rejected and history preserved through rollback. |
| inflight-response-lost | Retry kept one persisted message. |
| membership-revoke-queued | The revoked reader closed with 1008 while all 81 sends persisted. |
| ticket-stale-across-switch | A previous owner's ticket failed, then a newly minted ticket received the event. |
| web-reconnect-cross-runtime | History and new frames reconciled after reconnect. |

The comparator uses the same projections as the earlier
[REST](kel246-rust-chat-rest.md), [internal delivery](kel253-chat-internal-writes.md)
and [WebSocket](kel254-chat-websocket.md) fixtures. The allowed race outcomes
are bounded by the Go seal. No raw requests, session material or database
dumps are included in the evidence.


## Results

All 34 rows passed. The six REST, three internal and two socket contracts
were rerun with the five cutover stimuli and one coverage audit. Both
fixtures covered all 17 IDs. The table shows the first 12 characters of
each matching Go and Rust fingerprint. The [full ledger](kel237-chat-contracts.json)
includes the exact SHA, case names, expected and actual digests for
each fixture. The coverage audit compared the measured IDs with the
Gateway inventory and found zero unmapped contracts.

| Contract ID | Fresh | Legacy |
| --- | --- | --- |
| `chat.integration.switch-go-rust-go` | `f38f7b7638ca` | `f38f7b7638ca` |
| `chat.integration.inflight-response-lost` | `7511ec4e8f99` | `7511ec4e8f99` |
| `chat.integration.membership-revoke-queued` | `5912d8354718` | `5912d8354718` |
| `chat.integration.ticket-stale-across-switch` | `e248471038c3` | `e248471038c3` |
| `chat.integration.web-reconnect-cross-runtime` | `9107144edf6f` | `9107144edf6f` |
| `gateway.http.get.bc60aff0edd71c38` | `7ff99ddfa182` | `7ff99ddfa182` |
| `gateway.http.post.bc60aff0edd71c38` | `92ff3f13241f` | `92ff3f13241f` |
| `gateway.http.get.0cb42da8eb0ffe03` | `73ee5195edbd` | `73ee5195edbd` |
| `gateway.http.get.cb3ac598036759d0` | `06023ce5a58a` | `06023ce5a58a` |
| `gateway.http.post.cb3ac598036759d0` | `4d77eea39d0b` | `4d77eea39d0b` |
| `gateway.http.post.94e2c3c299280e16` | `ccedc53480f6` | `ccedc53480f6` |
| `chat.internal.notifications` | `da3b69f050cb` | `da3b69f050cb` |
| `chat.internal.schedule-request-payment-links` | `b26e36168238` | `b26e36168238` |
| `chat.internal.private-request-events` | `1a55dc29ea7e` | `1a55dc29ea7e` |
| `gateway.http.post.f75abcd655a6d414` | `33d744fbc2db` | `33d744fbc2db` |
| `gateway.http.get.bd8aa576a35f14f7` | `f9712a156583` | `f9712a156583` |
| `chat.integration.coverage-audit` | `b4b3ed1d34d4` | `b4b3ed1d34d4` |

Each runtime ran 26 REST, 93 internal, 29 WebSocket and five integration
cases per fixture. The WebSocket tests included ticket replay, expiry,
queued revocation, permission outage and reconnect. Internal cases
included invoice expiry and repeated source events. The independent
Go and Rust arms used the same reset state. All four sandboxes removed
their containers and networks.

Cargo format, Clippy with warnings denied, tests and locked builds passed
for Chat and Gateway Rust. The Python Gateway harness passed 15 tests.
The collector used the reviewed C7 scripts and seals in a separate work
copy. The standalone proof reader consumes their captures.
