# BlackEngine-CameraCapture

Independent camera acquisition module for BlackEngine. It is separate from the
game-world Camera2D/Camera3D, audio capture, rendering, recording, and encoding.

**Status:** initial public MIT repository. Camera-specific planning and mock
session work is in development; no released package or qualified physical
camera provider is available yet. Do not treat the mock as a real camera,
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

The first source candidate will use the exact public MediaDevices dependency
and the official current Wang compiler. No compatibility promises are made
before verified source, focused tests and provider-specific actual gates.

See [AGENTS.md](AGENTS.md) and [SKILL.md](SKILL.md).

MIT licensed.
