## Background / Problem

Identity mengotorisasi tenant/platform, menerbitkan sesi dan menyimpan akun serta TOTP lama. Academic, Billing dan Chat memakai layanan gRPC Identity.

## Goal

Identity Rust melayani seluruh HTTP/gRPC dan menjadi otoritas sesi serta permission yang kompatibel dengan Go.

## Requirements

- Uji dahulu RPC readiness/read di lingkungan terisolasi. Port HTTP login/registrasi/reset/invitation, session check/switch, RBAC, manajemen tenant, kebijakan dan admin platform, serta seluruh RPC termasuk Tenant dan layanan Struct.
- Pertahankan klaim/signer JWT, format bcrypt, format AES-GCM TOTP, factor version, expiry, session-valid-after dan Redis permission invalidation.
- Uji operator migration/seed/admin dengan data existing dan catat cara menjalankannya selama rollback.

## Acceptance Criteria

- [ ] Gateway dan seluruh klien Go/Rust yang diinventaris menerima status/code serta format gRPC sesuai baseline, termasuk false versus outage. Login dan sesi lama tetap berlaku sesuai aturan revoke.
- [ ] Go membaca data akun, hash, TOTP dan token yang ditulis Rust. Rust membaca data dan token Go. Uji reset password, tenant switch, invitation dan role revocation kembali ke Go.
- [ ] Tidak ada akses lintas tenant/role/platform pada test matrix. Pergantian lokal HTTP dan RPC kembali ke Go meninggalkan permission/invalidation yang konsisten.

## Technical Notes

Risiko otorisasi dan sesi luas. Area identity cmd/server/main.go, pkg/proto/tenant, pkg/jwt, internal/repository/platform_factor.go, password_reset_repository.go dan config Redis. Jaga RPC lokal pada loopback atau jaringan Compose. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Inventaris HTTP dari server/router Identity, termasuk auth parent/tenant/platform, password reset, platform factor, invitation, member/role, tenant settings, konfigurasi, kebijakan katalog/registrasi/fee dan Creator. Daftar tiap caller, guard, kontrak dan authority atas data lama.
2. Implementasikan dan uji gRPC dengan Go Academic, Billing dan Chat. Cakup `tenant.TenantService` ValidateTenantStatus/GetTenantPublicInfo dan RPC permission, membership, catalog policy, fee policy, platform admin dan standard gRPC health. Gunakan full method name, descriptor, field dan tipe dari registrasi/client aktif. Struct mempertahankan missing/false, angka integer representable dan error distinctions.
3. Port pembacaan scope/role/cache dan session check, lalu auth writes dan operasi tenant/platform per kelompok. Pertahankan bentuk JWT termasuk algoritme HS256 dan verified claims, batas iat session revocation, format bcrypt dan AES-GCM TOTP lama, serta Redis keys/invalidation yang dibaca peer lama.
4. Uji akun fixture lama termasuk hash, secret TOTP fixture yang hanya disimpan sebagai ciphertext, invite pending, tenant memberships dan policy snapshot. Jalankan Go→Rust untuk login/switch/reset/TOTP/role change, lalu Rust→Go untuk data dan token hasil penulisan. Gunakan sink email dan fixture geocoding dengan env lokal.
5. Jalankan switch HTTP dan gRPC bersama di lingkungan lokal. Periksa gateway session check dan readiness semua pemanggil sebelum mengaktifkan worker peer. Dokumentasikan cara menjalankan migrasi, seed dan platform-admin CLI saat kedua runtime tersedia.

### Sumber kode

- `kelolakelas-identity-service/cmd/server/main.go`, `internal/delivery/grpc`, `pkg/proto/tenant/tenant_grpc.pb.go`, `pkg/jwt/jwt.go`, `pkg/hash/hash.go`.
- `kelolakelas-identity-service/internal/repository/platform_factor.go`, `internal/repository/password_reset_repository.go`, `internal/usecase/tenant_session.go`, `pkg/database/redis.go`, `internal/migration/tools.go`, `cmd/platform-admin/main.go`.
- Client di `kelolakelas-academic-service/pkg/grpcclient`, `kelolakelas-billing-service/pkg/identity`, `kelolakelas-chat-service/pkg/grpcclient`.

### Matriks uji wajib

Cakup parent, tenant admin, Teacher multitenant, member revoked, platform factor pending/verified/revoked, invite untuk pengguna baru/existing, sesi issued sebelum/tepat/setelah password reset sesuai Go, session switch dan token tenant lama, missing Struct field, cache hit/miss/invalidation dan Redis/DB/gRPC down. Untuk perubahan auth, bandingkan status HTTP dan RPC, state persisted dan verdict dari kedua runtime.

## Edge Cases

- Token diterbitkan pada detik reset, TOTP pending vs verified, membership diubah saat sesi aktif, Redis stale/outage, Struct field hilang.

## Testing / Validation

- [ ] Jalankan matrix klien Go/Rust, seed legacy dan DB fresh, JWT/TOTP round trip, negative authorization, Resend dan integrasi konfigurasi provider dengan test sink.
- [ ] Cargo fmt/clippy/check/test, build --locked dan required CI gate.

## Out of Scope

- Rotasi signing key, kebijakan login baru, redesign auth dan migrasi security transport terpisah.
