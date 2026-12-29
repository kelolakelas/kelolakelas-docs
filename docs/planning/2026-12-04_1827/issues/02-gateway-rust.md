## Background / Problem

Gateway menerima request web, callback, dan WebSocket serta meneruskan identitas tenant. Kontrak ini perlu dipertahankan saat web lokal berpindah runtime.

## Goal

Gateway Rust melayani seluruh route lokal untuk client dengan downstream Go dan dapat ditukar kembali ke Gateway Go.

## Requirements

- Pertahankan host dan route, urutan middleware, header context yang berasal dari JWT, session check, tenant/platform guard, CORS, request ID, trusted proxy dan key/TTL rate limit Redis.
- Port proxy HTTP dan WS, termasuk path/query, status/error envelope, streaming CSV, batas body, callback Duitku, Origin, timeout dan drain. Sanitasi log query serta header sensitif.
- Pertahankan readiness downstream termasuk konfigurasi Chat opsional dan uji startup, readiness dan shutdown lokal.

## Acceptance Criteria

- [ ] Go downstream lulus smoke dan contract suite melalui Rust. Tenancy, status 401/403/413/429/502/503/504 sesuai kasus baseline. Redis outage dan session-check outage punya semantik masing-masing.
- [ ] Callback tiba di Billing dengan body/field sesuai baseline. WS ticket upgrade, bad Origin dan koneksi saat drain lulus. Uji round trip Next.js menggunakan URL lama.
- [ ] Listener lokal bisa dikembalikan ke Go pada alamat yang sama dan permintaan mutasi tidak dikirim ulang otomatis.

## Technical Notes

Risiko blast radius dan salah trust tenant/IP. Sumber utama gateway internal/delivery/http/router.go, handler/proxy_handler.go dan middleware rate limit/auth. Gunakan shared Redis key compatibility selama coexistence. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Ekspor tabel route dari router Go. Catat method, matcher/path, query, upstream, auth, batas body, timeout dan route internal yang tidak dipublikasikan. Cakup health/ready, Swagger, katalog, auth/invitation, platform, tenant, billing callback dan WS.
2. Implementasikan lifecycle dan middleware dalam urutan semantik Go. Buang header context yang dikirim klien, verifikasi JWT lalu gunakan tenant ID dari claim valid, lakukan session check Identity untuk route protected, dan bedakan token revoked dari dependency outage. Rekam request ID dan metadata scrubbed.
3. Samakan CORS, trusted proxy/IP dan key/TTL limiter Redis. Uji limit lintas dua proses; kebijakan ketika Redis mati ditentukan baseline Go. Tidak mengubah auth saat cache/rate limiter gagal.
4. Implementasikan proxy dengan request deadline/response streaming, upgrade WS dan Origin check yang terpisah dari deadline HTTP reguler. Pertahankan request mentah/query yang ditandatangani callback, status/header upstream, CSV attachment dan encoding. Hapus hop-by-hop headers sesuai perilaku proxy dan jangan retry write.
5. Jalankan seluruh downstream Go dan arahkan Next.js ke Gateway Go lalu Rust di `localhost:8000`. Uji readiness untuk Chat configured/optional dan downstream unavailable. Latih stop listener, drain dan switch kembali ke Go memakai endpoint sama.

### Referensi dan kontrak

- `kelolakelas-api-gateway/internal/delivery/http/router.go`, `handler/proxy_handler.go` di direktori HTTP, middleware auth/rate limit/access log, `cmd/server/lifecycle.go`, `internal/delivery/http/readiness.go`.
- `/api/v1/internal/session/check` adalah panggilan internal ke Identity. `POST /api/v1/billing/webhooks/duitku` tetap route publik. `GET /api/v1/chat/ws` upgrade memakai ticket, sedangkan mint ticket adalah route protected. Ambil path mint dan route lainnya dari source aktif.
- Rujuk `kelolakelas-docs/docs/adr/0075-checkout-timeout-budget.md` untuk urutan timeout. Verifikasi profil lokal dan precedence env sebelum menetapkan nilai.

### Matriks uji wajib

Uji valid/expired/revoked JWT, tenantless platform, pending factor, dua tenant, header palsu, X-Forwarded-For pada proxy trusted dan untrusted, limit Redis dan Redis down, Identity session down, timeout HTTP, body tepat batas dan melewati batas, 404/405, query berulang, CSV besar, callback form mentah, WS Origin diterima/ditolak serta drain. Simpan expected Go dan hasil Rust untuk setiap baris.

## Edge Cases

- X-Tenant-ID atau internal credential dari klien, JWT revoked/tenantless, Redis putus.
- Slow upstream, request/callback terputus, body oversized, websocket long-lived ketika SIGTERM.

## Testing / Validation

- [ ] Jalankan contract, negative authorization, timing dan proxy tests dengan seluruh Go, lalu uji pergantian Go/Rust lokal pada port yang sama.
- [ ] Jalankan cargo fmt/clippy/check/test, build --locked dan required CI gate.

## Out of Scope

- Pindah database, service mesh, perubahan public host dan UI.
