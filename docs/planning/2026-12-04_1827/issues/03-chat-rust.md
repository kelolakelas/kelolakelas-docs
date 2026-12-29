## Background / Problem

Chat memiliki REST, WebSocket dan internal delivery. Ticket sekali pakai dan fan-out hidup di proses Chat.

## Goal

Inbox, pesan dan event realtime berjalan di Chat Rust dengan otorisasi dan delivery yang setara.

## Requirements

- Port conversation/list/detail/message/read, pagination, event dan internal notification/payment link/private request. Pertahankan idempotency key, read state, actor/tenant proof dan semantics reconnect.
- Arahkan REST, mint ticket, upgrade dan internal writes ke satu revisi aktif. Latih drain/reconnect dengan ticket baru pada gateway host yang sama.

## Acceptance Criteria

- [ ] Inbox dan riwayat existing muncul melalui Rust. Retry client_message_id/source_event_id tidak menambah row dan actor sistem lama tetap terbaca.
- [ ] Ticket expired/replayed ditolak. Revokasi membership berlaku pada frame queued dan permission outage sesuai baseline. Payload event yang dikonsumsi web tetap kompatibel.
- [ ] Setelah switch Go → Rust dan rollback, pesan in-flight dapat direkonsiliasi via polling/reconnect Postgres tanpa duplicate persisted message.

## Technical Notes

Area chat internal/chat/wsticket.go, internal/delivery/http/ws.go, internal/postgres/private_lifecycle.go. Weighted random lintas proses/revisi memisahkan penerbit dan konsumen ticket, sehingga drill memakai satu revisi aktif dan mengukur reconnect. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Inventaris expose REST dan request ke Identity/Academic berdasarkan `internal/delivery/http/handler.go`. Port pagination, message cursor, read marker, membership/role dan error dependency terlebih dahulu. Jalankan query dengan PostgreSQL lokal dan fixture kedua tenant serta parent.
2. Port message write dan channel internal notifications, payment link dan private request events. Pertahankan `client_message_id`, unique `source_event_id`, nullable system sender dan aturan actor/conversation. Auth proof Academic dan status invoice/due diperiksa ulang sebagaimana Go, termasuk setelah menunggu lock.
3. Port ticket dan hub WS. Gunakan TTL dan binding aktor/token existing, atomic single-use dalam proses, Origin/gateway chain, ping/pong, close/backpressure, token expiry, dan recheck akses sebelum frame queued dikirim. Pertahankan nama dan payload event `message.created` dan `conversation.read` dari client web.
4. Pada pengujian pergantian runtime, gunakan satu Chat aktif untuk REST/mint/upgrade/internal writes. Drain koneksi Go, pindah endpoint lokal ke Rust, mint ticket baru saat reconnect dan rekonsiliasi state dari DB. Ulangi kembali ke Go tanpa reset fixture.

### Sumber kode

- `kelolakelas-chat-service/internal/delivery/http/handler.go`, `internal/delivery/http/ws.go`, `internal/chat/wsticket.go`, `cmd/server/main.go`, `pkg/academic/client.go`, `pkg/grpcclient`.
- `kelolakelas-chat-service/internal/postgres/private_lifecycle.go`, `internal/postgres/payment_link.go`, `migrations/000003_notification.up.sql`, `migrations/000004_private_lifecycle.up.sql`.
- `kelolakelas-web/lib/chat.ts`, `kelolakelas-docs/docs/evidence/kel223-chat-inbox-recovery.md`.

### Matriks uji wajib

Lakukan replay sebuah event dari Academic dan retry message dengan client ID sama selama Go ke Rust dan Rust ke Go. Bandingkan jumlah row, room, payload, read markers dan unread count. Uji pagination older room, revoked membership sebelum read dan sebelum frame queued, missing membership, Identity/Academic timeout, ticket replay dua koneksi, TTL/expiry, ack putus, invoice sudah tidak payable dan reconnect setelah drain.

## Edge Cases

- WS in-flight, ticket sebelum cutover, message acknowledgement hilang, slow receiver, revokasi tenant di tengah koneksi.
- Invoice private kedaluwarsa sebelum link dikirim atau event dikirim ulang dari Academic.

## Testing / Validation

- [ ] Uji PostgreSQL, Go/Rust Identity dan Academic peers, web WS/polling, scope parent/tenant dan drill rollback dengan koneksi aktif.
- [ ] Cargo fmt/clippy/check/test, build --locked dan required CI gate.

## Out of Scope

- Broker realtime baru, penambahan multi-replica fan-out dan redesign inbox.
