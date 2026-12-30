# BlackEngine-CameraCapture

Independent camera acquisition module for BlackEngine. It is separate from the
game-world Camera2D/Camera3D, audio capture, rendering, recording, and encoding.

**Status:** bounded synthetic development checkpoint, qualified on official Wang
1.0.11 Mac ARM64 (strict ownership, Source, WBC and Native). The prior public
checkpoint failed strict ownership at three retained borrowed descriptor/registry
sites; this revision removes those retentions and adds a twelfth synthetic case.
No checker weakening or older compiler fallback. No released package or qualified
physical camera provider is available. Do not treat the mock as a real camera,
permission grant, or platform-support claim.

## Intended interface

- Provider-scoped device identity and generation, shared with
  BlackEngine-MediaDevices. A caller explicitly selects a device and exact mode.
- Exact packed frame layout and rational frame rate, plus bounded per-stream
  descriptor queues with owner/generation lease identity, latest preview or
  FIFO backpressure. No hidden pixel copy, conversion or device substitution.
- Explicit application and OS permission; enumeration and a mock grant do not
  authorize capture.
- Simultaneous camera groups admitted only with exact provider capability and
  all selected modes. Two available devices do not imply concurrent support.
- All-or-none staged session publication, explicit cancellation and cleanup,
  stale-generation rejection, and bounded frame ownership. The app owns the
  ordered registry list and permission receipts; the mock group retains only
  exact fresh sessions and scalar-format queues. Every group operation that
  checks/changes session state receives the caller owner list, validates
  stable owner/provider/device before effects, and checks live generation.
  Exact held descriptor release remains independent after close/revoke.
- Native providers must work with the official Wang stock0 policy; no raw
  pointers, arbitrary FFI, implicit camera or microphone activation, recording,
  upload, or hidden dependency installation.

Initial native provider design targets Windows Media Foundation, with macOS/iOS,
Linux, Android and Web separate qualification targets. All physical platform
support is currently unqualified.

## Development

The package declares required official Wang 1.0.11 / v1.0.11 in
[`wang-toolchain.toml`](wang-toolchain.toml). The external latest-only
family qualification checks the exact sidecar against the released compiler
until native enforcement is available. The declaration is not a claim that
the release or this source candidate has passed qualification.

This revision uses the reviewed public MediaDevices source commit
`78a63007b2fe3462c3c6bd921e1de97826f76b80` (source SHA256
`f645fd00d9faac618311a57781902ab9bd1320e50d2438af93ec49e7add85807`). The official resolver generated the v3 lock for this exact commit;
the installed clean checkout and lock were verified, and the locked tests used
a private Git-only path with Git transports disabled. Do not float the lock.

Actual official 1.0.11 Mac ARM64, CWANG=0, compiler SHA256
`da1e03b7ec26f5a51114ba8cb23aaad987791f16a361fcdc2c4cd2a0422f9f9b`:

```sh
wang check . --ownership --json
wang test . --strict -j 1 --result-json
wang test . --wbc --strict -j 1 --result-json
wang test . --native --strict -j 1 -v
```

Strict ownership: zero diagnostics (3 modules, 82 functions). Source, WBC and
Native each passed all 12 named tests across 2 files, with zero failed or
unsupported. This qualifies the mock only, not physical capture, native provider
throughput, or another target. See the [bounded verification boundary](docs/PerformanceContract.md#verification-boundary).

Design: [provider lifecycle](docs/ProviderDesign.md),
[Windows typed stock0 provider boundary](docs/WindowsProvider.md),
[bounded frame delivery and memory arithmetic](docs/PerformanceContract.md).

Only the latest official Wang is targeted. The shared module’s older
v1.0.10 compatibility attempt failed language admission; no legacy workaround
is used and no CameraCapture tests were executed on that old version.

See [AGENTS.md](AGENTS.md) and [SKILL.md](SKILL.md).

MIT licensed.
