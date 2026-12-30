# Windows first genuine camera provider (design, not implementation)

## Current Wang gate

Read-only audit of the current Wang source found no camera, webcam, Media
Foundation source reader, AVFoundation, or V4L2 typed builtin. Existing stock
GUI/font providers demonstrate the intended architecture but cannot acquire
camera samples. In particular, `Sys.GuiSurfaceOpen` is a render surface, not
camera input. The stock0 policy explicitly excludes arbitrary Ptr/Lib
dynamic FFI. CameraCapture therefore reports **Unsupported** for real camera
capture until an approved typed provider is present; the mock is not a fallback.

Current integration references: `crates/wang-core/src/checker.rs` (typed
Sys GUI/font signatures), `crates/wang-core/src/builtins.rs` and
`crates/wang-core/src/ir/register/lower.rs` (source/WBC admission), and
`crates/wang-aot/src/lib.rs` plus `win_d3d12_stock.rs` (typed platform
provider/import authority). The exact existing font/GUI source/WBC handlers
return Unsupported for unimplemented backends; use that pattern, not a fake
camera success. All eventual backend-specific IDs/import markers require a
separate reviewed registry assignment. None are reserved here.

## Windows Media Foundation implementation

| Phase | Native behavior / custody |
|---|---|
| Provider initialization | Explicit opt-in app feature; one provider-owned COM MTA control thread/queue and MFStartup lifecycle, scoped refs. No global settings change, device enumeration on startup, or implicit capture. |
| Device inventory | MFEnumDeviceSources with video-capture source attribute. Retain exact IMFActivate and symbolic-link identity inside provider; display label is not identity. Publish provider-issued opaque ID + current generation. Same model/name may have distinct IDs. Device arrival/removal updates inventory epoch, retires affected device authority; never automatically open. |
| Permission and inventory detail | Application records explicit user grant through MediaDevices broker; desktop Windows separately enforces its camera privacy settings. No universal preflight OS grant inferred from enumeration. Treat ActivateObject/GetNativeMediaType as potentially device-active operations: explicit permission/selection only, separate from passive inventory. If source activation fails E_ACCESSDENIED or privacy/availability condition, return Denied/Unavailable; never change settings. Revoke/close active group on App permission loss. |
| Mode validation | IMFSourceReader GetNativeMediaType, exact video pin, MF_MT_FRAME_SIZE, MF_MT_FRAME_RATE rational, subtype, stride and color/rotation metadata; negotiate requested mode with SetCurrentMediaType, then read actual current type and compare exact values. Hidden converter/resample disabled for raw source proof. A source that substitutes format/rate is refused before group publication. FPS ranges not fabricated as guaranteed fixed modes; expose exact selected config or explicit bounded variable-rate contract later. |
| Packed CPU frame cohort | Prefer true native RGB32/XRGB32, normalize BGRX to top-down BGRA8 with alpha=255. Treat non-alpha MF RGB32 correctly, not transparent RGBA. If only NV12/YUY2/MJPEG are available, explicit unsupported first raw cohort; separately implement a verified typed conversion/decoder path (source format + output format, no hidden MF converter or GPU dependency). No direct assumption every webcam supports BGRA. |
| Sample extent | IMF2DBuffer2::Lock2DSize gives exact scanline origin, signed pitch, buffer base/length; check each signed offset and row extent before copy. IMFMediaBuffer::Lock fallback only when exact positive/negative stride and contiguous extent can be proven; otherwise refuse. Output packed normalized top-down bytes, checked width/stride/height/length. Do not trust padding or expose uninitialized source bytes. Unlock sample on all paths. |
| Capture | Async IMFSourceReaderCallback with exact session generation; control queue issues one ReadSample at a time, accepts only current session and expected type. Handle EOS, media-type-change, discontinuity and error explicitly. Callback cannot block Unity/BlackEngine render/UI, invoke arbitrary Wang code, or wait on consumer. Never trigger recording/network transmission. |
| Delivery | Per-stream preallocated bounded CPU ring, sequence monotonic in provider clock, checked 100ns→ns conversion and discontinuity epoch. Latest-only preview drops unleased old frame; if all slots leased, drop incoming and count pressure; no block. Recording loss-sensitive path is separate bounded queue with explicit overflow. One callback-held MF sample at a time; no retained raw COM/sample pointer outside provider. |
| Frame lease | Reader acquires exact immutable slot/generation; CopyFrame to caller-owned bytes checks slot, permission, generation, requested count and full extent; Release drops only that lease. Stop/revocation removes future acquisition immediately. Revocation also refuses future copies from held provider leases; already copied caller buffers cannot be revoked. Keep lease storage until exact retirement; no stale pointer/alias access. |
| Teardown | Mark group closing before Flush; cancel further reads, wait for callbacks on owner queue without self-deadlock, close reader/IMFMediaSource.Shutdown, release activation refs, retire buffer slots only when leases released, last provider MFShutdown/COM uninitialize. Stop/Close idempotent and no globally enumerated arbitrary process/device kill. |

### Multiple cameras

Enumerating two Windows capture sources does not prove that two devices can run
at specified modes, and Media Foundation has no universal simultaneous-device
guarantee. First genuine provider can support one device once actual native
qualification passes. Multi-camera support requires an explicit selected-group
capability probe **with actual user permission for those devices**, in a
separately authorized future test; no activation today. A successful staged
probe may advertise that exact mode combination and generation, not a global
multi-camera bit. Never cache it as permanent hardware capability. Group open
must recheck availability, memory and all selected modes, stage sources/readers
and exact output types, start and obtain valid first sample for each, then
publish all together. Existing published group remains unchanged on any failed
staging attempt; if Windows/driver cannot non-destructively stage a replacement,
return ReplacementUnsupported rather than stop it implicitly. Explicit caller
may instead stop old group and request new. Device/permission loss follows
CameraCapture fail-together semantics. No arbitrary simultaneous assumption or
automatic fallback to another camera.

## Proposed typed ABI (no IDs reserved, no implementation claim)

Use an official compiler-shipped target-specific provider and checked signatures
with existing Result/Option/Bytes types. Names below are provisional API
design, **not callable current Sys builtins**:

- ProviderInfo → supported backends, packed/native subtype capability, device
  inventory revision, limits and actual identity; no OS call when unsupported.
- EnumerateDevices → bounded MediaDevices descriptor snapshot only.
- QueryModes(device, generation, live permission lease) → bounded exact mode
  records, explicit optional native-to-output conversions.
- OpenGroup(checked plan, exact lease handles, memory/ring budget) → opaque
  provider group/stream handles; two-phase commit, no raw pointer.
- PollGroupEvents(group, deadline) → typed state/error/drop counters, no
  callback into Wang from arbitrary native thread.
- AcquireLatestFrame(stream, group generation) → immutable descriptor+lease
  or explicit NoFrame/Revoked/Closed, not an implicit allocation.
- CopyFrame(lease, bounded output bytes, exact range) / ReleaseFrame(lease) /
  CloseGroup(group) → checked owner and generation; no native address crosses
  the API. Optional native GPU texture lease is separate future capability.

Frame descriptors include provider/group/stream generations, exact mode,
packed row stride and byte count, clock domain, ns timestamp, sequence,
orientation/color range and discontinuity generation. Requests/records are
versioned, length-bounded and checked before allocation/native side effects;
reject unknown version/enum, duplicate device, invalid bit/format, stale owner,
trailing bytes and overflow. Native handle registry owns generation, type,
identity, thread and resource refs; raw caller integers alone cannot authorize
a camera or a permission. The mock owner number never becomes native authority.

## Stock0 build/verification boundary

Windows providers must support x64 and ARM64 separately, with exact
maintainer-only SDK/CRT/import/COFF/PE source closure and locked asset digest.
System DLLs for Media Foundation and COM are OS dependencies, not a user's
toolchain. Official typed imports are admitted only by the exact checker,
native provider registry and AOT verifier. No raw Ptr, CWANG=1, user-installed
third-party codec, dynamic arbitrary DLL path, or SDK install in the consumer
workflow. Existing AOT template combinations must not be silently multiplied
for every new capability. Prefer an approved composable typed-provider linker
extension or verified optional provider asset. Until exact camera+GUI stock
combination and target runtime qualify, report Unsupported; no camera-only
binary masquerades as full BlackEngine GUI capture. Source VM/WBC support is
an independent actual host-provider/runtime/ownership gate; no fake parity.

Native tests later require explicit physical-device permission and isolated
synthetic source fixtures: denial before activation, exact negotiated mode and
frame stride/alpha/row order, empty queue/read deadlines, cancellation/close
with held lease, unplug/replug identity, duplicate/stale/foreign handles,
bounded drop pressure, explicit simultaneous group success/refusal and prior
session preservation. Real frame capture must not be uploaded, logged or saved
unless independently authorized. No current physical camera/mic access.

Primary references: [Microsoft device enumeration](https://learn.microsoft.com/en-us/windows/win32/medfound/enumerating-video-capture-devices),
[Microsoft Media Foundation capture](https://learn.microsoft.com/en-us/windows/win32/medfound/audio-video-capture-in-media-foundation),
[MFEnumDeviceSources](https://learn.microsoft.com/en-us/windows/win32/api/mfidl/nf-mfidl-mfenumdevicesources).
