# R16: NetworkChuck's WiCi video, claim by claim, checked against WiCi's code and docs
Researched: 2026-11-27 · Status: current · Provenance: second-hand (auto-generated captions supplied by the owner; numbers may be misheard)
plus direct cross-checks against R14 (InferSSD source) and R15 (dev portal + arXiv paper). **Sponsored by WiCi.** The full transcript is not stored here.

Video: "local AI's biggest problem... they solved it?", https://www.youtube.com/watch?v=cFdoXn6yvE4 (~Oct 30–31, 2026)

## Hardware shown
- "Early engineering model": an **RTX 5090 (32 GB)** plus a mini PC running **OpenWRT** for networking, and a **4 TB SSD** inside.
- Used at once by a Windows laptop (Cyberpunk, Blender) and a Mac (Figma image generation, an AI video app, DaVinci Resolve rendering).
- "Ship in about eight weeks" from the video date, so roughly late Dec 2026. 5090 and 5060 Ti editions were shown (pricing on screen, not in captions).

## Part 1: GPU over Wi-Fi (driver path)
| Claim (timestamp) | Check |
|---|---|
| PCIe ≈ 512 Gb/s, <1 µs; Wi-Fi ≈ 1 Gb/s, ~1.5 ms RTT (3:06–3:21) | Plausible (PCIe 5 x16 ≈ 64 GB/s). The paper also blames **RTT** as the main cost (R15: median call 483× slower before optimizations) |
| A "fake driver" makes the laptop see the 5090 (4:17) | ✔ The paper intercepts the **CUDA user-mode driver API**; the portal lists a CUDA proxy, Vulkan ICD and Windows CUDA/NVENC proxies (R15) |
| Bundle and compress instructions without waiting; send only changed data; send answers before they're asked; return compressed video (4:43–5:07) | ✔ Matches the paper: **function batching**, delta/caching, **trace replay** (predictable call sequences). The video return is how gaming frames are shown |
| Bandwidth needed fell from ~8 Gb/s to **~400 Mb/s**; **92 fps** Cyberpunk/Blender (5:07–5:15) | Demo figure (sponsored); not independently measured |

## Part 2: a ~750B MoE on a 32 GB GPU (API/SDK path, SSD tiering)
| Claim (timestamp) | Check |
|---|---|
| Bandwidths: 5090 VRAM ~1.8 TB/s, DDR5 ~90 GB/s, SSD ~14 GB/s (9:29–9:48) | Reasonable spec-sheet numbers |
| Dense-model math: 508 GB per token at 1.8 TB/s → ~3.5 tok/s (10:19–10:40) | ✔ Arithmetic is right (1,800 / 508 ≈ 3.5) |
| DeepSeek V4.1 Flash: **384 experts per layer, top-6 routed; 15,360 experts total** (12:24–16:11) | Consistent: 15,360 / 384 = **40 MoE layers** |
| ~**15 GB** of weights needed per token (13:01) | Higher than our M09 estimate of 4–9 GB of *routed* experts; likely counts all active weights. **M09 range widened to 4–15 GB** |
| Small 4 KB random reads drop the SSD to ~1–5 (units unclear) instead of 14 GB/s (11:35–11:49) | Real effect: small random I/O is far slower than sequential |
| WiCi fix 1: **rewrite model files so every expert is the same size, aligned chunks** (14:02) | ✔ InferSSD **expert packs: expert slices grouped by layer and expert with 4 KiB alignment** (R08/R14) |
| WiCi fix 2: **read 64 chunks at a time** → ~1 → **~11.5 GB/s** (14:17–14:32) | ✔ io_uring read ring plus `prefetch.depth` = **64** predicted experts (R14). The 11.5 GB/s is on the box's Gen5 SSD |
| WiCi fix 3: **keep popular experts in VRAM/RAM**, so only **~1 GB/token** comes from the SSD (14:41–14:55) | ✔ VRAM tier + RAM cache (R14). If ~15 GB is needed and ~1 GB is read from SSD, that's **~93% served from VRAM/RAM**, consistent with M09's "≥65–80%" floor |
| WiCi fix 4: **split the math**: weights from SSD/RAM run on the CPU; weights in VRAM run on the GPU (15:02; the captions garble one "VRAM" as "RAM") | ✔ Exactly R14: tier hits run on the GPU, the rest on the CPU from the RAM cache |
| Live: **~10–15 tok/s** on the first question, SSD reading **10–11 GB/s**; a second question dropped to **3–4 tok/s**; "61 [%] … from the GPU"; overall "**around eight tokens a second**" (16:39–17:30, 21:26) | Sponsored demo. The variation is the key point (below) |
| "Our expert tier full of coffee experts" (16:46) | The cache had **warmed to the topic**. A new topic means new experts, cache misses and lower speed |

## Part 3: "GPUs don't share" (Multitask Scheduler)
| Claim | Check |
|---|---|
| Any single model can fill all 32 GB of VRAM, so switching apps means evicting and reloading (18:47–19:03) | True for a single-GPU box |
| The scheduler **parks** the idle model's copy (on SSD per the video; "RAM / SSD" per the portal) and restores it on demand (19:06–19:32) | ✔ Matches the portal's Multitask Scheduler: processes stay alive while residency moves (R15) |
| Measured switch: chat → image **18 s → 8.6 s**; image → chat **17 s → ~4 s** (20:47–20:54) | Sponsored demo; first concrete number for the scheduler |

## What the video adds beyond R14/R15
1. **Speed depends on topic locality.** The same box went from ~15 to 3–4 tok/s when the question changed, because the hot-expert cache had to re-warm.
   A bigger cache (more VRAM/RAM for experts) softens this.
2. **SSD layout matters as much as SSD speed:** aligned expert packs plus deep queues took reads from ~1 to ~11.5 GB/s on a Gen5 drive.
3. **Parking models cut app-switch time by ~2–4×** on a 32 GB GPU.
