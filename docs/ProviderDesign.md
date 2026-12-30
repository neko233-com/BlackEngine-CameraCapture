# BlackEngine-CameraCapture: provider boundary (unqualified development draft)

This is a **camera acquisition** library, not BlackEngine-Camera2D/3D, webcam
processing/UI, recording, networking, or the audio input module. MediaDevices
owns device identity, generation, permission and common video frame contracts.
CameraCapture owns selection, exact camera-specific rates/modes, simultaneous
groups, frame delivery and native camera session orchestration. No physical
provider is implemented or activated by this draft.

## Contract and lifetime

- Enumerate only when the application requests inventory. Device identities are
  opaque provider-scoped IDs plus generation, not hardware serials, names, file
  paths, URLs or cross-process authorization. Inventory never opens a stream.
- Request access only as a separate explicit user-facing operation via
  MediaDevices. Distinguish not-determined, denied, restricted, granted, and
  revoked; never treat an inventory record as authorization. A caller-supplied
  record is not a capability: the provider-owned live lease registry checks
  generation, expiry/revocation, owner, and intended camera before opening.
- A camera mode has a provider-issued exact ModeId, shared VideoFormat, and
  reduced rational frame rate. No hidden resampling, resolution change, device
  substitution, or fallback. An optional user-facing recommendation function
  can later rank supplied alternatives but must return a proposed exact mode.
- For simultaneous capture, admission considers the entire desired group,
  including existing active cameras; a supported explicit combination contains
  the exact mode of every device. Multiple enumerated sources do not prove
  simultaneous support. Unknown cross-provider combinations fail closed.
- Native execution repeats the current generation, current lease, resolved mode,
  active group and memory/OS constraints. Reserve group and buffers, configure
  sessions, verify actual accepted format/rate, start all, then publish group
  handle only when all started. On denial/failure/cancel, stop/release only
  newly owned staged sessions, retain previous published group, return exact
  failing stage/device. If platform cannot safely stage alongside current active
  group, report replacement transaction unsupported; do not destructively stop
  prior active sessions. Never auto-reopen on hotplug.
- Session state machine is provider-owned and serial per device/group; native
  lifecycle calls occur on its required thread or queue. Device removal,
  permission revocation, suspension, pressure or frame timeout invalidates
  future delivery and signals typed event; callback retirement closes exact
  resources once. Group default is fail-together (all new group sessions stop
  if one is revoked); an explicitly separate partial-stream policy could be
  added after independently proved safe behavior.
- Frames use generation, stream sequence, monotonic nanosecond timestamp in
  provider clock domain, exact stride/length, rotation/display transform and
  color-space/range metadata. Neither timestamp nor independent sensor exposure
  is a cross-device synchrony guarantee. Use bounded ring/pool per camera.
  Latest-only preview drops old unleased frames; capture callback never waits
  for render/UI. A bounded recording queue reports overflow rather than silently
  losing requested archival frames. Every borrowed native frame has an explicit
  lifetime; no raw pointers cross Wang API. Copy packed bytes only for an owned
  transfer; optional GPU texture/DMABUF/CVPixelBuffer path uses a separately
  typed opaque lease/fence with explicit CPU fallback, not implicit conversion.
- First synthetic scope: MediaDevices packed GRAY8/RGBA8/BGRA8; capability
  planning permits only exact shared validated packed layout. Future native
  YUV/NV12/MJPEG and variable-rate providers require separately typed plane/
  compressed sample metadata, exact stride, extent, color information and
  decoder custody. No invented generic pixel-format integer acceptance.
- Native side is an optional typed Wang provider (CWANG=0 consumer), not raw
  dynamic FFI from application source. UI preview, MediaEncoder/MOV/MP4 and
  audio capture consume explicit frame leases/owned values; no implicit
  recording, upload, permission prompt, or camera activation. No logs expose
  identifiable device names/IDs or captured pixels by default.

## Platform implementation order and actual gates

| Target | Native implementation | Simultaneous capability |
|---|---|---|
| Apple macOS/iOS | AVFoundation capture device input, session and sample-buffer delegate; iOS usage description/entitlement and OS authorization. Platform-specific queue ownership. | AVCaptureMultiCamSession only where available, with explicit supported formats, hardware and system pressure budget. Multiple ordinary sessions not assumed. |
| Windows | Media Foundation enumerate exact video devices, activate source, select native media type and asynchronous Source Reader; stop/flush/shutdown exact source; privacy setting denial surfaced. | Enumerating two MF sources is insufficient. Provider must confirm exact simultaneous configuration and resource availability; no global guarantee. |
| Linux | V4L2 capabilities/formats/intervals and bounded mmap buffer queue, poll/cancel/stream-off; sandbox/portal permissions where applicable. | Devices may contend for USB bandwidth or ISP; explicit group admission and actual negotiated format/stream success. |
| Android | Camera2 device manager and capture session, CAMERA runtime permission, lifecycle/disconnect; exact formats and output surfaces. | Concurrent camera ID set and exact session configuration query where API supports it; otherwise explicitly unsupported simultaneous mode. |
| Web | Secure-context MediaDevices getUserMedia constraints and permission, devicechange/track end, actual selected settings, transfer typed frames from provider. | Browser/user decides; no assumption that two enumerated cameras can stream concurrently. Stop all owned tracks on failed group admission. |

Primary references: [AVCaptureMultiCamSession](https://developer.apple.com/documentation/avfoundation/avcapturemulticamsession),
[Apple hardware cost](https://developer.apple.com/documentation/avfoundation/avcapturemulticamsession/hardwarecost),
[Media Foundation capture](https://learn.microsoft.com/en-us/windows/win32/medfound/audio-video-capture-in-media-foundation),
[V4L2 mmap buffers](https://docs.kernel.org/5.17/userspace-api/media/v4l/mmap.html),
[Android CameraManager](https://developer.android.com/reference/android/hardware/camera2/CameraManager),
[W3C Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/).

Mock tests must cover exact single selection, stale generation/foreign provider,
invalid/ambiguous mode, exact group vs two independently supported streams,
budget arithmetic/zero output, permission denial/revocation, all-or-none session
publication and old group preservation. Physical provider gates require explicit
device permission and isolated fixtures, and remain outside current release
qualification. No camera/microphone access is used for this draft.
