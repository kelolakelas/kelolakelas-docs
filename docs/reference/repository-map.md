# Repository map

| Repository | Important layout | Entry points / generated artifacts |
|---|---|---|
| `kelolakelas-web` | `app/` pages, actions, schemas, components; `proxy.ts` | Next app, server actions; `_docs/api` is copied/stale Swagger material |
| `kelolakelas-api-gateway` | `cmd/server`, `internal/config`, HTTP handler/middleware | `cmd/server/main.go` |
| `kelolakelas-identity-service` | domain/repository/usecase/delivery, `migrations`, `seeders`, `pkg` | HTTP + gRPC `cmd/server/main.go`; generated `docs`, protobuf Go |
| `kelolakelas-academic-service` | same Go layering, migrations, `pkg/grpcclient`, `pkg/billing` | `cmd/server/main.go`; generated `docs`, protobuf Go |
| `kelolakelas-billing-service` | same Go layering, migrations, `pkg/duitku`, `pkg/email`, `pkg/academic` | `cmd/server/main.go`; generated Swagger |
| `kelolakelas-chat-service` | `internal/chat`, `internal/delivery/http`, `internal/postgres`, `pkg/grpcclient`, `migrations` | `cmd/server/main.go`; `cmd/migrate/main.go` (KEL-119; gateway-routed since KEL-122) |
| `kelolakelas-infra` (private) | `terraform/{bootstrap,modules,environments}`, `k8s/{base,overlays}`, `releases/`, `ops/{verification,loadtest}`, `scripts/`, `tests/` | GKE Standard (`asia-southeast2`) IaC for single `production` environment (`kelolakelas-prod`), Cloudflare Tunnel ingress, worker isolation, `kel-db` Jobs, release/rollback/DR automation (`KEL-282`, `KEL-285`–`KEL-298`) |
| `kelolakelas-ios` (public) | `Packages/KelolaKelasCore/`, `App/`, `project.yml`, `.github/workflows/ci.yml` | Unified native iOS app (Swift 6 / SwiftUI, `com.kelolakelas.app`, iOS 17+) with foundation (`KEL-306`), Parent MVP (`KEL-308`), and Teacher/Tenant Ops MVP (`KEL-310`); SwiftPM + XcodeGen + `xcodebuild` CI `gate` |
| `kelolakelas-android` (public) | `app/src/main/java/com/kelolakelas/app/{core,feature,ui}`, `app/src/test/`, `gradle/` | Unified native Android app (Kotlin / Jetpack Compose, `com.kelolakelas.app`, minSdk 26) with foundation (`KEL-307`), Parent MVP (`KEL-309`), and Teacher/Tenant Ops MVP (`KEL-311`); Gradle unit test + lint + assemble CI `gate` |

Excluded from detailed analysis: `.git`, generated dependency/build directories if present, generated Swagger/protobuf code except as contract corroboration. Checked-in compiled binaries and `dump.rdb` were removed from the repositories and are ignored via `.gitignore` (KEL-41). No applicable source `AGENTS.md` beyond `kelolakelas-web/AGENTS.md` and its `CLAUDE.md` pointer was found.
