## Background / Problem

Read Billing menampilkan transaksi, payment instructions, agregat, CSV, wallet, rekening dan antrean keputusan dengan izin serta masking.

## Goal

Pembacaan Billing yang terbukti bebas efek tulis bisnis dapat dialihkan ke Rust dan menghasilkan hasil rekonsiliasi setara.

## Requirements

- Port kelompok read/report berdasarkan route inventory, termasuk tenant, parent dan platform guard. Pertahankan paginasi, sorting, error, per-currency, UTC date boundaries dan format ekspor CSV.
- Gunakan data legacy, transaksi pending/paid, wallet/ledger historis dan model masking untuk uji silang. Jalankan dalam mode read dengan provider dan worker nonaktif.

## Acceptance Criteria

- [ ] CSV dan total agregat cocok terhadap Go dengan fixture identik, termasuk tanggal bayar versus tanggal dibuat, batas hari dan mata uang. Saldo/ledger dan informasi pembayaran lama sama.
- [ ] Role, member dan tenant scope terjaga. Data rekening tetap disamarkan dan tiap peran hanya membaca data yang diizinkan.
- [ ] Routing dapat dikembalikan ke Go tanpa mengubah state ledger atau mengaktifkan worker.

## Technical Notes

Area billing cmd/server/routes.go, internal/delivery/http handler dan transaction/wallet repository. Verifikasi otorisasi dan efek tulis tiap endpoint berdasarkan alur kode. Existing ekspor menjadi golden result. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Ambil allowlist dari route Billing. Utamakan list/detail/summary/export transaksi, wallet/ledger, bank accounts, vouchers, withdrawals tenant/platform dan diagnostics internal read. Gunakan route/guard asli. Evaluasi POST internal preview/recovery dari kode dan catat assignment eksplisit ke read atau write issue.
2. Port query layer dan response. Pertahankan tanggal UTC dan kolom waktu sesuai status, grouping per currency, pagination/count/sort, zero-wallet behavior, required permission dan penerapan parent ownership. Gunakan integer minor units dan field masking existing.
3. Cocokkan bytes CSV untuk fixture deterministic dan assert content type, filename/header, escaping, urutan, status serta streaming behavior. Static `/transactions/summary` dan `/transactions/export` tidak jatuh ke parser ID.
4. Jalankan hanya route read allowlist pada Rust dengan worker mati dan tanpa kredensial provider riil. Go tetap menangani write. Lakukan smoke web finance tenant/platform dan uji paritas terhadap data nil/legacy sebelum switch dan switch balik.

### Sumber kode

- `kelolakelas-billing-service/cmd/server/routes.go`, `internal/delivery/http/middleware/permission_middleware.go`, `internal/delivery/http/handler/transaction_handler.go`, `internal/repository/transaction_repository.go`, `internal/repository/withdrawal_repository.go`.
- `kelolakelas-docs/docs/adr/0058-tenant-transaction-paid-date-filter-and-csv-export.md`, `kelolakelas-docs/docs/adr/0024-billing-read-permission-on-tenant-transaction-reads.md`, `kelolakelas-docs/docs/adr/0039-tenant-sales-summary-per-currency-utc.md`.

### Matriks uji wajib

Fixture dua tenant, parent transaksi owned/unowned, role without billing:read/withdraw, platform factor aktif/revoked, database kosong, multicurrency, paid/pending/cancelled di awal/akhir UTC, rekonsiliasi operator lewat credential internal, parameter transaksi CSV invalid dan data bank masked. Bandingkan response dan state DB sebelum/sesudah pada Go dan Rust.

## Edge Cases

- Data lintas tanggal UTC, transaksi void/pending, wallet kosong, beberapa currency, permission dependency gagal, CSV besar.

## Testing / Validation

- [ ] Jalankan fixture PostgreSQL, contract/query tests dan smoke web tenant finance dengan komparasi nominal integer, tanggal dan metadata paging.
- [ ] Cargo fmt/clippy/check/test, build --locked dan required CI gate.

## Out of Scope

- Mutasi keuangan, callback provider dan job Billing.
