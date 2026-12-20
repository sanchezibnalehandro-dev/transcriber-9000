# M3 — Unified local AI reports for macOS
Approved 2026-12-20. Baseline main: 3e1e3c29416e588d1c89848d80c9690a8dc06c16.
Goal: feature parity for local reports on Apple Silicon without breaking Windows.
One shared Python report pipeline, Rust llama-helper JSONL protocol, templates, model manager and pinned GGUF catalog. Platform-specific runtime discovery, acceleration (CUDA/Metal/CPU) and packaging only. No Ollama, external inference API, new model or report architecture. Preserve source media, no-overwrite and explicit CPU fallback. Read root AGENTS.md and AI_REPORT_STATUS_2026-09-07.md before implementation; resolve any stale guidance against current code and approved M3 scope. Intel Mac and notarization not in current scope.
Read AUDIT.md, ROADMAP.md, STATUS.md in that order. Update STATUS after each checkpoint with commit, evidence, failures and next action. Do not merge main without explicit approval and acceptance. No secrets or private transcripts in Git.
