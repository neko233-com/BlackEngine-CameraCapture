# CameraCapture bounded frame delivery (qualified synthetic mock; no physical provider)

Camera planning is outside the capture callback. The initial bounded inventory
planner checks exact device/mode uniqueness and explicit combination membership;
it is not the per-frame hot path. A future large catalog can use an immutable
generation-keyed tuple index after measuring actual discovery costs. No
per-frame sort, device discovery, mode negotiation, file I/O or encoding.

## Pure descriptor ring

`FrameQueue.wang` is a serial, deterministic ownership model, not a concurrent
native provider. At creation it allocates one bounded slot-descriptor list and
two fixed-size index arrays. It reserves a byte **budget** for the associated
provider's pixels but does not allocate, copy, decode, convert, or retain
pixel storage. Max 64 descriptors per independent ring, caller-supplied byte
budget; initial group planner allows 1–4 per stream and at most eight streams.
Explicit limits are first-cohort operational limits, not physical hardware caps.

Producer Reserve/Commit/Abort access a constant number of metadata slots and
indices, independent of capacity. Consumer latest acquisition may discard up
to capacity-1 stale ready frames; recording acquisition is FIFO. Statistics
are a cold-path snapshot. Mock tickets are readonly language classes and can
allocate; there is no VM/native allocation-free or FPS/p95 claim from this
source. Real native callbacks must not run Wang allocation, collection, frame
copy or arbitrary callback code for each sample: use the corresponding native
preallocated metadata and buffers, serialized owner/control plus fixed
producer/consumer synchronization.

Slot transitions: Free → Writing → Ready → Leased → Free. An abort returns
only the exact Writing reservation to Free. Acquire assigns a **fresh**
consumer serial distinct from the producer ticket. Owner and generation plus
slot and serial are all checked. Reopen must use a new generation; current
mock group uses the shared session owner/serial as queue identity. Serial
exhaustion refuses before mutation rather than recycling IDs. Counters
saturate with an explicit flag, never wrap. For a nonsaturated queue,
Free + Writing + Ready + Leased = Capacity.

- Preview: when full, overwrite only the oldest Ready (never Writing/Leased).
  If all slots are leased, drop incoming. Latest consumer may drop older Ready.
- FIFO recording: do not overwrite Ready data; a full queue reports explicit
  incoming drop/backpressure. The caller must choose a recording stop/error/
  gap policy, not silently label a discontinuous recording complete.
- Valid source sequence/timestamp advances even when backpressure drops it.
  Stale, malformed and wrong-format descriptors are refused before mutation.
- Close/revoke: invalidate future reserve/acquire/read immediately, retire
  Writing and Ready, preserve exact leased descriptor custody until Release.
  A producer ticket cannot release a consumer lease. No automatic reopen.

The group mock retains no registry reference. The application owns and passes
the exact ordered registry list for each group lifecycle/observation call.
Stable owner/provider/identifier preflight rejects foreign/missing/order
mismatches without changing group state. Only after this check does the mock
inspect current session generation/state and retire the actual group if a
member is revoked, stale or closed. Queues retain scalar format values, not
borrowed descriptor objects. `ReleaseFrame` remains exact own lease retirement
after close, independent of registry access. Group checks all active members
before accepting a callback, so revoke is fail-together. This synchronous check is
O(group size) (bounded eight); production native group revocation must instead
publish a safe generation/active-state event so per-camera callback admission
does not scan every other device. Group acceptance never retains the supplied
VideoFrame bytes; only its exact validated packed descriptor/sequence/time.
A group lease describes metadata, not an actual captured frame/pixel buffer.

## Layout and clock checks

Shared MediaDevices packed format validates exact width, height, pixel
format, stride and bytes. Future planar extent helper performs checked signed
64-bit arithmetic before multiplication/addition, rejects overlapping or
negative extents and unknown plane count outside 1–4, and can validate
virtual large extents without allocation. It does not admit any actual
YUV/NV12/decoder layout; a native provider must first verify format-specific
plane order, chroma dimensions, signed native stride and full native extent.

Timestamp windows are comparable only in the same explicit provider clock
domain and discontinuity epoch. Nonnegative nanoseconds allow safe difference
without signed overflow. A within-window result is not hardware exposure sync
or proof that two sensors use the same clock; providers must publish real
clock-domain information. Do not interpolate or reorder unacknowledged
discontinuities. Multiple cameras remain separate timestamp/sequence cursors.

## Memory/traffic planning examples, not measurements

Tight BGRA8 only, excluding native sample hold, alignment, GPU surfaces,
decoder/output buffers and application copies:
- 1920×1080: 8,294,400 bytes/frame. Two cameras × three slots:
  49,766,400 bytes (~47.5 MiB). Two 60 fps payload streams:
  995,328,000 bytes/s (~0.995 GB/s).
- 3840×2160: 33,177,600 bytes/frame. Two cameras × three slots:
  199,065,600 bytes (~189.8 MiB). Two 60 fps payload streams:
  3,981,312,000 bytes/s (~3.98 GB/s).

Every additional full-frame copy adds a read and a write of that payload,
so hidden copies are unacceptable at high resolutions. Choose native
immutable buffer leases/explicit GPU fences when actual backend proves
them; CPU fallback uses an explicit owned copy into bounded storage, never
an implicit extra conversion. Actual CPU/GPU throughput and latency remain
unmeasured and device-dependent.

## Verification boundary

Six synthetic queue tests plus six camera selection/group tests
exercise exact counters and slot balance, producer/consumer serial isolation,
foreign owner/generation, preview/recording pressure, abort/close/revoke,
128 serial reuse cycles without pixel payload, virtual int64 plane overflow,
and timestamp domain/epoch. The additional group test checks exact external
registry authority, hotplug retirement, close and held-release behavior.
Official Wang 1.0.11 Mac ARM64, CWANG=0: strict ownership zero diagnostics,
12/12 Source, 12/12 WBC, 12/12 Native, zero failed or unsupported. Raw
receipt SHA256: strict `1aeac0034cb861531109aebfa86399f20f1f1909b85300d6e35fd392df0d0994`,
Source `7fa19ac308fbcf0a0527e906755feee7a743b83ec514f97f600fe940686c2c08`,
WBC `b1219e0b902a90b5513fd3f7da7ada3a3722e645fc0840ff475355a016dd03a8`,
Native `eebddb86e2831f7cf47b6961e5221dbe6ad63725cd5c1faad65f5a7ba798860c`.
No native capture, physical device access, timing benchmark, recording or
codec verification is implied. Native provider tests
require explicit later authorization and actual target/provider evidence.
