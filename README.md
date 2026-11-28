# CSAI 2026 — Supplementary Materials

## Empathetic Persona Adaptation for Elderly Care via LoRA Adapter Fusion

This repository provides supplementary materials for the CSAI 2026 paper on empathetic Japanese dialogue generation and character-trait adaptation using LoRA.

## Repository Contents

| File | Description |
|---|---|
| [training_configs.md](training_configs.md) | Training configurations, LoRA parameters, adapter fusion settings, and generation parameters. |
| [prompts.md](prompts.md) | Training prompts, inference prompts, evaluation instructions, and scoring criteria. |
| [ablation_results.csv](ablation_results.csv) | Character-ablation scores for 16 training configurations and the base model under the generic conversational prompt. |

## Character Ablation

The ablation experiment examines four training data sizes (24, 48, 71, and 95 samples) and four fixed optimisation budgets (12, 24, 36, and 48 steps).

The evaluation includes four dimensions:

- K: Knowledge
- P: Personality
- S: Language Style
- G: Scenario Transfer

The P/S/G mean is used as the principal indicator of character-trait adaptation, while Knowledge is reported separately.

## Purpose

These supplementary materials support the transparency and reproducibility of the experimental methodology described in the paper.
