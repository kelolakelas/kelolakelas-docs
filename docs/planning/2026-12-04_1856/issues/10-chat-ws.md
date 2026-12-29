## Background / Problem

Subtask implementasi KEL-237 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port ticket single-use dan hub runtime dengan Axum/Tokio.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Socket/browser test mencakup role revocation sesaat sebelum frame queued, outage, backpressure dan reconnect.
- [ ] Event yang terlewat dapat dibaca kembali dari DB dan retry tidak menggandakan message saat switch.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-chat-service-rust](https://github.com/kelolakelas/kelolakelas-chat-service-rust). Sumber Go [kelolakelas-chat-service](https://github.com/kelolakelas/kelolakelas-chat-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-237.

### Urutan implementasi

1. Sumber internal/delivery/http/ws.go dan internal/chat/{wsticket,wshub}.go. Pertahankan TTL dan binding token/actor, atomically consume sebelum upgrade, connection ceiling, ping/pong, expiry, frame cap, backpressure dan close codes.
2. Revalidasi scope sebelum outbound queued frame. Pertahankan nama/payload `message.created` dan `conversation.read` yang dibaca web. Jangan simpan ticket di log atau DB.
3. Jalankan satu Chat aktif untuk mint, upgrade, REST dan event internal ketika switch. Uji drain, invalid ticket, replay, reconnect dengan ticket baru, polling/reconciliation dan expiry dengan peer Go/Rust.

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
