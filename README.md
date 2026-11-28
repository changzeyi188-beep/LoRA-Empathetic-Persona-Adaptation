# CSAI 2026 — Supplementary Materials

Supplementary materials for **Empathetic Persona Adaptation for Elderly Care via LoRA Adapter Fusion**.

This repository documents the matched-update Mix/Fusion experiment and the character-data-size ablation.

| File | Contents |
|---|---|
| [training_configs.md](training_configs.md) | Training configurations, optimisation budgets, adapter fusion settings, generation parameters, and software versions. |
| [prompts.md](prompts.md) | Training and inference system prompts, evaluation instructions, and scoring rubrics for the 60-question dialogue and 32-question character evaluations. |
| [ablation_results.csv](ablation_results.csv) | K/P/S/G scores and P/S/G means for all sixteen fixed-update ablation configurations and the Base model under both prompting conditions (34 rows). |

Each character-evaluation category contains eight questions and uses a 0–4 scale. P/S/G Mean averages the three unrounded category means, equivalently the 24 P/S/G item scores. Knowledge (K) is reported separately. `generic` and `minimal_role` denote the two system-prompt conditions. Base uses no fine-tuning (`samples=0`, `steps=0`).

The Mix/Fusion experiment uses a matched budget of 575 optimisation updates. Mix ratios indicate sample-count quotas, while Fusion ratios indicate weights on independently trained adapter updates. The matched update budget does not equalise data diversity, repetition, or token budgets.

The repository contains supplementary documentation and aggregate ablation scores. Training datasets, model weights, generated answers, and item-level evaluation reasons are not included.
