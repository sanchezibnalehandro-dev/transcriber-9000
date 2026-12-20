# M3.0 — reconnaissance (partial)
Baseline: 3e1e3c29416e588d1c89848d80c9690a8dc06c16, inspected 2026-12-20.
- README.md and SETUP.md: production Windows direct full-transcript route, 32768 context, overflow fails without truncation, no overwrite, CUDA automatic / CPU explicit. Windows historical LONG timings 56 s CUDA, 8m51s CPU; not Mac benchmarks.
- llama-helper/Cargo.toml: llama-cpp-2 pinned =0.1.156, default-features=false, openmp, cuda feature only. Verify dependency Metal feature and native build requirements before edits.
- report_pipeline.py: lines 26, 101, 489, 508: CUDA_GPU_LAYERS=99, nonzero offload labelled cuda, CLI cpu/cuda only. Need explicit backend identity while preserving existing contract.
- transcriber_app.py: lines 101–102 macOS disable flag and CUDA DLL list; 177–254 runtime discovery and command building; 1762–1868 report dispatch and fallback; 1943 onward model UI gating. Do not simply remove platform guard.
- resources/report_models.json: existing pinned 9B Q4_K_M (6169341984 bytes) and 4B Q4_K_M (3013027808 bytes), revisions and SHA-256. Reuse unchanged.
- packaging/README_MACOS.md: self-contained arm64 app, ad-hoc signature, Application Support data, existing Whisper CI; physical Mac acceptance pending.
- AGENTS.md: preserve shared architecture and semantic acceptance; do not restore old evidence pipelines.
- Old feature/macos-reports-m3 diverges (1 ahead, 18 behind main); only unique file .github/workflows/m3-macos-report-helper.yml, 69 lines. Workflow builds CPU helper and tests ping/shutdown JSONL, architecture/signature. No evidence of real Qwen inference or Metal from workflow contents alone. Do not merge wholesale.
Remaining audit: inspect AI_REPORT_STATUS, Rust source and Cargo.lock, llama_helper_client.py, report_model_manager.py, runtime path module, macOS packaging/spec and CI, tests and fixtures; verify old workflow run results; inspect upstream Meetily per AGENTS.md and pinned dependency feature support. Code search returned no results; direct file reads worked. No tests run in this audit.

## M3.0-A — helper/client inspection
- llama-helper/src/main.rs: 148 initializes LlamaBackend; 192 uses with_n_gpu_layers(gpu_layers), no CUDA-specific selection at that call. 229–234 configures context and batch; 248–254 rejects overflow. Existing protocol accepts gpu_layers, so Metal may reuse it without wire changes. Actual offload still requires proof.
- llama_helper_client.py: 124–125 forwards context_size/gpu_layers; 208–224 subprocess launch has Windows-specific creation flag path; inspect full launch block in implementation. No separate Mac client justified.
- Cargo.lock pins llama-cpp-2 and sys dependency; no upgrade approved. Verify Metal feature upstream before edits.
- AI_REPORT_STATUS_2026-09-07.md: 9B accepted production candidate; 4B LONG failed semantic acceptance, retain only lightweight alternative. Preserve direct route and 32768 context contract; memory constraints must be explicit.
- No build or runtime test performed. Upstream Meetily and dependency feature verification remain pending.

## M3.0-B — upstream Metal reconnaissance (2026-12-20)
Verified exact pinned llama-cpp-2 0.1.156 exposes metal -> llama-cpp-sys-2/metal: https://docs.rs/crate/llama-cpp-2/0.1.156/features . Proposed additive feature metal = ["llama-cpp-2/metal"], retain existing CUDA and CPU, no dependency upgrade. Proposed command: cargo build --locked --release --manifest-path llama-helper/Cargo.toml --features metal. Not executed.
Meetily inspected Cargo manifest (web snapshot pins 0.1.146): https://github.com/Zackriya-Solutions/meetily/blob/main/llama-helper/Cargo.toml and CI https://github.com/Zackriya-Solutions/meetily/blob/main/.github/workflows/build-devtest.yml ; explicit metal feature for macOS sidecar. This supports approach, not proof of our runtime. Full upstream summary engine inspection remains pending.
Risk: upstream open issue https://github.com/Zackriya-Solutions/meetily/issues/917 reports strong import of macOS 15-only MTLResidencySetDescriptor when building for older OS. Applicability to our 0.1.156 unverified. Align MACOSX_DEPLOYMENT_TARGET and CMAKE_OSX_DEPLOYMENT_TARGET with existing app minimum (verify first); inspect vtool, otool, nm imports; test on actual minimum supported OS. No claim of fix or reproduction.
