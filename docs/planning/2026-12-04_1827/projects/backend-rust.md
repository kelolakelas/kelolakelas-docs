# Migrasi backend KelolaKelas ke Rust secara lokal

## Tujuan

API Gateway, Identity, Academic, Billing, dan Chat berjalan di Rust pada satu stack lokal. Kontrak HTTP, gRPC, WebSocket dan data lama tetap kompatibel. Sepanjang migrasi, setiap komponen dapat berganti Go/Rust secara independen untuk menguji interoperability dan rollback.

## Scope dan rancangan

- Pertahankan repositori yang ada. Satu workspace Cargo per repositori bila perlu memisahkan beberapa binary. Uji kandidat Tokio, Axum/Tower/Hyper, Tonic/Prost, SQLx/PostgreSQL, Serde, tracing, Redis client dan reqwest. Pilih versi stable yang dipin dan simpan lockfile.
- Usulan setup adalah Docker Compose untuk PostgreSQL, Redis, simulator Duitku dan penampung email. Jalankan proses Go/Rust secara lokal, dengan satu konfigurasi dev yang memilih runtime per komponen. Gunakan localhost dan env lokal yang terpisah dari kredensial di skrip lama. Konfirmasi boot menggunakan konfigurasi baru pada mesin bersih.
- Inventaris kontrak publik/internal, SQL, worker, perintah operator, konfigurasi dan peer. Pulihkan protobuf dari descriptor Go dan registrasi manual. Pertahankan nama layanan/metode, wire fields, semantik Struct, timeout dan gRPC status.
- Gunakan database terpisah per layanan stateful di PostgreSQL lokal, satu ledger dan runner migrasi per database, serta fixture sintetis untuk skema fresh dan versi lama. Kedua runtime perlu membaca dan memproses data yang ditulis runtime lainnya. Port runner SQL setelah ledger compatibility terbukti.
- Stub Duitku melayani invoice dan callback sintetis, termasuk signature, timeout dan replay. Email masuk ke sink lokal. Gunakan fixture untuk integrasi opsional seperti geocoding. Satu runtime per scope memiliki wewenang atas mutasi, callback dan keluarga worker.
- Next.js menjadi konsumen melalui URL gateway dan WebSocket lokal yang stabil. Deploy hosting, sandbox provider eksternal, UI, fitur baru, perubahan formula, provider baru, rotasi secret dan konsolidasi repo berada di luar fase ini.

## Milestone

| Urutan lokal | Pembuktian |
| --- | --- |
| Fondasi | Satu setup lokal untuk PostgreSQL, Redis, fixture, simulator, migrasi dan start/stop stack. Spike Rust berbicara dengan peer Go melalui HTTP/gRPC. |
| Gateway | Rust Gateway melayani semua downstream Go. URL lokal, status/error, callback simulasi, streaming dan WebSocket lulus. |
| Chat | Satu proses aktif memiliki REST, ticket/upgrade WS dan internal events. Reconnect memulihkan inbox setelah drain dan pergantian runtime. |
| Identity | Klien Go dan Rust lulus kontrak gRPC, sesi lama berfungsi, dan kedua runtime menerima token serta data dari runtime sebelumnya. |
| Academic | Katalog/read core lebih dulu, lalu checkout, write dan worker. Kapasitas, approval subset slot dan outbox tetap benar dengan Billing Go. |
| Billing | Read/report lebih dulu, lalu invoice, callback simulasi, mutasi dan worker. Saldo, ledger dan enrollment cocok di rekonsiliasi lokal. |
| Seluruh Rust | Semua backend dijalankan dari profil lokal Rust, migrasi/seed/admin terverifikasi dan browser menggunakan API/WS lokal. Go tersedia sebagai acuan parity selama fase pengembangan. |

## Kriteria selesai lokal

- Stack bisa di-bootstrap, di-seed dan dijalankan dari checkout bersih dengan instruksi terdokumentasi. Smoke test web menguji login/pindah tenant, katalog, checkout, enrollment dan chat.
- Suite membuktikan seluruh Go, kombinasi Go/Rust, perpindahan kembali ke Go setelah Rust sempat menulis, dan seluruh Rust. Cakup data lama, database fresh, timeout, retry, competing writes, SIGTERM dan restart.
- Jalankan cargo fmt, clippy, check/test, build --locked, audit dependency dan integration test PostgreSQL/Redis/gRPC sesuai komponen, beserta tes Go selama coexistence. Required GitHub Actions gate berlaku saat perubahan masuk PR sesuai aturan repo.
- Rekonsiliasi fixture menghasilkan nol selisih akses tenant, data dan saldo serta nol duplikasi efek eksternal. Catat p95, 5xx, backlog job dan reconnect WS terhadap baseline Go di mesin yang sama untuk mendeteksi regresi lokal.

## Ketergantungan dan risiko

Chat memakai ticket dan fan-out per proses. Billing menyatukan callback dan worker yang punya efek eksternal. Identity menjadi otoritas sesi dan tenant. Academic dan Billing saling memanggil, sehingga test harus membuktikan kedua arah dengan runtime campuran. [Matriks dependensi](https://github.com/kelolakelas/kelolakelas-docs/blob/main/docs/reference/dependency-matrix.md)

Urutan lokal dimulai dari fondasi, Gateway, Chat dan Identity, lalu read dan write Academic serta Billing. Issue project memuat lokasi sumber, urutan kerja dan test matrix masing-masing. Di checkout lokal, lihat catatan discovery dan prosedur startup di `kelolakelas-docs/docs/planning/2026-12-04_1827/`.
