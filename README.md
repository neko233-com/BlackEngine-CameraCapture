# BlackEngine-CameraCapture

Independent camera acquisition module for BlackEngine. It is separate from the
game-world Camera2D/Camera3D, audio capture, rendering, recording, and encoding.

**Status:** initial public MIT development checkpoint. Pure capability planning
and synthetic group/session/frame logic plus five synthetic test cases are
present, but not yet compiled or executed with the official current compiler.
No released package or qualified physical camera provider is available. Do not treat the mock as a real camera,
permission grant, or platform-support claim.

## Intended interface

- Provider-scoped device identity and generation, shared with
  BlackEngine-MediaDevices. A caller explicitly selects a device and exact mode.
- Exact packed frame layout and rational frame rate, plus bounded per-stream
  frame delivery. No hidden conversion or device substitution.
- Explicit application and OS permission; enumeration and a mock grant do not
  authorize capture.
- Simultaneous camera groups admitted only with exact provider capability and
  all selected modes. Two available devices do not imply concurrent support.
- All-or-none staged session publication, explicit cancellation and cleanup,
  stale-generation rejection, and bounded frame ownership.
- Native providers must work with the official Wang stock0 policy; no raw
  pointers, arbitrary FFI, implicit camera or microphone activation, recording,
  upload, or hidden dependency installation.

Initial native provider design targets Windows Media Foundation, with macOS/iOS,
Linux, Android and Web separate qualification targets. All physical platform
support is currently unqualified.

## Development

This source candidate uses the reviewed public MediaDevices source commit
`24c23a4da590147d5b7b30aed601d0f12dae8fc9` (source SHA256
`b9fac59104d23031ed16c7abce8a6d246bcb43d2ea2536f53eb0a6f57c46ccfb`).
The manually authored Wang v3 lock names the exact origin, branch selector and
commit; official compiler no-update resolution and tests remain pending.
Do not float the lock to a newer main. No compatibility promises or release
claims are made before actual source and provider-specific gates.

Design: [provider lifecycle](docs/ProviderDesign.md),
[Windows typed stock0 provider boundary](docs/WindowsProvider.md).

See [AGENTS.md](AGENTS.md) and [SKILL.md](SKILL.md).

MIT licensed.
