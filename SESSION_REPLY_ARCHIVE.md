# Codex session reply archive

This file records the main conclusions and actions from the HyperDasspSMP Codex session.

## Main model line

The retained baseline is `DaSSP-Net/experiments/vipt/deep_all_layerwise_spectral_query_vipt_init_1t4s_in4_noacc_fp32cross.yaml`. Its flow is: first-frame pseudo-color RGB and HSI template plus target box -> RGB ViPT patch embedding and HSI prompt embedding -> four target-conditioned query tokens and a fixed HSI spectral prototype -> twelve layerwise query states in the ViPT/DaSSP backbone -> candidate elimination, trainable Transformer/TMoE, query-image interaction, and spectral similarity bias -> original CENTER head -> predicted box -> dynamic next-frame template and detached query/prototype state transfer.

Training uses one template and four ordered, GT-centred perturbed search crops. Tracking losses are averaged over the four searches; frame-to-frame state and dynamic-template writes use predictions. Inference searches are centred on the previous predicted box. There is no online Qwen call, quality head, hard score gate, or test-time ground-truth state input in the retained baseline.

## Evaluation conclusions

The strongest recorded HOT2023 native RGB result was AUC 0.650904 at epoch 5 for the retained layerwise spectral query baseline. The strongest Qwen variant was token-prior v2 at AUC 0.645882 (epoch 7). IMEC16 best recorded AUC was 0.666644 (epoch 10) for the retained baseline family; HOT2024 proxy RGB best was 0.669155 (epoch 25). These values are protocol-specific and are not a single cross-dataset score.

## Cleanup action

At the user's request, non-retained `predictions/` directories were removed. Training weights, source, logs, configuration, caches, summaries, and metrics were preserved locally. The deletion manifest was written as `DaSSP-Net/output/deleted_prediction_dirs_manifest_2026-12-24.txt` when that output tree existed.

## Upload note

The repository upload contains source/configuration/documentation and explicit omission documentation for large local caches, datasets, checkpoints, and generated outputs. It does not claim those large binaries were uploaded.

## Follow-up upload

On 2026-12-25, the current source snapshot was rescanned and refreshed. Generated caches, datasets, checkpoints, raw outputs, and credential-bearing environment metadata remain excluded and are documented in `UPLOAD_OMISSIONS.md`.
