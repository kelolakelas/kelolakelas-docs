# Discovery migrasi backend ke Rust

## Baseline

- Mode incremental, dengan inspeksi terarah di semua backend karena scope mencakup seluruh runtime. FOKUS adalah permintaan pengguna untuk rewrite API Gateway dan semua services ke Rust. Referensi aktif IDE adalah prompt eksekusi, sedangkan format rancangan mengikuti pedoman planning workspace.
- Ketujuh repo aplikasi, konsumen, dan dokumentasi disinkronkan ke main via fetch dan pull fast-forward. GitHub menampilkan nol PR terbuka di ketujuh repo saat snapshot. SHA dan perbandingan tercatat di [baseline.json](baseline.json).
- Rentang terhadap [run sebelumnya](../2026-10-31_1842/backlog.md) adalah web `8c42521b..2ca20fab`, gateway `d70421e3..36d56eff`, academic `2cd7b60c..f7eb995b`, docs `d8a15901..c3f69ccb`. Identity `7808fe51`, Billing `03fb0815`, dan Chat `2de8ce6e` tetap sama dan diperiksa karena masuk scope. AI orchestrator tercatat retired dari workflow.
- Linear KEL diperiksa pada backlog, unstarted, started, triage, serta completed/canceled sejak 31 Oktober 2026 pukul 18.42 WIB. Kueri status mengembalikan 4 backlog dan 14 selesai dalam jendela, serta 33 project. Pencarian Rust/rewrite/migrasi/cutover belum menemukan rewrite backend yang sama. KEL-100/101 membahas control plane konfigurasi platform dan tidak memblokir fase lokal.
- Sesuai arahan pengguna, fase ini lokal. Rust 1.100.1, Cargo, Compose v5.6.0 dan daemon Docker 29.8.2 tersedia. Startup penuh dan latensi baseline belum diuji. Panduan lokal existing memakai PostgreSQL dan Redis remote, sehingga fondasi perlu env serta data lokal khusus. [Setup lokal existing](../../../../LOCAL_DEVELOPMENT.md)

## Coverage

| Area | Status | Bukti | Implikasi / duplikasi |
| --- | --- | --- | --- |
| Gateway | Implemented | [Router](../../../../kelolakelas-api-gateway/internal/delivery/http/router.go), [proxy](../../../../kelolakelas-api-gateway/internal/delivery/http/handler/proxy_handler.go), [rate limiter](../../../../kelolakelas-api-gateway/internal/delivery/http/middleware/rate_limit_middleware.go) | Menetapkan trust boundary JWT, session check, Redis rate limit, public callback, dan WS upgrade. Pindahkan pertama dengan peer Go. KEL-100 mencakup kontrol konfigurasi, terpisah dari parity. |
| Identity | Implemented | [Server](../../../../kelolakelas-identity-service/cmd/server/main.go), [Tenant descriptor](../../../../kelolakelas-identity-service/pkg/proto/tenant/tenant_grpc.pb.go), [penyimpanan factor](../../../../kelolakelas-identity-service/internal/repository/platform_factor.go) | HTTP plus gRPC health, typed Tenant dan RPC Struct. Token, password, TOTP, cache RBAC dan data lama harus interoperabel. Sumber .proto checked-in belum ditemukan. |
| Chat | Implemented | [WS](../../../../kelolakelas-chat-service/internal/delivery/http/ws.go), [ticket](../../../../kelolakelas-chat-service/internal/chat/wsticket.go), [lifecycle](../../../../kelolakelas-chat-service/internal/postgres/private_lifecycle.go) | Ticket sekali pakai dan fan-out per proses, perlu cutover/drain satu revisi dan recovery via database. KEL-226 sudah menjadi bagian dari baseline. |
| Academic | Implemented | [Routes](../../../../kelolakelas-academic-service/cmd/server/routes.go), [approval](../../../../kelolakelas-academic-service/internal/usecase/private_schedule_request_usecase.go), [server/worker](../../../../kelolakelas-academic-service/cmd/server/main.go), [outbox](../../../../kelolakelas-academic-service/internal/repository/private_chat_outbox.go) | Pisahkan read core dari mutasi. Pertahankan kapasitas, pemilihan slot private, transaksi, dedup dan WIB. Academic ↔ Billing butuh mixed-stack tests. |
| Billing | Implemented | [Routes](../../../../kelolakelas-billing-service/cmd/server/routes.go), [lifecycle](../../../../kelolakelas-billing-service/internal/usecase/transaction_usecase.go), [server/worker](../../../../kelolakelas-billing-service/cmd/server/main.go), [rekonsiliasi](../../../../kelolakelas-billing-service/internal/repository/payment_reconciliation_repository.go) | Callback publik, invoice, wallet, ledger, refund, voucher, withdrawal dan job berisiko efek ganda. Read/report bisa divalidasi lebih awal. |
| Web | Implemented | [Gateway client](../../../../kelolakelas-web/lib/gateway.ts), [chat client](../../../../kelolakelas-web/lib/chat.ts), [recovery](../../evidence/kel223-chat-inbox-recovery.md) | Next.js mengandalkan envelope, Origin/host serta path API/WS stabil. Sebagian dokumentasi lama Chat mendahului permukaan web yang kini ada. Gunakan kode sebagai baseline. |
| CI dan data | Implemented | [Academic CI](../../../../kelolakelas-academic-service/.github/workflows/ci.yml), [Chat CI](../../../../kelolakelas-chat-service/.github/workflows/ci.yml), [Riwayat migration ledger](../../07-operations.md), [Timeout checkout](../../adr/0075-checkout-timeout-budget.md) | Perlu CI gabungan, skema lama/fresh, satu pemilik migrasi, dan drill rollback sebagian. Profil checkout terdokumentasi Duitku 30s, Academic 40s, gateway 50s, HTTP write 60s. Verifikasi profil dan grace SIGTERM aktual. |
| Stack lokal terisolasi | Not found | [Launcher Go](../../../../scripts/run-local.sh), [Setup lokal existing](../../../../LOCAL_DEVELOPMENT.md) | Launcher membaca env lama. Fondasi menetapkan Compose untuk infrastruktur dan pemilihan runtime lewat konfigurasi dev tersendiri. |

## Kandidat

| Kandidat | Asal/type | Dampak dan urgensi | Effort / complexity | Confidence | Dependency | Keputusan |
| --- | --- | --- | --- | --- | --- | --- |
| Fondasi kontrak dan stack lokal | Request / Refactor | Membuka validasi semua runtime | L / very-high | Tinggi | - | Draft |
| Gateway | Request / Refactor | Seluruh traffic publik | L / critical | Tinggi | Fondasi | Draft |
| Chat | Request / Refactor | Sesi WS dan delivery pesan | L / very-high | Tinggi | Gateway | Draft |
| Identity | Request / Refactor | Otoritas tenant dan session | L / critical | Tinggi | Gateway | Draft |
| Academic read core | Request / Refactor | Katalog dan administrasi | L / very-high | Tinggi | Gateway | Draft |
| Academic mutasi dan worker | Request / Refactor | Kapasitas, enrollment, jadwal, outbox | L / critical | Tinggi | Academic read, Chat, Identity | Draft |
| Billing read/report | Request / Refactor | Visibilitas transaksi dan finance | L / very-high | Tinggi | Gateway | Draft |
| Billing mutasi, callback dan worker | Request / Refactor | Pembayaran, ledger, efek eksternal | L / critical | Tinggi | Billing read, Academic mutasi | Draft |
| Boot seluruh Rust | Request / Refactor | Smoke test stack lokal dengan semua backend Rust | Tercakup pada finalisasi Billing | Tinggi | Seluruh migrasi lokal | Milestone selesai |
| Control plane konfigurasi | Discovery / Feature | Administrasi konfigurasi | - | Tinggi | - | Tolak duplikat KEL-100/101 |
| Deployment, broker WS, desain ulang API | Discovery / Refactor | Menambah perubahan di luar parity | - | Rendah untuk kebutuhan saat ini | - | Di luar scope |

## Status permintaan

| Request | Status | Bukti | Draft |
| --- | --- | --- | --- |
| Rewrite API Gateway dan semua service backend ke Rust secara lokal | Didraft | Lima backend Go dengan kontrak dan data aktif yang bisa diinventaris. Runtime dan saling-interop perlu pembuktian. | [Project dan 8 draft](backlog.md) |
