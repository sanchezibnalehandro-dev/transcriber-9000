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
