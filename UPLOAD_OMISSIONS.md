# Local artifacts omitted from GitHub upload

The workspace contains generated or very large artifacts that cannot be uploaded reliably through the available GitHub API:

- `DaSSP-Net/cache/`: Qwen and dataset feature caches (about 3.4 GB at inspection time)
- `DaSSP-Net/output/`: training/evaluation runtime artifacts and raw predictions
- `DaSSP-Net/pretrained_model/*.tar` and `*.pth.tar`: pretrained/checkpoint files; the largest local files were about 417 MB and 557 MB
- dataset directories and downloaded archives

Source code, YAML configurations, shell/Python launchers, documentation, metrics summaries, and a reproducible compressed source snapshot are included. The omission is explicit so the repository does not imply that binary artifacts are available remotely.

## Current snapshot update

The environment `.aws/` directory and other local session metadata are excluded from the refreshed snapshot to avoid exposing credentials or machine-specific secrets.
