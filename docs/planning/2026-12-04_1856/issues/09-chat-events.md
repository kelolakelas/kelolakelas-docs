## Background / Problem

Subtask implementasi KEL-237 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port tiga handler internal dengan proof dan dedup yang konsisten.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Event duplicate, late atau expired menghasilkan state yang sama dengan Go. Tidak ada pesan ekstra atau leak scope.
- [ ] Sink dan audit fixture membuktikan actor, room, ordinal dan event ID yang sama.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-chat-service-rust](https://github.com/kelolakelas/kelolakelas-chat-service-rust). Sumber Go [kelolakelas-chat-service](https://github.com/kelolakelas/kelolakelas-chat-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-237.

### Urutan implementasi

1. Sumber internal/delivery/http/handler.go dan internal/postgres/{private_lifecycle,payment_link,store}.go, migrations 3/4. Pertahankan credentials nonempty/constant-time, source_event_id, ordinal, room, actor dan expired/no-op behavior.
2. Validasi proof Academic serta status dan deadline invoice kembali setelah menunggu lock. Jaga uniqueness dan ON CONFLICT saat request replay.
3. Simulasikan Academic Go dan Rust payload, expiry selama lock, race event dan rollback tanpa reset DB.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-237.
