# KEL-289 Chat Rust PostgreSQL readiness

**Implemented** on main at `7fd0f53668dbf4d8adf71644b9c236ce43d2efc0` in [Chat Rust PR #8](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/8). The router in `src/http.rs` exposes `GET /ready` without credentials. `Service::database_ready` in `src/service.rs` applies a one-second timeout to `SELECT 1` through the shared SQLx pool, including acquisition. Each request checks the database again. The response reports only the service and status fields.

| PostgreSQL | HTTP | Response |
| --- | --- | --- |
| Query succeeds | 200 | `{"service":"chat-service","status":"healthy","components":{"database":"healthy"}}` |
| Query fails or times out | 503 | `{"service":"chat-service","status":"unavailable","components":{"database":"unavailable"}}` |

**Verified locally** on Linux with Rust 1.100.1 at PR head `642299d`. Formatting, Clippy, build, offline dependency audit and 43 tests passed. The listener test in `src/serve.rs` stalls the PostgreSQL handshake. The suite also exercises WebSocket connections.

With a separate PostgreSQL 18 instance, the running `chat-server` returned 200 on `/ready`. Suspending all 16 database client processes produced 503 after 1.004 seconds. Resuming them restored 200. Stopping PostgreSQL produced 503 again and starting it restored 200 with the same Chat PID. `/health` returned 200 during both interruptions.

## Operating procedure

Use the Chat HTTP port directly, 8083 by default. Configure the readiness probe with a timeout longer than the server deadline, such as two seconds. Use `/health` for liveness. The Gateway checks optional Chat availability through `/health`.

```sh
curl -i --max-time 3 http://127.0.0.1:8083/health
curl -i --max-time 3 http://127.0.0.1:8083/ready
```

If liveness succeeds and readiness returns 503, check PostgreSQL availability, network access and pool capacity. Repeat the readiness request after recovery. The endpoint needs no schema change or new setting.
