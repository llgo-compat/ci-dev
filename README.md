# llgo-compat/ci-dev

Dedicated compatibility CI repository for the `xgo-dev/llgo` `dev` branch, mirroring `llgo-compat/ci` (which tests `main`) without interfering with `main` workflows or consuming `xgo-dev` runner concurrency during PR/merge CI.

## Workflows

- `goroot.yml` — Full `test/goroot` matrix (Linux `compile-errorcheck-nonrun` + 3 `run` shards + Windows smoke).
- `std.yml` — Full `test/std` + `test/go` + `_demo/go` sharded matrix (Linux 4 shards + Windows 3 shards).
- `targets.yml` — Embedded bare-metal QEMU (RISC-V32, Cortex-M3, AVR, ESP32-C3 presets) and WebAssembly (WASI-P1 / JS / memory64) matrix.
- `extras.yml` — `test/cmd/llgo`, `test/cgo/c11`, `test/e2e`, `test/installer`, `test/simd`, `test/debug`, Linux `arm64`, and self-host bootstrap.

Every workflow checks out `xgo-dev/llgo` at `dev` (or a custom `llgo_ref` via `workflow_dispatch` / `repository_dispatch`) and invokes `xgo-dev/llgo`'s own `./chore/ci_compat_*.sh` scripts so there is zero test-harness drift.
