# M08: Hardware under $3,000 (main purchase, financed) for local training + inference

Sources: R02, R06, R09, R11, R13, M02, M07. Status: comparison; scores are judgments.

## Options
| | A. 128 GB Strix Halo (**ACEMAGIC M1A PRO+ 128 GB, no SSD: $2,999**, live 2026-11-27) | B. Used RTX 3090 + NVMe in the desktop | C. RTX 5060 Ti + 64 GB RAM + NVMe in the desktop | D. Laptop add-ons |
|---|---|---|---|---|
| Cost | **$2,999 under the cap** + your own NVMe as a small extra (4 TB Gen4 ~$650, or 2 TB for less) | ~$1,600 + $650 + PSU? ≈ **$2,250–2,450** | ~$800 + $225–1,400 + $650 ≈ **$1,700–2,850** | 2nd NVMe ~$650; 64 GB (unofficial) |
| Train a 30B-A3B MoE (bf16 LoRA ~63–69 GB) | **Fits in memory**; ROCm MoE path **unproven** (`_grouped_mm` segfault) | ✘ (✔ only with MoE QLoRA, still WIP) | ✘ | ✘ |
| Train gpt-oss-20b / small MoE | ✔ (ROCm risk) | **✔ CUDA, reliable** | ✔ CUDA (16 GB) | ✘ |
| Daily-driver inference (Qwen3.8-Flash-Next 4-bit, 94 GB) | **✔ resident, ~47–54 tok/s** | Expert offload; depends on desktop RAM | ~50–62 tok/s at 3-bit with 64 GB RAM (R03) | ✘ |
| Giant-model critic (InferSSD 763B) | Untested on ROCm | Good (CUDA tier, 24 GB) | ≈ WiCi One base (2.55 / 75 tok/s) | ✘ |
| Depends on the desktop (currently down, specs unknown) | **No** | Yes (PSU ≥ 750–850 W, slot, cooling) | Yes | No |
| Correctness risk | gfx1151 HIP produced silent garbage once in colibri (R07): needs CPU-vs-GPU checks | Low | Low | — |
| Monthly (12 mo 0% / 24 mo @ 15%) | $250 / $145 | ~$195 / ~$113 | ~$190 / ~$110 (at $2,300) | — |

## Option E: WiCi One 5060 Ti at the Black Friday price ($2,699)
| Goal | WiCi One 5060 Ti + laptop + 3060 desktop | vs A (128 GB Strix Halo, $2,999) |
|---|---|---|
| **Local MoE retraining** (30B-A3B bf16 ≈ 63–69 GB) | ✘ 16 GB VRAM + ~8 GB RAM (inferred) + 6-core Core 3 100U. The laptop (8 GB/32 GB) can't do it either, and the desktop is down | ✔ fits (E5) |
| Specialist inference (Qwen3.6-35B, Gemma 4 26B) | ✔ good (Gemma 4 26B 140 tok/s, vendor) | ✔ |
| Giant-model critic | ~2.5–8 tok/s; **1 TB SSD** fits only 1–2 giant models; small expert cache, so big topic-switch drops (R16) | ~100+ GB cache; Gen4 SSD (M09) |
| Claude front end + local tools | API ✔; coding-agent integration "in development"; SDK gated | ✔ colibri/InferSSD |
| Wireless GPU for laptop apps/games | ✔ unique. But the laptop already has a 4070 8 GB | ✘ |
| Price / monthly (12 mo 0% / 24 mo @15%) | $2,699 / $225 / $131, preorder | $2,999 + SSD / $250 / $145 |

**Verdict:** a good price *for a WiCi One*, but it **misses the main goal (local retraining)**, and the owned hardware can't fill that gap.
**$300 more** (plus an SSD) buys ~5× the memory for models and local training. Option E is only worth it if "wireless GPU for laptop apps/games" becomes a goal,
and then as a second device. A DIY 5060 Ti in the desktop (~$800) gives the same GPU for API use.

## Option E×2: two WiCi Ones "daisy-chained" (owner question, 2026-11-27)
- **WiCi doesn't pool boxes.** Its docs have no multi-box or cluster mode. The app "scans the local network automatically and selects the first reachable Box".
  The product is one GPU shared by many devices, not many GPUs acting as one (R15).
- **What works out of the box:** two independent boxes, each its own API endpoint or virtual GPU. Run different jobs on each (e.g. chat/voice on one,
  giant-model reviewer or image generation on the other), or give each household device its own.
- **Pooling with our own software (only if WiCi allows custom software on the box, which is unknown):** colibri cluster mode (each box streams its
  share of experts from its own SSD) or llama.cpp RPC (layers split across boxes). Wire the two boxes together; don't link them over Wi-Fi.
- **Totals:** ~32 GB VRAM + ~16 GB RAM (inferred) + 2 TB, **split across two machines**. Still no single machine can hold a 30B MoE (~60 GB) for overnight weight editing (M10), and gradient training is still out.
- **Cost:** $5,398 (2 × $2,699): **$2,398 over the cap**, $1,398 more than the AMD Halo list price and $1,552 short of a DGX Spark.
- **Verdict:** two WiCis give two GPUs for two jobs, not one bigger GPU. They don't fix the core gaps (memory for overnight edits, training). Not recommended.

## Combo: AMD Halo + one WiCi One 5060 Ti (owner question, 2026-11-27)
**Does the WiCi extend the Halo's 128 GB? No.** Memory doesn't merge across boxes; the two can only split the work.
1. **No shared memory over a network.** The Halo's 128 GB is one pool on one bus (~215–256 GB/s). The WiCi's 16 GB sits behind Wi-Fi 7 (~1.5 ms round trip, ≤ ~1.4 GB/s)
   or 2.5GbE (~0.3 GB/s), 150–1,000× slower, so nothing treats it as more unified memory.
2. **WiCi's SSD offload is internal:** InferSSD streams the WiCi's own SSD into the WiCi's own GPU (R14). A 4 TB NVMe *in the Halo* (~$650) is faster and cheaper.
3. **Driver mode (Remote CUDA, Preview):** the Halo could see the WiCi as a remote GPU and llama.cpp could put a few layers there. +16 GB (~12%), but every token pays network
   round trips (33–72% of native speed for LLMs in WiCi's own paper, R15). Likely **slower** than staying on the Halo.
4. **Overnight weight editing (M10) needs the weights in one machine's RAM** (the Halo's), so the WiCi adds nothing there.
5. **What works: split the jobs.** Halo = brain (daily driver, giant reviewer, nightly edits, training fallback). WiCi = helper (voice, image/video, small fast models,
   **wireless GPU for laptop games/apps**). That frees Halo memory for the big model. Optional: the WiCi as a colibri cluster expert worker, if WiCi allows our software (untested).
6. **Cost:** $3,999.99 + $2,699 = **$6,699**, about $3,700 over the cap and **$251 short of a DGX Spark**. If the goal is *more memory*, **2× 128 GB Strix Halo**
   (e.g. 2 × ACEMAGIC $2,999 = $5,998 + SSDs) pooled with colibri cluster or llama.cpp RPC over a wired link gives **256 GB** on one software stack.
7. **Verdict:** buy the Halo (or ACEMAGIC) alone + a 4 TB NVMe. Add the WiCi later only if the wireless GPU becomes a goal (D-015).

## Combo: laptop + WiCi One + ACEMAGIC 128 GB (owner question, 2026-11-28)
- **The WiCi doesn't add memory to the laptop.** Driver mode lends the laptop a *remote GPU* (RTX 5060 Ti 16 GB) over Wi-Fi; the laptop's 32 GB RAM is unchanged.
  LLMs over driver mode ran at 33–72% of native speed in WiCi's paper (R15). API mode serves models on the WiCi itself, and only tokens cross the Wi-Fi.
- **Laptop agents can already use the ACEMAGIC the same way:** call its vLLM/colibri/InferSSD endpoints over the LAN or Tailscale. That's API-style access to **128 GB**, versus 16 GB + SSD on the WiCi.
- **What WiCi uniquely adds:** a wireless GPU that laptop *apps and games* see as local (driver mode), and a second inference/media node with 16 GB VRAM.
- **Cost:** $3,299 + $2,699 = **$5,998**. That's the same as **two 128 GB ACEMAGICs** (2 × $2,999 = $5,998; 256 GB, clusterable) and $952 short of a DGX Spark.
  A wired CUDA helper (ACEMAGIC Intel + RTX 5060, $1,399, M12) costs $1,300 less.
- **Verdict:** add WiCi only if a wireless GPU for laptop apps/games is a goal. For agents and memory, the ACEMAGIC alone already serves the laptop.

## Option F: AMD Ryzen AI Halo Dev Platform (owner shortlist, 2026-11-27)
Same chip and memory as A (Ryzen AI Max+ 395, 128 GB), plus a 2 TB SSD and **AMD's own Linux image with its AI software stack preinstalled**.
That's the strongest answer available to the main A-risk (ROCm correctness on gfx1151), because AMD ships and supports the stack. Cost: **$3,999.99 list**
(~$1,000 over the cap); the Amazon price must be confirmed in the owner's cart (a $3,399.99 figure is unverified). Payment: 12 mo 0% ≈ $333/mo; 24 mo @15% ≈ $194/mo.
Versus A ($2,999 + ~$650 SSD ≈ $3,650): F costs ~$350 more at list, and less if the $3,399.99 price is real.

## Option G: Minisforum MS-S1 MAX 64 GB (Micro Center, owner find 2026-11-28)
| Need | 64 GB MS-S1 MAX | 128 GB box (ACEMAGIC $2,999) |
|---|---|---|
| Overnight weight edit on a 30B MoE (~60 GB bf16 in RAM, M10/E10) | ✘ no headroom | ✔ |
| Daily-driver model in memory (~94 GB) | ✘ | ✔ |
| 6–8 agents on vLLM + memory services (~40–60 GB by day, M11) | tight, nothing left for night jobs | ✔ |
| Giant-model expert cache | ~40 GB | ~100 GB |
| Networking | **2 × 10GbE** (better) | check |
| Price | ~$2,599–2,999 | $2,999 (+ SSD) |
**Verdict:** half the memory for about the same price, and the RAM is soldered, so it can never grow. **Not a fit (D-020).** Its dual 10GbE and USB4 v2 are nice, and Micro Center is a good
store if it stocks a **128 GB** unit (AMD Halo $3,999.99, or a 128 GB MS-S1 MAX; Newegg had that at $3,959).

## Option H: ACEMAGIC F9A, Ryzen AI Max+ PRO 495, 192 GB ($6,499)
| | M1A PRO+ 395, 128 GB ($3,299, 2 TB) | F9A PRO 495, 192 GB ($6,499, 2 TB) |
|---|---|---|
| Memory | 128 GB | **192 GB (+50%)** |
| Memory bandwidth (the speed limit for LLMs) | ~256 GB/s | **up to 256 GB/s (vendor); 8533 vs 8000 MT/s ≈ +6–7% at most** |
| GPU | 40 CU | 40 CU (8065S, up to 3.0 GHz) |
| SSD slots | **3** | 2 |
| Extras | — | OCuLink (external GPU possible), USB4 40 Gbps |
| Availability | pre-order ~Dec 10 | pre-order mid-December, overseas warehouse |
**Gains: capacity, not speed.** Tokens/s stay about the same. 192 GB lets you run the ~94 GB daily driver **and** a 30B weight edit at the same time; keep bigger models fully
**resident** (e.g. ~130 GB Qwen3-235B-class 4-bit), which avoids SSD streaming and its wear (R27); give giant models a ~150 GB expert cache; and fit more agent KV cache.
**Cost:** +$3,200, about 2× the price, and $3,499 over the cap. For about the same money, **2× M1A 128 GB ($5,998)** gives 256 GB plus **double the compute and bandwidth** (better for 6+ agents),
but split across two boxes. A **DGX Spark ($6,950)** gives CUDA. **Verdict:** not worth it for this plan's budget (D-021). Reconsider only if one huge model must stay resident in a single box.

## Option G2: Minisforum MS-S1 MAX 128 GB, 2 TB (Amazon, $3,959; owner question 2026-11-28)
Same chip and memory as the ACEMAGIC M1A PRO+ (395, 128 GB, ~256 GB/s), so **models run at the same speed**. What the extra $660 buys:
**2 × 10GbE** (vs 2 × 2.5GbE) for the NAS and phase-3 clustering, **USB4 v2 80 Gbps** (faster box-to-box link), an **internal PCIe slot** (10/25GbE NIC or a small card), well-reviewed cooling, Amazon returns.
It has 2 M.2 slots vs 3. Against the F9A 192 GB: 64 GB less, **$2,540 cheaper**, the same speed. **Verdict:** a better-built twin of the ACEMAGIC, $959 over the cap.
Worth it only if 10GbE matters now or the owner prefers Amazon/Minisforum support over ACEMAGIC (R25); an M.2 10GbE adapter in the ACEMAGIC (~$50–100) closes most of the network gap (D-022).

## Recommendation (within the $3k main-purchase rule)
**A: ACEMAGIC M1A PRO+ (Ryzen AI Max+ 395, 128 GB, no SSD) at $2,999** (live store price, in stock, 2026-11-27), plus your own NVMe.
It's the only 128 GB box found under the cap. Runner-up if it sells out: ONEXStation 128 GB/1 TB at $3,199 ($199 over).
(The earlier "$2,999 ONEXStation" was a stale April launch price; corrected via live store data.)
- It's the **only option under $3k that can hold a 30B-class MoE for local training**, and the only one that runs the 94 GB daily driver resident.
  It also doesn't depend on the desktop, which is currently down.
- **Buy it with a ≥30-day return window, and run E5 immediately.** E5 is a bf16 LoRA step on Qwen3-30B-A3B or Qwen3.6-35B-A3B using AMD's gfx1151 wheels,
  checked against CPU results. If MoE training can't be made to work, return it and switch to **B** (CUDA reliability, smaller trainable models).
- Pay over time: 12-month 0% promo (store card or an Affirm 0% offer) ≈ $250/mo. Avoid deferred-interest traps; 24-month Affirm ≈ $145/mo at 15% APR.
- Later add-ons (outside the $3k): 4 TB NVMe (~$650) for giant models, and the desktop with any GPU as a CUDA side node.

## When B wins instead
- E5 fails on Strix Halo, **or**
- the owner decides the retrained model can be gpt-oss-20b-class, and CUDA reliability matters more than model size.
