# M12: Phased roadmap and costs

Sources: R13 (live box prices), R22 (NAS/drives), R24 (power), R12/R17 (Claude costs), M11. Prices dated 2026-11-27/28; verify at purchase. *est* = our estimate, not a listing.

## Phase 0: now, $0 hardware
- E9 on the laptop: training-while-you-sleep kit (Claude Opus 5.5 via Claude Code, RTX 4070 8 GB).
- Sync the colibri fork; set up Tailscale on the laptop and phone; try Home Assistant in a VM to learn it.

## Phase 1: brain box (≤ $3,000 main purchase, REQ-11)
| Item | Cost | Source |
|---|---:|---|
| **ACEMAGIC M1A PRO+, Ryzen AI Max+ 395, 128 GB, no SSD** | **$2,999** | R13 (live) |
| 4 TB Gen4 NVMe (small extra) | ~$650 | R06 |
| *Alt:* AMD Ryzen AI Halo Dev Platform (supported AMD stack + 2 TB) | $3,999.99 list | R13 |
| Financing | 12 mo 0% ≈ $250/mo · 24 mo 15% ≈ $145/mo (box) | R13 |
Gates: E8 (InferSSD tiering), **E14 (6–8 concurrent agents on vLLM, outputs verified)**, E10 (weight edit on a MoE) inside the return window.

## Phase 2: storage, home, resilience (after phase 1 proves out)
| Item | Cost | Source |
|---|---:|---|
| NAS: UGREEN DXP4800 Plus (4-bay, 10GbE) | ~$584–730 | R22 |
| Drives: start with **2 × 24 TB mirrored** (24 TB usable), add 2 later | ~$1,600–1,720 | R22 (Exos X24 ~$800, IronWolf Pro 24 TB $859.99) |
| UPS (brain box + NAS + router) | ~$150–300 *est* | R24 |
| Home Assistant box + Zigbee/Thread radio | ~$150–250 *est* | R23 |
| **Phase 2 total** | **~$2,500–3,000** | |

## Phase 3: scale-out (only if E14 shows day-time contention, or a bigger brain model is wanted)
| Item | Cost | Why |
|---|---:|---|
| Second 128 GB Strix Halo node | ~$3,000–3,300 | 2× concurrency; colibri cluster / llama.cpp RPC for 256 GB giant models (M08 combo) |
| or a DGX Spark-class node | ~$6,950 | mature CUDA vLLM serving + turnkey training |
| 10GbE switch/cabling | *est* $150–400 | wire the nodes and the NAS |

## Running costs vs REQ-10 ($150–400/month)
| Item | Monthly | Notes |
|---|---:|---|
| Claude orchestrator, **Sonnet 5.5**, ~200 interactions/day | ~$95 | R12 estimate; Opus 5.5 ≈ $190 |
| Nightly weight edits **on API pricing** | ~$30–80 **per run** | R17 (0.8B Exp-8 run). **Nightly = ~$900–2,400/mo, over budget** |
| → **weekly** edit runs instead | ~$120–320 | or run them through a Claude subscription's Claude Code usage (as the R17 kit does); check plan limits |
| Electricity (box + NAS + HA, ~150 W avg) | ~$18 | R24, at $0.17/kWh |
| **Total (Sonnet + weekly edits + power)** | **~$233–433** | fits the budget at the low/middle end; Opus as default orchestrator pushes it over |
**Budget rule of thumb:** Sonnet orchestrates, Opus only for hard planning or weight edits. Gate night runs on real failure clusters (System One) rather than every night.
