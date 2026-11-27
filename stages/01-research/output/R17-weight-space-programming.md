# R17: Weight-Space Programming (an LLM edits a model's weights directly, no gradients)
Researched: 2026-11-27 · Status: current · Provenance: direct (the post, arXiv 2611.21449 abstract, replication READMEs read in full)

## The source
**"Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights"**, Rikiya Takehi, Jayden Teoh, Alex Zhang, Omar Khattab
(MIT CSAIL), 2026-11-02. https://rikiyat.github.io/blog/weight-space-programming/ · logs: [RikiyaT/lm_understand-logs](https://github.com/RikiyaT/lm_understand-logs)
· edited model: [RikiyaT/Qwen3.5-0.8B-weight-space-programming](https://huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-programming)

The idea: a frontier LLM (GPT-6 Astra in the post) treats weights like code. It **reads** them to infer behaviour and **writes or edits** them to change behaviour,
with no training loop and no gradients. It's given a Python kernel over the weights and, in some experiments, a small budget of forward passes.
The authors call it a *concept*, not a method.

## Results in the post
| Exp | Task | Result |
|---|---|---|
| 1 | Which game was this 17,253-weight PPO policy trained on? (no tools) | 4/4 correct |
| 2 | What shape does this small diffusion model draw? | 3/3 (drew outlines, so it reads structure rather than simulating) |
| 3 | Training language of a 7.2M char-LM, middle layers only | 3/3; found every copying head |
| 4 | Fix a PPO car policy stuck in a local minimum | edited 3.5% of weights; 0% → 100% success (one deterministic episode, see controls) |
| 5 | Write MinAtar game nets from zero weights, one shot | Breakout 517 vs PPO-500M 25.3 |
| 6 | Write a 1.48M-param Go net | with 50 forward passes, beats a same-size PPO net |
| 7 | Which of two Gemma 3 270M fine-tunes is sycophantic? | **failed from weights alone**; succeeded once given attention patterns |
| 8 | Make **Qwen3.5-0.8B** better at math (Python kernel, ≤50 forward passes, no GPU for the kernel) | traced reasoning loops to one direction in layers 15/19; edited **131,072 weights (0.016%)**: MATH-500 7.9 → 48.1%, GSM8K 13.8 → 67.1%, IFEval 21.0 → 62.3%, token-limit hits 93 → 33% |
| + | Same on Gemma 3 270M (doesn't loop) | **no gain**: editing "could remove an obstacle that hid an ability, but it could not add an ability the model lacked" |

## Replications and controls
| Source | Finding |
|---|---|
| [shapor/weight-space-experiments](https://github.com/shapor/weight-space-experiments) (blind prompts, Claude as agent) | **The Qwen jump is mostly about finishing answers:** with thinking off, the base model scores 45.2% vs the edited model's 44.2%. The car fix is one deterministic episode. MinAtar/Go/car results reproduce. **Claude Opus and Fable read small nets as well as Astra.** |
| [ajaygrover/…-stacking](https://github.com/ajaygrover/weight-space-programming-stacking) | Astra edit replicates (46.8%). **Claude Opus 5.5 found a different, near-orthogonal fix** (the model doubting a correctly read problem): 40% alone; **stacked 52.2%** with 31% fewer tokens. A random edit of the same size gives 20%. A sampling setting (presence-penalty window) changes results a lot |
| [arXiv 2611.21449](https://arxiv.org/abs/2611.21449) (Goworek et al., 2026-11-16) | Writing reproduces. Claude Opus 5.5 writes working nets but often runs out of output tokens. Written nets behave like **compiled programs**. Reading is mostly the **input-layer layout**. Weight-only audits catch poisoning (10/10) but never find the trigger. **Open-weight models lag** |
| [HomoHabilis/weight-space-programming](https://github.com/HomoHabilis/weight-space-programming) | **Local kit: Claude Opus 5.5 via a Claude Code subscription, on one RTX 4070 laptop GPU (8 GB)**, i.e. the owner's laptop. Exp 8 agent run 6–12 h (~$30–80 API-equivalent, or subscription usage). **Exp 9: write fictional company facts into weights**: 0.8B Opus 86% held-out vs LoRA 53%; **9B (4-bit) Opus 96.7% vs QLoRA 47%**. Exp 10: Qwen3.5-4B LiveCodeBench 52.6 → 59.5% (p≈0.05). Kernel sandboxed with bubblewrap |

## What's unknown
- No result yet on a **MoE** or anything above ~9B parameters.
- How much it **adds** abilities versus removing obstacles (the Gemma null result; the shapor control).
- Cost and time scale with model size (a 0.8B edit takes hours of agent time).
