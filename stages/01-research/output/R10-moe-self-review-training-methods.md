# R10: Methods for retraining MoE weights under self-review
Researched: 2026-11-27 · Status: current · Provenance: direct (arXiv abstracts via search) + second-hand summaries

## Which weights to train in an MoE
| Method | What's trained | Result / note | Source |
|---|---|---|---|
| **ESFT** (expert-specialized fine-tuning) | Only the experts most relevant to the task (by relevance score); **router and other experts frozen** | Matches or beats full fine-tuning; up to ~90% less memory, ~30% less time; less suited to coarse MoEs like Mixtral | [arXiv 2407.01906 (EMNLP 2024)](https://arxiv.org/abs/2407.01906) |
| Router Lens critique | Tune the router first to *find* experts, then tune those experts | The frozen router may misidentify experts | [arXiv 2508.19594](https://arxiv.org/pdf/2508.19594) |
| DES-MoE | Learnable router, sparse per-batch expert updates | Aims at forgetting-free multi-domain adaptation | [arXiv 2509.16882](https://arxiv.org/pdf/2509.16882) |
| Router prior bias | Preserve base routing during post-training | Routing drift is a real failure mode | [arXiv 2609.08115](https://arxiv.org/pdf/2609.08115) |
| TT-LoRA MoE | Router trained over frozen adapter experts | Avoids interference between experts | [arXiv 2504.21190](https://arxiv.org/pdf/2504.21190) |
| ⚠ RASET | Tuning a few safety-critical experts | **Expert-level tuning can break safety behaviour localized in a few experts.** Needs a safety regression gate | [arXiv 2605.29708](https://arxiv.org/html/2605.29708) |

## Self-review → training signal
| Method | Loop | Evidence | Source |
|---|---|---|---|
| **Self-Rewarding LMs** | The model answers, judges its own candidates (LLM-as-judge) → preference pairs → **DPO** → repeat | Llama 2 70B improved on instruction following *and* judging; **diminishing returns** and **verbosity drift** across iterations | [arXiv 2401.10020](https://arxiv.org/abs/2401.10020) |
| Process-based self-rewarding | Step-wise self-judged pairs → DPO | For reasoning chains | [arXiv 2503.03746](https://arxiv.org/pdf/2503.03746) |
| Small-model reproduction | Rejection-sampling DPO on Qwen2.5 0.5B | Gains over 2–3 iterations (student project, low rigor) | [Stanford CS224R](https://cs224r.stanford.edu/projects/pdfs/Self_Improvement_variants_on_DPO.pdf) |

## Practical guardrails from the literature
1. Keep a **frozen eval set** (task, general and safety). Promote a new checkpoint only if it beats the old one and doesn't regress safety.
2. Watch **length/verbosity drift** in self-judged pairs; length-normalize or cap.
3. Prefer a **separate or bigger judge** (a critic model) over the same model judging itself, to reduce self-bias.
4. Limit routing drift: freeze the router (ESFT) or regularize it toward the base routing.
