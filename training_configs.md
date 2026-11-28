# Training and generation configurations

This document describes the training, adapter fusion, and generation settings for the matched-update Mix/Fusion experiment and the character-data-size ablation. Configured values, effective saved arguments, and measured endpoints are distinguished.

## Shared model identity

Base model and tokenizer: **Qwen2-7B-Instruct**, also recorded by the character experiment as **Qwen2-7B-Instruct**. The upstream model commit is Not Recorded. The saved local model-config SHA256 is `8b9a4f6c0acf4854a2d301616d4203039c3d7972cb0a557dae98686b6c3ae4b2`. Adapter target modules are q_proj, k_proj, v_proj, and o_proj.

## Common training settings, verified across every run in each experiment

| Setting | Full-data fusion / Mix experiment | Character ablation |
|---|---|---|
| Learning rate | 0.0002 | 0.0001 |
| Per-device batch size | 1 | 1 |
| Gradient accumulation | 8 | 8 |
| Optimizer | adamw_torch_fused | adamw_torch_fused |
| Scheduler | linear | linear |
| Configured epochs | 3 | 4 |
| Warmup steps | 0 | 0 |
| Warmup ratio | null (recorded) | null (recorded) |
| Weight decay | 0.0 | 0.0 |
| Adam beta1 | 0.9 | 0.9 |
| Adam beta2 | 0.999 | 0.999 |
| Adam epsilon | 1e-08 | 1e-08 |
| Training seed | 42 | 42 |
| Data seed | 42 | 42 |
| BF16 | true | true |
| FP16 | false | false |
| TF32 | null (recorded) | null (recorded) |
| Gradient clipping | 1.0 | 1.0 |
| Gradient checkpointing | false | true |
| Full determinism | false | false |
| Drop final dataloader batch | false | false |
| Evaluation during training | no | no |
| Automatic checkpoint strategy | no | no |
| Load best model at end | false | false |
| Maximum sequence length | 1024 | 512 |
| Loss masking | final assistant only, effective labels after causal shift | Full-sequence NLL; padding labels masked with -100 |
| Nominal effective batch size | 8 | 8 |
| LoRA dropout | 0.05 | 0.05 |

A positive max_steps overrides configured epochs. The effective batch size is nominal: epoch-tail updates can contain fewer than eight records. All selected models are final-update adapters, saved explicitly after training, with no test-score checkpoint selection. The custom final-assistant labels in the Mix/Fusion experiment determine the loss; a generic assistant_only_loss flag does not describe that custom encoder.

## Full-data sources and six Mix runs

The shared Fusion budget is 12 Novel updates + 563 KokoroChat updates = **575 updates**. Each Mix-R8 and Mix-R16 run has its own 575-update linear-decay schedule. Each source starts independently from Base; the two source schedules have 12 and 563 updates, respectively.

| Run | Novel / Kokoro records | Rank / alpha / scaling | Configured max_steps = actual updates | Actual epochs | Exposures / unique seen | Trainable parameters |
|---|---|---|---|---|---|---|
| novel_full95_r8 | 95 / 0 | 8 / 16 / 2 | 12 | 1.000000000 | 95 / 95 | 5046272 |
| kokoro_full4500_r8 | 0 / 4500 | 8 / 16 / 2 | 563 | 1.000000000 | 4500 / 4500 | 5046272 |
| mix_80_20_r8 | 84 / 21 | 8 / 16 / 2 | 575 | 41.076190476 | 4313 / 105 | 5046272 |
| mix_80_20_r16 | 84 / 21 | 16 / 32 / 2 | 575 | 41.076190476 | 4313 / 105 | 10092544 |
| mix_60_40_r8 | 63 / 42 | 8 / 16 / 2 | 575 | 41.076190476 | 4313 / 105 | 5046272 |
| mix_60_40_r16 | 63 / 42 | 16 / 32 / 2 | 575 | 41.076190476 | 4313 / 105 | 10092544 |
| mix_40_60_r8 | 42 / 63 | 8 / 16 / 2 | 575 | 41.076190476 | 4313 / 105 | 5046272 |
| mix_40_60_r16 | 42 / 63 | 16 / 32 / 2 | 575 | 41.076190476 | 4313 / 105 | 10092544 |

Mix ratios specify data quotas: 84/21, 63/42, and 42/63 Novel/KokoroChat records, respectively, with 105 records per mixture. Each Mix exposes 4,313 records in total (41.076190476 repetitions per record on average). Fusion uses all 95 Novel records and all 4,500 KokoroChat records once; these sources are shared across the three fusion exports. Equal updates do not equalize distinct records, diversity, repetition, or token/compute budgets.

| Run | Measured input tokens | Measured effective supervised tokens | Trainer runtime (seconds) |
|---|---|---|---|
| novel_full95_r8 | 14101 | 2219 | 8.0055 |
| kokoro_full4500_r8 | 1185246 | 127240 | 485.5621 |
| mix_80_20_r8 | 744342 | 106207 | 385.3041 |
| mix_80_20_r16 | 744342 | 106207 | 386.4462 |
| mix_60_40_r8 | 824878 | 110700 | 398.8981 |
| mix_60_40_r16 | 824878 | 110700 | 399.9767 |
| mix_40_60_r8 | 936649 | 111943 | 426.6817 |
| mix_40_60_r16 | 936649 | 111943 | 423.2336 |

Effective supervised tokens count nonmasked labels after the causal shift, rather than every input token. Runtime is Trainer time and excludes model loading and export.

## Actual cat fusion settings

| Fusion | Novel / Kokoro weights | Final rank / alpha / scaling | Final adapter parameters | Export precision | Extra updates |
|---|---|---|---|---|---|
| fusion_80_20 | 0.8 / 0.2 | 16 / 16 / 1 | 10092544 | BF16 | 0 |
| fusion_60_40 | 0.6 / 0.4 | 16 / 16 / 1 | 10092544 | BF16 | 0 |
| fusion_40_60 | 0.4 / 0.6 | 16 / 16 / 1 | 10092544 | BF16 | 0 |

PEFT version: **0.19.1**. The two independently trained source adapters each have rank 8, alpha 16, scaling 2, and FP32 saved weights. Cat fusion concatenates scaled A blocks and unscaled B blocks. For source i, s_i = alpha_i/r_i:

$$A_f=\operatorname{cat}_{\mathrm{rows}}(w_1s_1A_1,w_2s_2A_2),\quad B_f=\operatorname{cat}_{\mathrm{cols}}(B_1,B_2),\quad s_f=1,$$

$$\Delta W_f=s_fB_fA_f=w_1s_1B_1A_1+w_2s_2B_2A_2.$$

The saved BF16 tensors were verified exactly against these blocks after the actual destination cast. They are not claimed to equal the ideal FP32 sum bit for bit. Fusion weights describe adapter updates, not data sampling fractions. No post-fusion fine-tuning occurred. Mix-R8 matches the source rank and cumulative trainable-parameter update budget; Mix-R16 matches the final adapter parameter count.

## Sixteen independent character-ablation runs

Every run reloads the same Base and initializes a new rank-8/alpha-16 LoRA (scaling 2). It has its own optimizer and linear scheduler; intermediate checkpoints from a longer run are not substituted. The original nested subsets and data order are retained. The only actively changed training hyperparameter is max_steps.

| Run | Records | Configured max_steps = actual updates | Actual epochs | Record exposures | Unique seen | Input tokens | Effective supervised tokens |
|---|---|---|---|---|---|---|---|
| novel_n24_s12 | 24 | 12 | 4.000000000 | 96 | 24 | 13988 | 13892 |
| novel_n24_s24 | 24 | 24 | 8.000000000 | 192 | 24 | 27976 | 27784 |
| novel_n24_s36 | 24 | 36 | 12.000000000 | 288 | 24 | 41964 | 41676 |
| novel_n24_s48 | 24 | 48 | 16.000000000 | 384 | 24 | 55952 | 55568 |
| novel_n48_s12 | 48 | 12 | 2.000000000 | 96 | 48 | 14572 | 14476 |
| novel_n48_s24 | 48 | 24 | 4.000000000 | 192 | 48 | 29144 | 28952 |
| novel_n48_s36 | 48 | 36 | 6.000000000 | 288 | 48 | 43716 | 43428 |
| novel_n48_s48 | 48 | 48 | 8.000000000 | 384 | 48 | 58288 | 57904 |
| novel_n71_s12 | 71 | 12 | 1.338028169 | 95 | 71 | 14200 | 14105 |
| novel_n71_s24 | 71 | 24 | 2.676056338 | 190 | 71 | 28786 | 28596 |
| novel_n71_s36 | 71 | 36 | 4.000000000 | 284 | 71 | 43020 | 42736 |
| novel_n71_s48 | 71 | 48 | 5.338028169 | 379 | 71 | 57305 | 56926 |
| novel_n95_s12 | 95 | 12 | 1.000000000 | 95 | 95 | 14291 | 14196 |
| novel_n95_s24 | 95 | 24 | 2.000000000 | 190 | 95 | 28582 | 28392 |
| novel_n95_s36 | 95 | 36 | 3.000000000 | 285 | 95 | 42873 | 42588 |
| novel_n95_s48 | 95 | 48 | 4.000000000 | 380 | 95 | 57164 | 56784 |

All sixteen runs cover 100% of their subset. Each has 5,046,272 trainable adapter parameters; saved source adapters are FP32 despite BF16 backbone training. Epoch-tail accumulation explains why observed exposures are not always updates × 8. The full-sequence loss includes system/user/assistant tokens; effective supervision excludes the first causal position.

## Recorded generation settings

| Parameter | Full-data Mix/Fusion: dialogue60 | Character32: generic | Character32: minimal_role |
|---|---|---|---|
| do_sample | false | false | false |
| num_beams | 1 | 1 | 1 |
| max_new_tokens | 256 | 256 | 256 |
| repetition_penalty | 1.05 | 1.05 | 1.05 |
| no_repeat_ngram_size | 0 | 0 | 0 |
| eos_token_id | 151645 | 151645 | 151645 |
| pad_token_id | 151643 | 151643 | 151643 |
| use_cache | true | true | true |

Loading uses the same BF16 Base and one frozen adapter via PEFT, with no merge into the backbone. Generation is greedy in evaluation/inference mode with seed 42. Recorded temperature=0.7, top_p=0.8, and top_k=20 are **inactive** because do_sample=false. Saved max_length=20 is overridden by max_new_tokens=256. Only newly generated tokens are decoded with skip_special_tokens=True and strip(); no answer repair is applied. Length-limit flags require reaching 256 new tokens without terminal EOS. No generated answer is included here.

## Software versions

| Package | Recorded version |
|---|---|
| torch | 2.12.0.dev20260407+cu128 |
| transformers | 5.12.1 |
| trl | 1.4.0 |
| peft | 0.19.1 |
| datasets | 5.0.1 |
| accelerate | 1.13.0 |
| safetensors | 0.7.0 |

## Configuration records

The settings are documented from saved training configurations, adapter configurations, trainer states, training metrics, fusion validation records, and generation manifests.
