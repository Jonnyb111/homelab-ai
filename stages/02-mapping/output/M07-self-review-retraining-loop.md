# M07: Self-review retraining loop for a local MoE (training stays local)

Sources: R07 (routing telemetry), R08 (no live adapters), R10 (methods), R11 (tooling and memory), R12 (policy note). Status: **proposed; untested**.

> **Update 2026-11-27:** the owner's "training model weights" means **training while you sleep**, i.e. Weight-Space Programming (R17) plus sleep consolidation (R18).
> The **primary path is now M10** (Claude edits the weights nightly, no gradients). This gradient loop is the fallback for adding genuinely new skills.

## The idea in one line
Use colibri's routing telemetry to learn **which experts your own work actually uses**, then retrain **only those experts** (ESFT-style) on
preference pairs from a self-review loop. Merge, re-export to GGUF, and redeploy only if a frozen eval gate passes.

## Loop
```
 1 SERVE     the local model answers real tasks (via M06)            ─┐ colibri writes .coli_usage: <layer> <expert> <count>
 2 REVIEW    a critic scores or corrects each answer                  │   (Qwen3.8 engine; Qwen3.6 engine doesn't write it)
             - local critic: bigger MoE on InferSSD (M04) = pure self-review
             - optional: owner edits = gold labels
 3 PAIRS     (prompt, rejected draft, chosen correction) → dataset/
 4 SELECT    rank experts by .coli_usage counts on the task prompts → top-k experts per layer (ESFT relevance proxy)
 5 TRAIN     bf16 LoRA (or full fine-tune) on the selected experts only, router frozen; DPO/KTO with TRL/Unsloth
 6 MERGE     merge LoRA → convert_hf_to_gguf → quantize               (engines can't load adapters on streamed experts)
 7 GATE      frozen eval: task suite + general suite + SAFETY suite + length check; must beat the current model
 8 DEPLOY    swap the GGUF in colibri/InferSSD; keep the previous one for rollback
 └─ repeat weekly or every N hundred pairs
```

## Why this combination is new and useful
- ESFT needs an expert-relevance score; **colibri already logs expert activation counts per layer on real prompts**. That's a free relevance signal
  and a way to target the model at *your* workload.
- Training a few experts with the router frozen lowers memory (up to ~90% in ESFT) and protects general skills. That matters on a 128 GB box.
- A separate, bigger critic reduces the self-judging bias and verbosity drift seen in Self-Rewarding LMs (R10).

## Risks and mitigations
| Risk | Mitigation |
|---|---|
| Safety behaviour lives in a few experts and can break (RASET) | Safety suite in the gate; exclude known safety-heavy experts from the update set |
| Routing drift | Freeze the router (ESFT); compare `.coli_usage` before and after |
| Verbosity drift, self-bias | Length-normalized preferences; critic ≠ policy model; owner spot checks |
| `.coli_usage` counts ≠ true relevance | Validate against ESFT's gate-score relevance on a sample (E7) |
| ROCm MoE training fails on Strix Halo (`_grouped_mm` segfault, R11) | Test E5 inside the return window. Fallbacks: CPU/fp32 path, or train a smaller MoE (gpt-oss-20b, OLMoE) on CUDA |
| Using Claude as the labeler | Check Anthropic's terms first (R12); the default path uses the local critic |

## Feasibility by model (memory from R11)
| Model to retrain | Memory (bf16 LoRA) | 128 GB Strix Halo | 24 GB 3090 | 12 GB 3060 |
|---|---|---|---|---|
| OLMoE-1B-7B (pipeline prototype) | small | ✔ | ✔ | ✔ (likely) |
| gpt-oss-20b | ~12.8 GB | ✔ | ✔ | borderline |
| Qwen3-30B-A3B / Qwen3.6-35B-A3B | ~63–69 GB | ✔ (if ROCm MoE works) | ✘ (✔ only if MoE QLoRA works: ~17.5 GB) | ✘ |
| Qwen3.8-Flash-Next 177B (the daily driver) | ≫128 GB for LoRA | ✘ (ESFT on a handful of experts *might* fit; research item) | ✘ | ✘ |

**Implication:** the largest model you can realistically retrain locally under $3k is the **30B-A3B class**, on a 128 GB box. The 177B daily driver is
an inference model. Retrain a smaller "specialist" (Qwen3.6-35B-A3B) that the agent routes your recurring tasks to.
