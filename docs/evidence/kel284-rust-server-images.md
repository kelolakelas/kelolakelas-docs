# KEL-284 Linux images for the five Rust servers

**Implemented** in each Rust repository. The default `server` target builds the named binary with `cargo build --locked --release --bin` on Rust 1.100.1. The runtime uses Distroless `cc-debian13:nonroot` with the system CA bundle and UID/GID 65532. The executable is the container entrypoint and receives SIGTERM directly. The image contains no source tree, build tools or test probe. The build context admits the Cargo manifests, source and the CI HTTPS example. Inject runtime configuration at startup.

| Repository | Binary | Ports | PR | Tested PR head | Merge on main |
| --- | --- | --- | --- | --- | --- |
| kelolakelas-api-gateway-rust | `kel-gateway` | 8000 | [#37](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/37) | `552e7abe3ba7ec22c7997bc6026f0a056637a7ce` | `64747ec99949c59ec61a2c307ebf313b108dc477` |
| kelolakelas-identity-service-rust | `identity-server` | 8080, 50051 | [#13](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/13) | `3775f661a7ed0e213e6ba3f4123c76b02abb235e` | `f8078399ae927e2569b3fda7cb462deec73d7a49` |
| kelolakelas-academic-service-rust | `academic-server` | 8081 | [#11](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/11) | `5366a775cb827755ebe8489d3eef45f529606909` | `31a27623352eda1034b9b7f1335fb984e575be1c` |
| kelolakelas-billing-service-rust | `billing-server` | 8082 | [#12](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/12) | `3a6951e7f591ddacb5ba00577cd56cdf4e96b25a` | `5ace7e813c58800a80958036026ffc3d2469ecab` |
| kelolakelas-chat-service-rust | `chat-server` | 8083 | [#9](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/9) | `0a8cb2e0e7e93e27f8008ea0f1922caf770d377a` | `25502ea74ebc7f411de9de95c37e2bf4e4a78bc3` |

## Build and verify

From a clean checkout of the revision in the table, use Docker with BuildKit, Python 3 and HTTPS access. The smoke test creates its own disposable PostgreSQL 18 instance for the four stateful services and removes it after the test. It uses an ephemeral loopback port and a read-only server filesystem. The server reads the same environment variables as the standalone binary.

```sh
git rev-parse HEAD
bash ci/image.sh
docker build --target server -t "kelolakelas-server:$(git rev-parse HEAD)" .
```

The Linux `gate` runs `ci/image.sh` on pull requests and pushes to main. The script checks the configured user, ports, image contents and CA bundle, waits for HTTP 200 with the exact healthy response at `/health`, then sends SIGTERM and requires exit zero within 20 seconds. The separate `https-check` target makes a verified HTTPS request to `https://example.com/` with the same runtime CA store and locked Rust client stack. Academic uses Hyper Rustls and the other checks use Reqwest with native roots. The HTTPS probe does not contact a payment or email provider.

**Verified locally** on Linux amd64 with Docker 29.10.1. All five images passed startup, liveness, SIGTERM and HTTPS checks. To diagnose an HTTPS failure, check DNS, outbound network access and the CA bundle. For a startup failure, inspect the server logs and check the runtime configuration and database connectivity.

The image checks cover the Linux container boundary. For deployment, apply the [database procedure](kel283-kel287-kel288-database.md) before starting the stateful services. KEL-290 covers image publication and KEL-292 covers manifests.
