---
name: blackengine-camera-capture
description: Plan and integrate BlackEngine camera acquisition with explicit device selection, exact modes, permission, bounded frame ownership and simultaneous group admission.
---

# BlackEngine-CameraCapture

Current state: initial public MIT source checkpoint, compiled/actual source
qualification pending and native provider unavailable. Exact MediaDevices
commit: `b6382d4ef02edff874bf79375434615fb938dcb7`. The v3 lock is
review-authored and awaits official no-update resolver verification. Use this guide to scope design/integration;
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
   confirmed by the provider. On failed stage retire only owned newly opened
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

No local compiler or hardware test is implied by this skill.
