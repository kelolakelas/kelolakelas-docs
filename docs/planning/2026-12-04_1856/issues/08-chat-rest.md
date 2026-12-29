## Background / Problem

Subtask implementasi KEL-237 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port REST dan PostgreSQL dengan klien Go Identity/Academic sebagai peer awal.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Rows percakapan/read/message dan response error cocok dengan Go di DB fresh dan legacy.
- [ ] Retry lintas runtime menghasilkan pesan yang sama tanpa jumlah row bertambah.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-chat-service-rust](https://github.com/kelolakelas/kelolakelas-chat-service-rust). Sumber Go [kelolakelas-chat-service](https://github.com/kelolakelas/kelolakelas-chat-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-237.

### Urutan implementasi

1. Sumber handler.go, store.go, pkg/academic/client.go dan pkg/grpcclient. Implementasikan conversation list/detail/create, messages, read state dengan actor tenant/parent dan pagination/message cursor.
2. Pertahankan default/max pagination dari Go, nullable versus omitted, unread_count, pembaruan read yang monotonic dan idempotency client_message_id. Cocokkan status first create/replay.
3. Tes Postgres dengan dua tenant, dua parent, race dua message retry, revokasi membership, dependency timeout dan NULL sender.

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
