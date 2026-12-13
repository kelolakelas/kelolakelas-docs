# KEL-250: Rust Gateway HTTP proxy evidence

**Implemented for local parity:** [Gateway Rust PR #10](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/10) merged as `bbd2eb4c005b5a2e8a1a88cb3ffad48041688e9d`. The squash is reachable from `origin/main` and has the same Git tree `4fc3a1a82b6da48583d8acc430211fd0537e0f16` as measured PR head `ebbdb1cd8e3650e59653a4ef744c682513a0d8e2`. Go Gateway oracle: `656b584193615cbe175dabc6ed96e6c20565e638`.

## What the sandbox measured

The collector owned the TCP client, Go upstream fixture, callback signatures, Identity session fixture, database/Redis snapshots and sink journal. Each fresh or migrated legacy arm reset state and started its own Go or Rust Gateway process. The launcher supplied only bounded `leaf-inputs` metadata, not observations or verdicts. The land check reconstructed the ledger from the separately recorded socket observations.

| Contract suffix (prefix `gateway.proxy.`) | Observable | Fresh / legacy |
| --- | --- | --- |
| `forward.request` | Method, raw query with repeated/empty/bare values, and form body bytes match | PASS / PASS |
| `forward.authority` | Configured upstream Host and target port, not inbound Host | PASS / PASS |
| `forward.metadata` | Forwarded context and correlation; two valid tenant sessions reach Billing with their own verified context | PASS / PASS |
| `forward.hop-headers` | Hop-by-hop and nominated request/response fields removed | PASS / PASS |
| `forward.swagger` | Identity, Academic and Billing Swagger prefixes removed; query retained | PASS / PASS |
| `forward.response` | Repeated headers, status and body; explicit gzip preserved and upstream redirect not followed | PASS / PASS |
| `stream.incremental` | Peer releases the next CSV segment only after the client reads the previous one, twice; final bytes match | PASS / PASS |
| `limit.content-length` | Exact bound passes; oversize returns `413` without an upstream arrival | PASS / PASS |
| `limit.chunked` | Exact bound passes; oversize returns `413` with only a bounded incomplete upstream prefix | PASS / PASS |
| `error.upstream-down` | Refusal returns `502` with matching JSON envelope and request correlation | PASS / PASS |
| `deadline.headers` | No headers by the exchange deadline returns `504` and closes the upstream exchange | PASS / PASS |
| `deadline.body` | Committed CSV `200` ends after the first segment at the deadline, without a replacement response | PASS / PASS |
| `cancel.caller` | Closing the caller after first CSV bytes cancels the upstream before the deadline | PASS / PASS |
| `mutation.no-retry` | Dropped ordinary POST and dropped signed callback each leave one upstream arrival with `502` | PASS / PASS |
| `callback.raw-bytes` | Signed JSON/form arrive byte-for-byte with valid fixture signatures; success returns `204` | PASS / PASS |

Run 151 recorded 30/30 matching expected/actual contract rows and 11/11 execution cases. The measured SQL values and sink journal showed no writes attributable to the proxy; Redis keys, counts and TTLs matched only the existing `/api/` limiter. Supervised stdout/stderr contained no fixture secrets; teardown reported no problems. The collector used an isolated Linux sandbox, not a real provider. Negative controls changed a captured body digest and got a `gateway.proxy.callback.raw-bytes` failure, then removed ownership/evidence and got coverage rejection.

## Reproduction and gate lineage

For an admitted run, invoke the operator's `kel_execution_collect.py refresh --run N --issue 250` followed by `prove --run N --issue 250` against the selected source and oracle. Do not execute the launcher on the host or refresh away source/oracle drift. The archived run 151 plan hash is `a7635b5278a83c6a6c1867d5dfc870eef3bd02fa5b1fddb57332dbe6c6e0a03b`; capture directory `leaf-live-198bf1e52fbc4eff9570726ee6f4eccb`, `contract-ledger.json` SHA-256 `48be4726be77046f54c70d4fe0aa2253937f35cf5b5285c7b277f7126f85b425`. The repository's launcher and inventory are inputs, not substitutes for the collector artifacts.

Local format, Clippy, Cargo check/tests/build, and `git diff --check` passed: 40 Rust tests, 15 nested Python tests, and 18 trusted proxy comparator tests. Six pinned Go reference tests passed. Linux `gate` and macOS `gate-macos` passed on both the [exact PR head](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/49105235694) and the [exact squash on main](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/49106227539).

Sources: `src/gateway/{api,proxy}.rs`, `src/gateway.rs`, `src/gateway_config.rs`, `tests/gateway_live.rs`, `ops/local/{inventory.json,launcher}`. No change to Go/web/SQL, production rollout, live provider interaction, full route cutover, or WebSocket relay is claimed. See [ADR 0089](../adr/0089-rust-gateway-streaming-proxy.md).
