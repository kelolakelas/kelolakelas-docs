## Background / Problem

Subtask implementasi KEL-239 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Mulai paritas query dengan katalog dan kelas/jadwal read core.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Public hidden/visible dan protected scope match. Read query tidak mengubah fixture.
- [ ] Screenshot/smoke katalog dan editor class lewat gateway pada port lokal yang sama serta diff p95/query count.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-academic-service-rust](https://github.com/kelolakelas/kelolakelas-academic-service-rust). Sumber Go [kelolakelas-academic-service](https://github.com/kelolakelas/kelolakelas-academic-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-239.

### Urutan implementasi

1. Sumber cmd/server/routes.go, internal/usecase/{catalog_usecase,catalog_policy}.go, internal/repository/catalog_repository.go. Port public classes list/detail/reviews dan protected class/category/schedule list/detail termasuk editor scoped reads.
2. Pertahankan policy fail-closed, readiness Identity, class:read + schedule:read, pagination, DTO null/omitted, sort tie dan jadwal existing.
3. Gunakan Postgres 15 fixture dengan kelas group/private, dua tenant dan kebijakan gRPC Go. Read-only allowlist dan worker mati.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-239.
