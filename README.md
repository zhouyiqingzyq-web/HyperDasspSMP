# HyperDasspSMP

HyperDasspSMP is a hyperspectral target tracking research workspace built around ViPT/DaSSP-Net, layerwise spectral queries, HSI prompts, candidate elimination, TMoE adapters, and fixed/dynamic template tracking.

## Repository snapshot

This repository contains the source code, model configurations, scripts, documentation, reference implementations, evaluation summaries, and a compressed source snapshot stored as five Git-safe parts; see `SOURCE_SNAPSHOT_PARTS.md`. Large generated artifacts (datasets, Qwen caches, checkpoints, and raw prediction dumps) are intentionally not stored in normal Git because GitHub has a 100 MB per-file limit and repository size limits. Their local paths and sizes are listed in `UPLOAD_OMISSIONS.md`.

- `DaSSP-Net/`: main implementation
- `GMMT-AAAI2024/`: GMMT reference implementation
- `SPMTrack-reference/`: SPMTrack reference implementation
- `SESSION_REPLY_ARCHIVE.md`: concise archive of the Codex session conclusions and operations
- `source_snapshot.tar.gz.part00` … `.part04`: compressed source snapshot parts
