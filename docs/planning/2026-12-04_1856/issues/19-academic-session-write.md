## Background / Problem

Subtask implementasi KEL-240 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port operasi sesi dan laporan yang tersisa dari allowlist.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Session/attendance/report state dan API cocok dengan Go. Tidak ada perubahan lintas tenant atau batch setengah applied.
- [ ] Satu event intent persist per operasi yang relevan, serta proof Chat context dan laporan tersedia.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-academic-service-rust](https://github.com/kelolakelas/kelolakelas-academic-service-rust). Sumber Go [kelolakelas-academic-service](https://github.com/kelolakelas/kelolakelas-academic-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-240.

### Urutan implementasi

1. Sumber cmd/server/routes.go dan attendance_report_routes.go, internal/repository/{session_repository,report_repository}.go. Cakup reschedule/delete, substitute tutor, bulk attendance, laporan, linked replacement dan notification intents.
2. Pertahankan active-membership check, offset WIB, row locks, student/tenant scope, nullable fields, orphan/predecessor dan status existing.
3. Kunci fixture session dua tenant, revoked Teacher, reassign/reschedule bersaing, sebagian attendance invalid, retry dan readback melalui Go.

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
