# Backlog subtask rewrite Rust

Project [P-KEL-35](https://linear.app/farid-zamani/project/migrasi-backend-kelolakelas-ke-rust-secara-lokal-6bf8d993c076). 26 subtask menggantikan pekerjaan implementasi luas di KEL-235–242. Delapan parent menjadi gate integrasi. Urutan tabel topologis untuk key draft; parent existing dan subtask tidak membentuk cycle. Semua subtask berjenis Refactor dan berprioritas High.

| Urutan | Draft key | Judul | Parent | Estimasi | Complexity | Label repo | Blocked by |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `local-compose` | [Bootstrap stack Go dan dependency lokal terisolasi](issues/01-local-compose.md) | KEL-235 | M | high | api-gateway-rust | - |
| 2 | `parity-harness` | [Buat inventaris kontrak dan harness diferensial Go–Rust](issues/02-parity-harness.md) | KEL-235 | L | very-high | api-gateway-rust | local-compose |
| 3 | `toolchain-proto-spike` | [Validasi stack Rust dan pulihkan kontrak protobuf Identity](issues/03-toolchain-proto-spike.md) | KEL-235 | L | very-high | identity-rust | local-compose |
| 4 | `gateway-runtime` | [Port config, route inventory, health dan lifecycle Gateway](issues/04-gateway-runtime.md) | KEL-236 | M | high | api-gateway-rust | KEL-235 |
| 5 | `gateway-http` | [Port reverse proxy HTTP, streaming dan callback Gateway](issues/05-gateway-http.md) | KEL-236 | L | very-high | api-gateway-rust | gateway-runtime |
| 6 | `gateway-auth` | [Port JWT, tenant boundary, CORS dan Redis limiter Gateway](issues/06-gateway-auth.md) | KEL-236 | L | critical | api-gateway-rust | gateway-runtime |
| 7 | `gateway-ws` | [Port WebSocket relay dan verifikasi Gateway dengan peer Go](issues/07-gateway-ws.md) | KEL-236 | L | very-high | api-gateway-rust | gateway-http, gateway-auth |
| 8 | `chat-rest` | [Port Chat REST, scope dan penyimpanan percakapan](issues/08-chat-rest.md) | KEL-237 | L | very-high | chat-rust | KEL-235 |
| 9 | `chat-events` | [Port internal events, payment link dan notifikasi Chat](issues/09-chat-events.md) | KEL-237 | L | very-high | chat-rust | chat-rest |
| 10 | `chat-ws` | [Port ticket, hub dan reconnect WebSocket Chat](issues/10-chat-ws.md) | KEL-237 | L | very-high | chat-rust | chat-rest |
| 11 | `identity-rpc` | [Port runtime dan semua RPC Identity](issues/11-identity-rpc.md) | KEL-238 | L | very-high | identity-rust | KEL-235 |
| 12 | `identity-auth` | [Port auth, sesi, reset password dan platform TOTP](issues/12-identity-auth.md) | KEL-238 | L | critical | identity-rust | identity-rpc |
| 13 | `identity-rbac` | [Port tenant, invitation, member dan role Identity](issues/13-identity-rbac.md) | KEL-238 | L | very-high | identity-rust | identity-auth |
| 14 | `identity-platform` | [Port kebijakan dan operator platform Identity](issues/14-identity-platform.md) | KEL-238 | L | very-high | identity-rust | identity-auth |
| 15 | `academic-catalog` | [Port katalog publik dan konfigurasi kelas Academic](issues/15-academic-catalog.md) | KEL-239 | L | very-high | academic-rust | KEL-235 |
| 16 | `academic-ops-read` | [Port pembacaan siswa, enrollment, sesi, dan laporan Academic](issues/16-academic-ops-read.md) | KEL-239 | L | very-high | academic-rust | academic-catalog |
| 17 | `academic-class-write` | [Port mutasi kategori, kelas, siswa, dan jadwal Academic](issues/17-academic-class-write.md) | KEL-240 | L | very-high | academic-rust | academic-catalog |
| 18 | `academic-enrollment` | [Port checkout, permintaan privat dan lifecycle enrollment](issues/18-academic-enrollment.md) | KEL-240 | L | critical | academic-rust | academic-class-write |
| 19 | `academic-session-write` | [Port reschedule, tutor, attendance dan report Academic](issues/19-academic-session-write.md) | KEL-240 | L | very-high | academic-rust | academic-ops-read, academic-class-write |
| 20 | `academic-workers` | [Port generation, reminder WIB, dan outbox Academic](issues/20-academic-workers.md) | KEL-240 | L | very-high | academic-rust | academic-enrollment, academic-session-write |
| 21 | `billing-reports` | [Port transaksi, ringkasan, CSV, wallet dan ledger Billing](issues/21-billing-reports.md) | KEL-241 | L | very-high | billing-rust | KEL-235 |
| 22 | `billing-ops-read` | [Port pembacaan operator, rekening, voucher dan withdrawal Billing](issues/22-billing-ops-read.md) | KEL-241 | M | high | billing-rust | billing-reports |
| 23 | `billing-invoice` | [Port invoice, voucher preview dan intent pembayaran Billing](issues/23-billing-invoice.md) | KEL-242 | L | very-high | billing-rust | billing-reports |
| 24 | `billing-callback` | [Port callback Duitku dan rekonsiliasi pembayaran Billing](issues/24-billing-callback.md) | KEL-242 | L | critical | billing-rust | billing-invoice |
| 25 | `billing-finance-write` | [Port mutasi voucher, refund, wallet dan withdrawal Billing](issues/25-billing-finance-write.md) | KEL-242 | L | critical | billing-rust | billing-invoice, billing-ops-read |
| 26 | `billing-workers` | [Port renewal, expiry, email dan recovery worker Billing](issues/26-billing-workers.md) | KEL-242 | L | critical | billing-rust | billing-callback, billing-finance-write |

[Framework, tool dan standar paritas](architecture.md)
