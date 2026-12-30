# Agent engineering rules

- This is the public MIT repository `neko233-com/BlackEngine-CameraCapture`.
  Never import a private reference implementation, user project, device photo,
  private asset, token or captured frame into this repository.
- Use current official Wang and canonical PascalCase module/file/type/public API
  names; no nested types, old module aliases, raw Ptr/Lib FFI or CWANG=1 fallback.
  The normal consumer target is CWANG=0.
- Every Wang package must declare its exact required official toolchain in
  adjacent `wang-toolchain.toml`. This package requires 1.0.11 / v1.0.11;
  the latest-only external family qualification enforces this declaration
  until native compiler enforcement arrives. Do not use a legacy fallback.
- Reuse the exact BlackEngine-MediaDevices identity, permission, session and
  frame contracts. Lock a verified public source commit. Do not invent a second
  permission authority or rewrite another repository's lock/identity.
- Separate pure capability planning, mock session logic, and native provider
  operations. A mock never proves physical camera access or platform support.
  Public support claims require actual target/provider evidence.
- Permission and device activation are explicit separate actions. Never open a
  physical camera/microphone, trigger an OS permission dialog, read user
  images, or change privacy settings as an automated test without separate
  explicit user authorization for that action.
- Exact device generation/mode/group, bounded budgets and provider ownership
  must be checked before side effects. No implicit fallback or destructive
  replacement of an active session. All acquired resources get deterministic
  retirement; frame buffers are bounded and raw addresses remain provider-owned.
- Test the smallest meaningful synthetic boundary cases first. No massive
  files, routine heavy local builds, or paid/private/larger runners. Use the
  approved free public hosted primary qualification only when required.
- Until a source candidate and physical provider are actually qualified, keep
  README/status exact. Push ordinary main only after scoped validation; do not
  force push, publish a tag, or claim a release without the required gates.
