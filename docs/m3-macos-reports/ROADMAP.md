# M3 roadmap
- M3.0: finish source audit, map dependencies and platform contracts, record test baseline and proposed file-level changes. Gate: reviewed audit.
- M3.1: native arm64 CPU helper, locked build, JSONL tests, real pinned Qwen 4B inference and report; verify linked libraries. Gate: evidence, not merely ping.
- M3.2: Metal build and explicit device reporting, real GPU offload verified on physical Apple Silicon, explicit CPU fallback; no silent mislabeling. Measure memory and latency.
- M3.3: reuse model catalog/manager and GUI, platform paths, download/hash/cancel/select/delete, automatic accelerated report and explicit CPU fallback, TXT-only trigger rules preserved.
- M3.4: package self-contained .app with helper and required libraries, architecture/signature checks; no user toolchain install. Keep existing data and Whisper behavior.
- M3.5: Windows and macOS CI regression; real SHORT and LONG semantic acceptance (no invented decisions/actions/owners/deadlines/numbers; broad recall); test both models, context overflow, failure and no-overwrite. Physical Mac Finder launch, download, Metal, report and existing transcription. Record machine specs, memory, timing. No private fixtures committed.
- M3.6: PR review and explicit approval before merge; release only after acceptance. Keep backup/history.
No step marked PASS without recorded evidence. If physical hardware unavailable, mark blocked, not passed.

### Additional native compatibility gate (M3.0-B)
M3.1/M3.2/M3.4: verify app minimum OS, align Rust/CMake deployment targets, inspect vtool/otool/nm and Metal symbol availability (Meetily #917), validate linked libraries and real launch on minimum supported macOS. Do not claim support based on newer CI runner alone.
