# M12: Phased roadmap and costs

Sources: R13 (live box prices), R22 (NAS/drives), R24 (power), R12/R17 (Claude costs), M11. Prices dated 2026-11-27/28; verify at purchase. *est* = our estimate, not a listing.

## Phase 0: now, $0 hardware
- E9 on the laptop: training-while-you-sleep kit (Claude Opus 5.5 via Claude Code, RTX 4070 8 GB).
- Sync the colibri fork; set up Tailscale on the laptop and phone; try Home Assistant in a VM to learn it.

## Phase 1: brain box (≤ $3,000 main purchase, REQ-11)
| Item | Cost | Source |
|---|---:|---|
| **Minisforum MS-S1 MAX, Ryzen AI Max+ 395, 128 GB / 2 TB: bought 2026-12-02** | **$3,599.99** (0% Affirm) | R13 (Micro Center 702314) |
| ~~ACEMAGIC M1A PRO+ 128 GB, no SSD~~ (earlier pick; no Affirm) | $2,999 | R13 |
| 4 TB Gen4 TLC NVMe (optional, for E8 giant models) | ~$650–700 | R06 |
| *Alt:* AMD Ryzen AI Halo Dev Platform (supported AMD stack + 2 TB) | $3,999.99 list | R13 |
| Financing | Affirm 0% APR (12 mo ≈ $300/mo; check the plan) | R13 |
Gates: E8 (InferSSD tiering), **E14 (6–8 concurrent agents on vLLM, outputs verified)**, E10 (weight edit on a MoE) inside the return window.

## Phase 2: storage, home, resilience (after phase 1 proves out)
| Item | Cost | Source |
|---|---:|---|
| NAS: UGREEN DXP4800 Plus (4-bay, 10GbE) | ~$584–730 | R22 |
| Drives: start with **2 × 24 TB mirrored** (24 TB usable), add 2 later | ~$1,600–1,720 | R22 (Exos X24 ~$800, IronWolf Pro 24 TB $859.99) |
| UPS (brain box + NAS + router) | ~$150–300 *est* | R24 |
| Home Assistant box + Zigbee/Thread radio | ~$150–250 *est* | R23 (the owner's 2014 Pi can't run HA, R30) |
| **Phase 2 total** | **~$2,500–3,000** | |

## Optional: a CUDA media worker (owner question, 2026-11-28)
**ACEMAGIC M1A PRO (Intel i9-13900HK + RTX 5060, 32 GB DDR5 upgradable to 96 GB, 1 TB): $1,399** (was $1,899; live store data, in stock; variant 50760547008818).
- **Adds:** CUDA for tools that are NVIDIA-first (ComfyUI image/video, NVENC encoding, Whisper/TTS on CUDA, small-model weight-edit experiments like E9).
  Also an always-on media worker for the shorts pipeline, so the brain box keeps its memory for agents and the big models.
- **Doesn't add:** memory to the brain box (no pooling across boxes, D-015). The RTX 5060's small VRAM limits image/video generation.
- **Overlap:** the owner's laptop (i9-13900HX + RTX 4070 8 GB, 32 GB) is a similar CUDA machine already, and the RTX 3060 desktop would be too if repaired.
- **Pair cost:** $3,299 (Strix Halo 2 TB) + $1,399 = **$4,698** (or $4,398 with the no-SSD Halo), well over the phase-1 cap.
- **Recommendation:** phase 2 at the earliest. Buy it only once the shorts pipeline shows which steps need CUDA or a dedicated worker; until then, use the laptop.

## Phase 3: scale-out (only if E14 shows day-time contention, or a bigger brain model is wanted)
| Item | Cost | Why |
|---|---:|---|
| Second 128 GB Strix Halo node | ~$3,000–3,300 | 2× concurrency; colibri cluster / llama.cpp RPC for 256 GB giant models (M08 combo) |
| or a DGX Spark-class node | ~$6,950 | mature CUDA vLLM serving + turnkey training |
| or a **hybrid giant-model node**: used EPYC + 256 GB DDR4 + RTX 3090 | ~$6,000 (R28 builder estimate) | runs DeepSeek V4.1 Flash 3-bit at ~26 tok/s (41 across 4 users); **4-bit = +$798 RAM**; CUDA. Loud, ~server power: closet/garage only |
| 10GbE switch/cabling | *est* $150–400 | wire the nodes and the NAS (the BE800 has only 2 × 10G, one used as WAN, R30) |

**R28 lessons for phase 3:**
- A second Strix Halo over USB4 **mostly buys memory, not speed**: +23% decode, −13% prefill, ~9.2 Gbps real on a 40 Gbps link. Buy one for **concurrency** (separate agent pools), not to speed up one giant model.
- For a resident **3–4-bit** giant model, the hybrid DDR4 node has the cheapest upgrade path.
- On the phase-1 box, giant models stay **SSD-streamed or 1–2-bit**. Pick the bit width first: 2-bit gives one different token every ~11.
- **Set the Linux GPU-memory kernel parameter** on the Strix Halo box (~120 GB GPU-usable).

## Running costs vs REQ-10 ($150–400/month)
| Item | Monthly | Notes |
|---|---:|---|
| Claude orchestrator, **Sonnet 5.5**, ~200 interactions/day | ~$95 | R12 estimate; Opus 5.5 ≈ $190 |
| Nightly weight edits **on API pricing** | ~$30–80 **per run** | R17 (0.8B Exp-8 run). **Nightly = ~$900–2,400/mo, over budget** |
| → **weekly** edit runs instead | ~$120–320 | or run them through a Claude subscription's Claude Code usage (as the R17 kit does); check plan limits |
| Electricity (box + NAS + HA, ~150 W avg) | ~$18 | R24, at $0.17/kWh |
| **Total (Sonnet + weekly edits + power)** | **~$233–433** | fits the budget at the low/middle end; Opus as default orchestrator pushes it over |
**Budget rule of thumb:** Sonnet orchestrates, Opus only for hard planning or weight edits. Gate night runs on real failure clusters (System One) rather than every night.
