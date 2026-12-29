## Background / Problem

Subtask implementasi KEL-235 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Buat ops/local/ di Gateway Rust untuk PostgreSQL, Redis, Compose, env contoh, restore/seed fixture, start/stop, dan runtime map. Jalankan Go dulu dengan dependency lokal.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Checkout bersih membangun stack Go dan health/ready sesuai kode, dengan startup yang bisa diulang.
- [ ] Reset fixture deterministik, migrasi/seed dapat diverifikasi, invalid target DB fail-fast, perintah start/stop dan port override terdokumentasi.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust). Sumber Go [kelolakelas-api-gateway](https://github.com/kelolakelas/kelolakelas-api-gateway). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-235.

### Urutan implementasi

1. Baca LOCAL_DEVELOPMENT.md dan scripts/run-local.sh. Buat env fixture eksplisit agar launcher tidak mewarisi DB remote atau memakai provider sungguhan.
2. Pakai Postgres 15 untuk Academic dan 16 untuk Identity/Billing sesuai CI existing. Konfirmasi versi Chat. Satu DB/schema ownership per service, Redis fixture namespace, loopback 8000/8080/8081/8082/8083/50051 dan web 3000.
3. Pertahankan runner SQL existing dan ledger. Jalankan seed repeatable; kumpulkan schema/head/dirty tanpa menyalin file env. Catat readiness, owner migrasi dan shutdown.
4. Sediakan mode all-Go, campuran dan all-Rust dengan daftar komponen serta deteksi port. Boot dependency→Identity→Billing/Academic→Chat→Gateway→Web dan pindah proses per komponen.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-235.
