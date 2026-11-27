# R18: Sleep-phase consolidation ("models that learn while they sleep")
Researched: 2026-11-27 · Status: current · Provenance: direct (arXiv abstract; Google Research blog read in full)

## 1. Google Research: the "sleep framework" for continual learning
Ali Behrouz & Vahab Mirrokni, Google Research blog, **2026-10-27**:
https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning/ (linked paper: [arXiv 2606.03979](https://arxiv.org/abs/2606.03979))
- **Wake phase:** the model works and stores new information in fast, short-term memory (context).
- **Sleep phase:** "the model unlocks pre-allocated **Mixture-of-Experts (MoE) memory blocks** and updates its numerical weights using **self-generated practice examples**."
  - *Consolidation (NREM):* parameter expansion. New **low-rank experts** are added to stable memory blocks (MoE + the "Hope" architecture), and short-term knowledge is
    distilled into them (on-policy GKD + RL imitation with a Levenshtein/semantic reward), so old parameters aren't overwritten.
  - *Dreaming (REM):* the router activates **random experts** to generate synthetic "dreams". Gradient-based data selection keeps the best ones, then SFT + RL refinement.
- **Results (blog):** near-zero forgetting on continual translation (Manchu, Kalamang); near-perfect BABILong to 10M tokens; SQuAD 48.9% / CPT 46.2% vs SFT and SEAL;
  AIME 24/25 79.2/69.0%, HMMT 25 46.1% vs SFT, GRPO, OPSD.
- **Nature:** gradient training (distillation + RL) on newly added low-rank experts, so it needs local training compute.

## 2. "Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference"
Sangyun Lee et al., [arXiv 2605.26099](https://arxiv.org/abs/2605.26099) (v1 2026-05-25):
- The model periodically converts recent context into persistent **fast weights in its SSM blocks** via N offline recurrent passes with a **learned local rule**, then clears
  the KV cache. Extra compute moves to sleep; wake-time latency is unchanged.
- Gains grow with sleep length, most on deeper reasoning (cellular automata, multi-hop graph retrieval, math).
- **Nature:** an architecture feature (SSM-attention hybrids trained for it). It updates fast weights, not the base weights, so it doesn't apply to off-the-shelf MoE checkpoints.

## How the three "while you sleep" lines differ
| | Weight-Space Programming (R17) | Google sleep framework | Lee et al. sleep |
|---|---|---|---|
| Who changes the weights | A frontier LLM (e.g. Claude) reasoning over them | Gradient training on new low-rank experts | A learned local rule in SSM blocks |
| Gradients / training compute | **No** (forward passes only) | Yes | Built into the architecture |
| Works on off-the-shelf models | Yes (≤9B shown) | Needs its MoE expansion setup | No: needs a model trained for it |
| Fit for this project | **Primary path** | Inspiration for **adding low-rank experts** to the local MoE + "dreaming" data | Not directly usable |
