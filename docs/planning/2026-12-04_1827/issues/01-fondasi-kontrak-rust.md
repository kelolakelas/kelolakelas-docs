## Background / Problem

Kelima backend Go memiliki kontrak serta pekerjaan operasional yang tersebar di kode. Gateway dan peer Go perlu tetap interoperabel pada setiap gelombang.

## Goal

Punya baseline kontrak, toolchain Rust dan stack lokal terisolasi untuk menguji setiap pergantian backend.

## Requirements

- Inventaris semua route, RPC, WS, konfigurasi, dependency, efek samping, worker, SQL/migration ledger dan tooling operator. Tetapkan pemilik kontrak dan proses memperbarui baseline saat main berubah.
- Rekonstruksi protobuf dari descriptor Go dan registrasi Struct. Buat fixture tersanitasi untuk PostgreSQL fresh dan legacy, Redis, JWT, error response, provider dan data in-flight.
- Siapkan Docker Compose untuk PostgreSQL, Redis, simulator Duitku dan email sink. Tambahkan env lokal mandiri, wrapper start/stop yang memilih Go/Rust per komponen, migrate/seed, serta startup readiness dan teardown. Rekam baseline Go.

## Acceptance Criteria

- [ ] Daftar kontrak versi awal merujuk SHA tiap komponen dan mengklasifikasikan efek samping tiap entrypoint. Spike mendemokan Go ↔ Rust HTTP/gRPC dan akses fixture PostgreSQL.
- [ ] Artifact Rust reproducible, toolchain dipin, dan kontrak berjalan di required CI gate bersama cek Go. Snapshot sanitasi atau fixture sintetis punya prosedur refresh dan pembersihan.
- [ ] Stack dapat di-bootstrap dari checkout bersih, dialihkan bolak-balik Go/Rust, dan di-reset ke fixture awal. Callback, email dan worker lokal terisolasi. ADR dan runbook mencatat dependensi dan hasil smoke test.

## Technical Notes

Usulan Tokio/Axum/Tonic/SQLx perlu spike. Pertahankan migration ledger dan binary per repo selama coexistence. Audit kompatibilitas terhadap penggunaan gRPC manual dan data outbox. Area sumber meliputi router setiap repo dan matriks dependency docs. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Baca AGENTS.md, panduan lokal, matriks dependency, CI dan sumber route/migrasi. Catat SHA Go dari main. Rekam baseline sebelum menambah behavior Rust.
2. Tambahkan bootstrap Compose untuk PostgreSQL dengan empat database layanan, Redis, simulator Duitku dan sink email. Ekspor port ke loopback bila perlu untuk proses host. Tambahkan env contoh khusus fixture dan konfigurasi runtime eksplisit per komponen. Target DB lokal harus dapat dikenali sebelum migrate/seed.
3. Dokumentasikan urutan Identity HTTP 8080 + gRPC 50051, Billing 8082, Academic 8081, Chat 8083, Gateway 8000, Next.js 3000. Gunakan readiness probe yang cocok dengan baseline sebelum start peer. Gateway dan browser WebSocket menggunakan host/port yang stabil selama pergantian proses. Jalur Compose boleh memakai DNS jaringan internal.
4. Jalankan migration runner yang tersedia. Identity, Academic dan Billing punya `make migrate-up` dan `make seed`; gunakan jalur existing Chat setelah memeriksa Makefile dan direktori migrations. Ambil fixture fresh dan legacy per layanan. Pakai Redis namespace atau instance fixture yang dapat direset independen. Verifikasi `schema_migrations` dan dirty flag sebelum dan sesudah switch.
5. Buat inventaris dengan minimal kolom service, method/path atau RPC/event, caller, guard, status/shape, perubahan state, provider/worker, fixture dan pemilik. Cocokkan dengan router yang benar-benar dimount. Ekstrak descriptor Tenant dari Go dan RPC manual google.protobuf.Struct dari registrasi server serta client. Buktikan typed RPC dan Struct dengan client Go dan Rust.
6. Buat harness yang menyimpan hasil referensi Go dan membandingkan Rust. Normalize nilai nondeterministik yang terbukti setara, misalnya request ID atau waktu yang dipakukan oleh fixture. Assert tetap untuk status, null versus omitted, urutan, field tipe data, status RPC dan perubahan DB. Untuk mock Duitku sediakan invoice VA/QRIS/card, callback lokal bertanda tangan, antrean replay, timeout sengaja dan pencatat pemanggilan. Email sink menyimpan jumlah dan jenis pesan.
7. Definisikan mekanisme dev untuk fase read-only. Jika dua runtime harus aktif bersamaan, beri listener Rust port kedua dan delegasikan route yang sudah dibuktikan lewat allowlist method/path lokal. Otorisasi gateway tetap berlaku, route lain tetap ke runtime pemilik, dan request gagal tidak otomatis diteruskan ulang. Dokumentasikan cara memilih seluruh backend Go, campuran, dan seluruh Rust.
8. Catat ADR singkat berisi toolchain, pilihan runtime per repo, runner migrasi dan batas rollback. Sediakan perintah bootstrap, test, reset fixture serta matikan stack yang bisa diulang dari checkout bersih. Simpan evidence tanpa token/kredensial.

### Sumber kode

- `LOCAL_DEVELOPMENT.md`, `scripts/run-local.sh`, `kelolakelas-web/lib/gateway.ts`, `kelolakelas-web/lib/chat.ts`.
- `kelolakelas-api-gateway/internal/delivery/http/router.go`, `kelolakelas-identity-service/cmd/server/main.go`, `kelolakelas-academic-service/cmd/server/routes.go`, `kelolakelas-billing-service/cmd/server/routes.go`, `kelolakelas-chat-service/internal/delivery/http/handler.go`.
- `kelolakelas-docs/docs/reference/dependency-matrix.md`, `kelolakelas-docs/docs/07-operations.md`, `kelolakelas-docs/docs/adr/0075-checkout-timeout-budget.md`.

### Bukti yang harus dilampirkan

Catat command dan output ringkas untuk bootstrap dua kali, stack Go melalui gateway, spike mixed RPC, DB fresh/legacy, switch dan reset fixture. Sertakan matriks route/RPC, versi image dan Rust, daftar worker, serta baseline p95/5xx dan jumlah efek samping sintetis.

## Edge Cases

- Port lokal sudah dipakai, image belum tersedia atau PostgreSQL gagal menerima koneksi sebelum migration.
- Legacy schema head berbeda atau dirty, timeout berubah, env mengarah ke database remote, payload timestamp/nullable berbeda.

## Testing / Validation

- [ ] Rekam hasil golden contract dengan referensi Go, mixed-stack spike, cargo fmt/clippy/check/test, build --locked, dependency audit dan tes Go.
- [ ] Uji restore database fixture, simulasi gRPC timeout dan perpindahan artifact atas seed yang sama.

## Out of Scope

- Deployment hosting, control plane admin KEL-100/101, rotasi secret dan perubahan skema produk.
