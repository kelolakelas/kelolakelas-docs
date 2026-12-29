## Background / Problem

Subtask implementasi KEL-240 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port transaksi pengelolaan kelas/kelas-wizard dan jadwal permanen.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Wizard dan CRUD menghasilkan state sama, tidak menambah row saat retry dan rollback parse/DB benar.
- [ ] Policy izin dan field response yang dipakai web editor cocok dengan Go.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-academic-service-rust](https://github.com/kelolakelas/kelolakelas-academic-service-rust). Sumber Go [kelolakelas-academic-service](https://github.com/kelolakelas/kelolakelas-academic-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-240.

### Urutan implementasi

1. Sumber cmd/server/routes.go, internal/repository/class_creation_store.go, handler/usecase kelas, jadwal dan student yang dipanggil Go. Cakup kategori, class-with-category/setup, update/publication/delete, student CRUD, permanent/tutor schedule variants.
2. Jaga idempotency key+payload, satu transaksi atomic, locks, UUID/references, validasi WIB dan batas slot/kapasitas, permission existing.
3. Uji replay lintas Go/Rust, update invalid rollback, concurrent write, kelas legacy dan route aliases.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-240.
