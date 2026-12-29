## Background / Problem

Subtask implementasi KEL-235 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Satu harness lintas repo di ops/local/ menjadi acuan untuk seluruh subtask. Pakai fixture sintetis, live listeners dan DB nyata.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Go vs Go pada fixture identik lulus, perbedaan golden yang sengaja dibuat gagal dan dilaporkan dengan stable ID.
- [ ] Laporan coverage menolak kontrak tanpa owner/evidence, menangkap data legacy/fresh, auth failure, timeout, replay dan state transition.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust). Sumber Go [kelolakelas-api-gateway](https://github.com/kelolakelas/kelolakelas-api-gateway). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-235.

### Urutan implementasi

1. Tetapkan manifest machine-readable berisi stable ID, owner, version SHA, caller, method/template/RPC/event, guard, input/output, SQL/Redis/sink dan expected error. Inventaris route, worker, config, migrasi/CLI dan provider dari router/main Go.
2. Buat capture/replay Go lawan kandidat pada fixture reset. Implementasikan diff status/headers/body/RPC/DB state/event; normalize field tak deterministik secara eksplisit dan catat baseline pin.
3. Buat Duitku simulator dengan VA/QRIS/card, signed callback, duplicate/late/out-of-order dan timeout serta email sink. Semua dummy. Masukkan barrier untuk worker dan clock controllable bila perlu.
4. Untuk read-only gunakan allowlist method/template dan candidate port berbeda. Satu owner untuk write/callback/worker; jangan fan-out write atau fallback request saat gagal.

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
