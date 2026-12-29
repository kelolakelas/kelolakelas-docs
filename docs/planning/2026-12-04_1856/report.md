# Rencana repo terpisah dan issue vertikal

Lima repo Rust dibuat untuk Gateway, Chat, Identity, Academic dan Billing. Repo Go menjadi acuan kontrak yang dipin di fixture. Rancangan framework, tool dan prosedur verifikasi ada di [Rancangan](architecture.md). Tabel subtask, ownership dan dependency ada di [Backlog](backlog.md).

Delapan issue existing dipakai sebagai gate integrasi, dengan pekerjaan dipecah menjadi subtask terukur. Setiap subtask mendokumentasikan source Go, urutan port, fixture, kriteria hasil dan batas scope. Perubahan ini mempertahankan urutan penggantian backend lokal. Implementasi per repo dapat berjalan paralel setelah fondasi jika menggunakan peer Go yang sesuai.

Railway dan deployment produksi berada di luar rencana lokal. Selisih perilaku harus dipetakan, dites atau direkonsiliasi terhadap baseline Go sebelum gate parent dianggap selesai. Setup fixture dan binding crate lintas platform termasuk scope fondasi. [Discovery](discovery.md)

## Hasil GitHub dan Linear

| Repo | PR | Main | CI pascamerge |
| --- | --- | --- | --- |
| [kelolakelas-api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust) | [#1](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/1) | `5e6d147f944e` | [Lulus](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/47330179806) |
| [kelolakelas-chat-service-rust](https://github.com/kelolakelas/kelolakelas-chat-service-rust) | [#1](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/1) | `0f42dd9df53d` | [Lulus](https://github.com/kelolakelas/kelolakelas-chat-service-rust/actions/runs/47330183292) |
| [kelolakelas-identity-service-rust](https://github.com/kelolakelas/kelolakelas-identity-service-rust) | [#1](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/1) | `ddb5ec01074a` | [Lulus](https://github.com/kelolakelas/kelolakelas-identity-service-rust/actions/runs/47330180755) |
| [kelolakelas-academic-service-rust](https://github.com/kelolakelas/kelolakelas-academic-service-rust) | [#1](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/1) | `c5a3de12e366` | [Lulus](https://github.com/kelolakelas/kelolakelas-academic-service-rust/actions/runs/47330198348) |
| [kelolakelas-billing-service-rust](https://github.com/kelolakelas/kelolakelas-billing-service-rust) | [#1](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/1) | `4cb6d030cb3d` | [Lulus](https://github.com/kelolakelas/kelolakelas-billing-service-rust/actions/runs/47330203959) |

Seluruh main mewajibkan PR dan status gate, branch up-to-date, proteksi terhadap force push dan berlaku bagi admin. Kelima clone lokal bersih pada main. Scaffold menyediakan Rust 1.100.1 dan build CI; port layanan akan dikerjakan lewat subtask.

Project P-KEL-35 berisi 34 issue, termasuk 26 subtask baru dan delapan gate existing. Verifikasi pembacaan ulang mencocokkan deskripsi, repo labels, parent, estimasi dan 66 relasi blockedBy. Estimasi pada parent dikosongkan untuk mencegah penghitungan ganda. Verifikasi graph menyatakan tidak ada cycle. [Mapping](linear-sync.json)

Subtask pertama adalah KEL-244 untuk bootstrap lokal. KEL-247 menambah harness setelah bootstrap dan KEL-249 menguji serta memin stack dan protobuf. KEL-235 menutup fondasi dan membuka pengerjaan per repo dengan peer Go.
