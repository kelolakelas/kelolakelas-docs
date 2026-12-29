## Background / Problem

Subtask implementasi KEL-238 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port HTTP tenant/RBAC berdasarkan scope dan permission, termasuk CRUD dan invite pengguna lama.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Parent/tenant admin/Teacher multitenant, invitation existing/new dan role revoke match dengan fixture Go.
- [ ] DB members dan Redis membuktikan scope, no duplicate grants dan cache invalidation lintas runtime.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-identity-service-rust](https://github.com/kelolakelas/kelolakelas-identity-service-rust). Sumber Go [kelolakelas-identity-service](https://github.com/kelolakelas/kelolakelas-identity-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-238.

### Urutan implementasi

1. Sumber kelolakelas-identity-service/cmd/server/main.go, usecase/repository tenant, role dan invitation. Inventaris register tenant, tenant public/settings/location, invitations create/verify/register/accept, members/tutors, permissions/roles.
2. Pertahankan assignment dan guard tenant scoping, Creator role limitations, invite reuse/expiry, role self-change restrictions, no duplicate membership, optional location client ke simulator.
3. Gunakan Redis key, payload JSON dan TTL existing. Invalidate cache yang dipakai proses Go/Rust dan uji stale verdict setelah role/membership berubah.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-238.
