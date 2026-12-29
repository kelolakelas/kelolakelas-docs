# Discovery repo Rust dan pembagian kerja

- Permintaan pengguna menambahkan satu repo Rust per rewrite, pemilihan framework/tool, cakupan paritas menyeluruh, dan pecah task besar pada project [P-KEL-35](https://linear.app/farid-zamani/project/migrasi-backend-kelolakelas-ke-rust-secara-lokal-6bf8d993c076).
- Baseline incremental tetap pada lima repo Go yang sama. SHA di [baseline](baseline.json). Discovery membaca ulang route, startup, konfigurasi, SQL dan tests relevant. KEL-235 sampai KEL-242 sudah ada di Backlog saat perubahan planning dimulai. Rencana lama tersimpan di [run sebelumnya](../2026-12-04_1827/report.md).
- Repo Go milik `kelolakelas` ber-visibilitas publik dan menggunakan proteksi main dengan check `gate`. Namespace lima repo Rust belum ada sebelum dibuat. Repo baru memakai visibilitas yang sama dan kondisi proteksi yang setara.
- Registri Cargo dan instalasi Rust lokal hanya membuktikan versi yang tersedia. Interoperabilitas crate dan build platform divalidasi pada task foundation.

| Area | Status Go | Bukti utama | Cakupan berikutnya |
| --- | --- | --- | --- |
| Gateway | Implemented | `internal/delivery/http/router.go`, `handler/proxy_handler.go`, middleware, readiness | Config/manifest, HTTP proxy, auth/Redis, WS |
| Chat | Implemented | `internal/delivery/http/handler.go`, `ws.go`, `internal/chat/wsticket.go`, `internal/postgres` | REST, internal events, WS |
| Identity | Implemented | `cmd/server/main.go`, `pkg/proto/tenant`, `internal/delivery/grpc`, JWT dan repositori factor/reset | Runtime/RPC, sesi, tenant/RBAC/invitation, platform |
| Academic | Implemented | `cmd/server/routes.go`, `attendance_report_routes.go`, `main.go`, repositori workers | Public/core reads, operational reads, CRUD, enrollment, sessions/reports, jobs |
| Billing | Implemented | `cmd/server/routes.go`, `main.go`, `pkg/duitku`, repositori finance dan job | Queries, operator reads, invoice, callback, mutasi, jobs |
| Web dan lokal | Implemented | `LOCAL_DEVELOPMENT.md`, `scripts/run-local.sh`, Next.js `lib/gateway.ts` dan `lib/chat.ts` | Satu Compose/harness dengan DB lokal dan dua runtime yang bisa dipilih |
| Staging dan provider riil | Out of scope | Keputusan scope lokal pengguna | Simulator dan fixture lokal |

Pecahan dipilih berdasarkan batas transaksi, proses dan dependency agar dapat diuji secara vertikal. Efisiensi datang dari parallel development dengan peer Go setelah fondasi, pemilik tunggal atas route/mutasi/worker, dan satu harness lintas repo. Detail kandidat dan dependency ada di [Backlog](backlog.md).
