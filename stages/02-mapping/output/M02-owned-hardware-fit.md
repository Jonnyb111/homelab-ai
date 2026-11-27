# M02: What the owned PCs can do right now

Sources: `_config/owner-profile.md`, R01, R03, R04, R06. Status: **estimates until measured in 06-benchmark**.

## Laptop (i9-13900HX · 32 GB · RTX 4070 Laptop 8 GB · ~200 GB free)
| Use | Fit | Notes |
|---|---|---|
| Qwen3.6-35B-A3B via colibri (CUDA) | **Good** | Needs 10/20 GB RAM. The closest data point is an RTX 3070 8 GB at 25–30 tok/s (R01) |
| Same model via InferSSD (Windows prebuilt, CUDA) | Good | 22 GB GGUF (R04) |
| Qwen3.8-Flash-Next / giant models | Poor | Only ~200 GB free disk; 32 GB RAM; laptop thermals for long runs |
| **Role** | **Client + dev box + "drafter" prototype** | Points Claude Code / OpenCode / the agent at the LAN node; not a 24/7 server |

## Desktop (RTX 3060, other specs unknown)
This is the **free "DIY WiCi One"**: install Linux and a fast NVMe, run InferSSD and colibri, and serve on the LAN.

| Use | Fit | Notes |
|---|---|---|
| Qwen3.6-35B-A3B | Good | Partly in VRAM (12 GB if that variant), rest in RAM |
| Qwen3.8-Flash-Next 3-bit | **Good if ≥64 GB RAM** | R03: a 12 GB GPU + 64 GB RAM gave **50–62 tok/s** with expert offloading. With less RAM it streams from SSD and runs slower |
| DeepSeek-V4.1-Flash 763B as **critic** (InferSSD) | **Test it** | Vendor: RTX 5060 Ti 16 GB (8 GB RAM) at 75 prefill / 2.55 decode. A 3060 has less VRAM and bandwidth (360 vs 448 GB/s), so expect lower. Rough critic latency at ~50/~2 tok/s: 4k-token draft ≈ 80 s + 150-token verdict ≈ 75 s, **about 2.5 min per review**: usable when gated |
| colibri GLM-5.2 744B | Works, slow | i9-14900K + 3090 measured 0.71 tok/s (R01) |
| **Role** | **Critic / giant-model node, phase 0** | Costs one SSD |

## Upgrade ladder for the desktop (each step is optional)
| Step | Cost (R06) | Gets you |
|---|---|---|
| 0. New NVMe, Gen4 4 TB (SN850X class; avoid QLC/DRAM-less) | ~$650 | Room for DeepSeek V4.1 (233–508 GB) + Qwen3.8 + GLM-5.2 |
| 1. RAM → 64 GB | DDR4 ~$225–500 · DDR5 ~$1,050–1,400 | Qwen3.8-Flash-Next at 50–62 tok/s (R03); larger expert cache |
| 2. GPU → RTX 5060 Ti 16 GB | ~$770–800 | ≈ WiCi One base ($1,999) inference, for ~$1,200 less |
| 3. GPU → RTX 5090 32 GB | ~$5,600–6,900 (+PSU ≥1000 W, Gen5 NVMe) | ≈ DGX Spark on the giant-model critic (vendor: 7.27 vs 7.26 decode, 164.5 vs 127.5 prefill) |

## Distributed critic loop on owned hardware (M04, using what you already own)
```
Laptop (Wi-Fi)                         Desktop node (wired LAN)
 agent + drafter: Qwen3.6-35B ──HTTP──► critic: InferSSD DeepSeek-V4.1-Flash
 Claude Code / OpenCode client          gate:   colibri System One
                                        log:    corrections → DPO dataset
```
Cost: ~$650. This proves or kills the whole idea before buying a 128 GB box.
