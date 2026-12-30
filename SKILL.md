---
name: blackengine-camera-capture
description: Plan and integrate BlackEngine camera acquisition with explicit device selection, exact modes, permission, bounded frame ownership and simultaneous group admission.
---

# BlackEngine-CameraCapture

Current state: public MIT bounded mock, official Wang 1.0.11 Mac ARM64
strict ownership clean and Source/WBC/Native 12/12 each. Native physical
provider unavailable. Exact MediaDevices commit
`78a63007b2fe3462c3c6bd921e1de97826f76b80`; v3 lock generated and verified
with the official resolver. Use this guide to scope design/integration;
do not cite invented callable APIs or platform support.

1. Read README, AGENTS and `wang-toolchain.toml`. Require exact official
   Wang 1.0.11 / v1.0.11 via latest-only external qualification; no old compiler
   fallback or unverified version claims.
2. Use the exact locked BlackEngine-MediaDevices device identity, generation,
   permission lease, session and packed frame contracts.
3. Separate explicit inventory/permission, requested camera mode, full group
   admission, staged native session, bounded frame delivery and retirement.
4. Treat camera mode as exact rational FPS and explicit pixel/stride/extent.
   A native provider must confirm the actual selected mode. No hidden
   resampling, conversion or fallback.
5. Admit simultaneous streams only when the exact mode combination is
   confirmed by the provider. Pass the caller-owned ordered registry list
   to `TryStartMockGroup` with independent permission receipts, and again to
   `PollLive`, `OfferFrame`, `AcquireFrame`, `FrameReadable`, `FrameSequence`
   and `Close`. Never retain, copy or fabricate registry authority. Stable
   owner/provider/identifier checks occur before effects; session generation
   is checked separately. `ReleaseFrame` needs only the exact held queue lease
   even after group close. On failed stage retire only owned newly opened
   sessions; never destroy an existing working session implicitly.
6. Synthetic tests: stale/foreign generation and owner, invalid/duplicate mode,
   denied permission, exact output budgets, combination refusal, busy rollback,
   revocation and monotonic frame sequence. Do not access physical devices
   automatically.
7. Use the descriptor-only frame ring for synthetic ownership validation:
   exact producer and fresh consumer ticket identities, preview ready-only
   eviction, FIFO explicit backpressure, held release after close; no pixels
   retained or copied. Do not infer native performance from mock counts.
8. Later native gates must verify the exact CWANG=0 compiler/provider,
   real permission with user approval, bounded resource lifecycle and platform
   behavior. Keep camera capture separate from rendering, video encoding,
   networking, and microphone capture.

The recorded synthetic tests do not imply physical hardware or other target qualification.
