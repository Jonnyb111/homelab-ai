# Current recommendation (2026-11-27, pending owner answers)

Builds on: budget.md, M02, M03, M04.

## Phase 0: prove the idea on hardware you own (~$650, now)
1. Put a new **4 TB Gen4 NVMe** in the RTX 3060 desktop and install **Ubuntu** (runbook: `05-build/output/B01-desktop-node.md`).
2. Run **InferSSD + colibri** on it and serve on the LAN, behind Tailscale or a reverse proxy with an API key.
   This is a DIY WiCi One.
3. Use the laptop as the client and run the Qwen3.6-35B-A3B drafter on its RTX 4070.
4. Run experiments **E1–E4** (`06-benchmark/CONTEXT.md`), above all **E2**: is a ~2–3 min giant-model review acceptable?

## Phase 1: buy based on what E1–E4 show
| If… | Then buy | Cost |
|---|---|---|
| The critic works but the drafter is too weak on the laptop | 128 GB Strix Halo box as the resident drafter (desktop stays the critic) | ~$3,300 |
| The critic is too slow on the 3060 | RTX 5060 Ti 16 GB in the desktop (≈ WiCi One base) | ~$800 |
| You want one box for drafter + critic + fine-tuning, budget allows | DGX Spark | $6,950 |
| You need Spark-class critic speed and keep the PC | RTX 5090 in the desktop | $5,600–6,900 |

## Not recommended now
- **WiCi One hardware**: same GPUs as DIY for $1,200–3,000+ more, preorder stage, vendor-only benchmarks.
  Revisit after independent reviews, or if driver mode (the GPU appearing local to *apps*) becomes a real need.
- **64 GB unified-memory boxes**: too small for the drafter plus an expert cache.

## Black Friday note
The $3,299 128 GB deal (R02) ends around Dec 1. Buying it now skips the Phase 0 evidence. Waiting risks paying ~$200–500 more later.
That trade-off is the owner's call (D-002).
