# Rancangan rewrite Rust lokal

Status rancangan disetujui untuk scope lokal. Versi dependency selain toolchain adalah kandidat sampai spike lintas bahasa. Bukti layanan baru hanya scaffold repository.

## Repo dan ownership

| Komponen | Sumber Go | Target Rust | Ownership tambahan |
| --- | --- | --- | --- |
| Gateway | `kelolakelas-api-gateway` | [api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust) | `ops/local/` untuk Compose, launcher, fixture dan contract harness lintas stack |
| Chat | `kelolakelas-chat-service` | [chat-service-rust](https://github.com/kelolakelas/kelolakelas-chat-service-rust) | REST, outbox consumer, WebSocket |
| Identity | `kelolakelas-identity-service` | [identity-service-rust](https://github.com/kelolakelas/kelolakelas-identity-service-rust) | Sumber protobuf dan descriptor versi immutable |
| Academic | `kelolakelas-academic-service` | [academic-service-rust](https://github.com/kelolakelas/kelolakelas-academic-service-rust) | Catalog, enrollment, attendance, job Akademik |
| Billing | `kelolakelas-billing-service` | [billing-service-rust](https://github.com/kelolakelas/kelolakelas-billing-service-rust) | Finance, Duitku, settlement dan job Billing |

Repositori Rust ber-visibilitas publik mengikuti repo Go. Masing-masing build independen dengan Cargo.lock dan toolchain dipin. Fase lokal menggunakan checkout Go sebagai oracle dan sumber SQL existing. Next.js tetap mengakses gateway dan WebSocket dengan URL lokal yang stabil. Belum ada penulisan database atau deploy layanan.

## Framework dan tool

| Cakupan | Pilihan | Instruksi implementasi |
| --- | --- | --- |
| Runtime dan HTTP | Rust 1.100.1, edition 2024, Tokio 1, Axum 0.8, Tower 0.5, Hyper 1 | Satu package per repo dan satu binary aplikasi ketika runtime dimulai. Pisahkan modul HTTP/config/clients/store/domain/worker sesuai komponen. Gunakan error responder eksplisit untuk paritas body, status dan default extractor. Tambah crate internal hanya jika batas ownership nyata. |
| Proxy Gateway | Hyper/hyper-util, http-body-util, Tower dan redis async | Stream request/response dan upgrade melalui socket. Batasi body dan deadline sesuai Go. Gunakan reqwest sebagai client service biasa bila cocok, dengan redirect/decompression/retry eksplisit untuk call yang sensitif terhadap wire. |
| Data | SQLx PostgreSQL 0.9 kandidat, uuid, serde/serde_json, chrono dan chrono-tz bila diperlukan | Gunakan SQL yang bisa disandingkan dengan query Go. Pakai query_as/DTO typed dan PG integration tests. Query compile-time SQLx hanya dengan metadata offline yang dipelihara. Reuse SQL migrations, ledger, defaults, constraints dan transaction boundaries. Nominal uang memakai integer dengan checked arithmetic. |
| gRPC | Tonic 0.14, Prost/prost-types, tonic-health, tool `protoc` yang dipin oleh foundation | Identity Rust memiliki definisi canonical. Pulihkan from Go descriptor dan Struct registration, hasilkan descriptor set dan uji wire/codes dengan peer Go. Konsumen pin sumber protobuf atau artifact dengan digest dan bisa build sendiri. Gunakan `tonic-prost`/`tonic-prost-build` bila cocok pada keluarga ini. |
| JWT, RBAC dan TOTP | jsonwebtoken dengan backend crypto eksplisit, bcrypt, aes-gcm, HMAC/SHA dan Redis async | Identity menerbitkan claim yang sama. Gateway dan Chat memvalidasi dengan fixture Go per scope. Buat tes format lama dan dua arah. Jangan memindahkan secret fixture ke source public. Cache key/payload/TTL existing. |
| HTTP eksternal | reqwest dengan TLS rustls untuk Academic/Billing/Chat/Identity, penerapan timeout context | Local Duitku simulator, Resend sink dan fixtures Maps. Replay payment signature dengan encoding dan payload existing. Hindari retry mutasi otomatis. |
| Observability | tracing/tracing-subscriber dan request ID existing | Jangan log bearer, query ticket/invitation, raw provider payload, password atau data kelas private. Bandingkan observasi dengan Go dan catat p95 serta 5xx sebagai baseline lokal. |
| Verifikasi | cargo fmt/clippy/test/build --locked, Docker Compose CLI, PostgreSQL fixture, Redis, Go reference, Playwright existing bila relevan | Cargo.lock per repo, gunakan cargo audit atau cargo deny untuk dependency checking setelah dependency awal masuk. Jadikan fixture/simulator dan test suite satu sumber, dengan tes PostgreSQL nyata untuk isolation dan locks. GitHub job `gate` wajib untuk PR ke main. |

Cargo registry menampilkan Axum 0.8.9, SQLx 0.9.1 dan Tonic 0.14.9 saat discovery. Foundation harus merekam final lockfile Linux dan macOS arm64, feature flags minimum, kompatibilitas TLS/Axum/Tonic dan cara provisioning protoc. Rust 1.100.1 terverifikasi pada scaffold lokal, sementara implementasi gabungan library membutuhkan spike. Alternatives yang dinilai saat spike adalah Diesel untuk SQL dan Actix untuk HTTP. SQLx dan Axum dipilih untuk kontrol proxy/SQL async dan integrasi Tokio/Tower, dengan overhead query dan tracing diukur di fixture.

## Paritas tanpa area tak terpetakan

1. Buat inventaris machine-readable dengan stable ID per HTTP method/template, RPC, event WS, worker, konfigurasi/env, migration/seed/CLI dan panggilan peer/provider. Mulai dari router dan startup Go aktif, catat SHA, caller, guard, field/status/header, side effect, fixture, owner issue dan destination Rust.
2. Setiap task mengisi matriks input, expected Go, actual Rust, state SQL/Redis dan efek eksternal untuk jalur sukses, unauthorized, invalid input, timeout, retry dan concurrency yang berlaku. Pastikan output null, absent, empty, sort, UTC/WIB, numeric cents, JSON and CSV bytes diperlakukan sesuai kontrak. Hanya normalisasi field nondeterministik yang didokumentasikan.
3. Harness membandingkan clean baseline Go dengan kandidat Rust memakai reset fixture yang sama. Untuk kompatibilitas state, gunakan DB fixture yang sama melewati pergantian Go–Rust–Go. Pakai clock yang dikontrol, provider stub dan DB asli. Canonical writes/callbacks/job hanya satu pemilik per scope. Jangan replay mutasi ke dua runtime hidup.
4. Setiap gate induk menolak baris kontrak tanpa pemilik, tanpa evidence, route yang hanya berhasil lewat fallback atau selisih perilaku tanpa keputusan yang eksplisit. Source Go yang berubah sejak baseline harus disinkronkan dan dipetakan sebelum gate. Kriteria hijau memerlukan semua baris in-scope, skema fresh/legacy dan kombinasi peer yang dibutuhkan.
5. KEL-242 menutup dengan full Go, setiap mixed pair kritis, seluruh Rust + Next.js, boot dari checkout bersih, provider/WS end-to-end, data hasil Rust kembali dibaca Go dan rekonsiliasi final. Catat bukti fixture lokal. Railway dan deployment produksi berada di luar fase ini.

## Efisiensi pengerjaan

- Satu launcher dan satu repositori pemilik fixture. Compose menyalakan PostgreSQL per versi Go yang relevan, Redis dan dua simulator. Task domain fokus port vertikal dan membaca langsung kontrak fixture. Hindari reusable crate lintas semua repo sebelum ada tipe yang berulang stabil.
- Scope read-only boleh berjalan pada listener/candidate terpisah memakai allowlist method/template dari harness. Uji worker benar-benar mati dan gunakan DB read-only bila sesuai. Gunakan Go peer sampai versi Rust tersedia. Root issues menjaga urutan switch lokal sesuai project.
- Retain SQL dan migration/seed existing. Verifikasi Postgres 15 untuk Academic dan 16 untuk Identity/Billing sesuai CI serta Chat sesuai job existing. Port operator tooling baru hanya dengan ledger parity dan diff state. Jangan ubah format schema untuk menutupi port yang belum kompatibel.
- Jalankan unit/contract yang terpengaruh per child, pull-request gate, kemudian full mixed-stack sekali per parent dan final. Semua bukti menyebut SHA baseline, SHA Rust, profil, perintah, kasus gagal dan hasil.

[Backlog dan dependency](backlog.md)
