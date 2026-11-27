# M09: What WiCi's tiered memory means for our hardware choice

Sources: R08, R09, R14, R15, R11, R13. Status: analysis. Numbers marked *estimate* are ours, not measured.

## 1. "750B over Wi-Fi" means the weights never cross the Wi-Fi
WiCi has two separate data paths (R15):

| | **API / SDK path** (what runs the giant MoE) | **Driver path** (the paper's technology) |
|---|---|---|
| Where weights live | On the **box**: SSD → RAM → VRAM (SSD Llama / InferSSD, R14) | Start on the client; cached on the box's disk by tensor hash after the first send |
| What crosses Wi-Fi | Prompts and tokens only | CUDA driver calls and buffers; batched and replayed to cut round trips |
| SSD expert streaming | **Yes** | **No**: the model must fit in VRAM |
| Measured efficiency | InferSSD vendor numbers (R04) | 33–72% of native GPU speed for LLMs on Wi-Fi 6 (R15) |

So in the NetworkChuck demo of a ~750B DeepSeek model, Wi-Fi is not the bottleneck. **Cache hits on the box are.** Wi-Fi 7's ~11.5 Gbps PHY (~1.4 GB/s)
would be far too slow to stream experts (a local NVMe gives 7–14 GB/s), which is exactly why the 4 TB SSD is inside the box.

## 2. Speed is set by how many expert bytes are already in VRAM/RAM (estimate)
- DeepSeek-V4.1-Flash: 763B total, 8–16B active, ~508 GB at Q8 (≈0.67 bytes/param). Routed experts read per token ≈ **4–9 GB** (*estimate*, after excluding the dense part that stays on the GPU).
- At the vendor's 7.27 tok/s (RTX 5090 rig), that's **~30–65 GB/s** of expert bytes, while a Gen5 SSD delivers ~10–14 GB/s.
  So **roughly 65–80%+ of expert bytes must already be in VRAM or RAM** (*estimate*). Prefetch also overlaps the misses (R14).
- The vendor's 5060 Ti rig had **16 GB VRAM + only 8 GB RAM**: small caches and a lower hit rate, consistent with **2.55 tok/s**.
- WiCi agrees in its own docs: "cache hit rate, and restore latency determine whether a specific model is interactive."

## 3. Cache size per option (the number that matters)
| Machine | GPU tier | RAM cache | SSD | Expert-cache total | Notes |
|---|---|---|---|---|---|
| WiCi One base (5060 Ti) | 16 GB | **unpublished** (the vendor's 5060 Ti test rig had 8 GB) | 4 TB | ~16–24+ GB | API path runs InferSSD on the box |
| WiCi One 5090 ($9,999) | 32 GB | unpublished (test rig: 32 GB) | 4 TB Gen5 | ~32–64 GB | Capture shows 22.8/31.8 GB VRAM resident |
| DGX Spark | ← one unified pool → | | 4 TB Gen5 | **~100+ GB** | Measured 7.26 tok/s decode, 127.5 prefill (vendor) |
| **Strix Halo 128 GB, ROCm** | ← one unified pool (tier = envelope) → | | add 4 TB Gen4 | **~100+ GB** | Same code path as the Spark; **unverified on gfx1151** |
| Strix Halo 128 GB, Vulkan | none (GPU lane for prompts only) | ~100 GB, CPU decode | | ~100 GB | Fallback if ROCm fails; decode speed set by the CPU |
| RTX 3060 desktop (down) | 12 GB? | unknown | new NVMe | small | Test node later |
| Laptop (4070 8 GB, 32 GB) | 8 GB | ~20 GB usable | ~200 GB free | ~28 GB | Small models only |

**Takeaway:** for giant-MoE streaming the decisive spec is **total fast memory for the expert cache**. A 128 GB unified box has 3–6× more than a
WiCi One base, and it's the same class of machine as the DGX Spark that produced the vendor's best result. This **strengthens the Strix Halo pick**,
*provided* InferSSD's ROCm tier works on gfx1151 (E8, alongside the E5 training test, inside the return window).

## 4. What to borrow from WiCi
| WiCi feature | Use it? | How |
|---|---|---|
| InferSSD / SSD Llama tiering | **Yes** | Free, Apache-2.0 (R08, R14) |
| Multitask Scheduler (park/restore whole models between VRAM, RAM and SSD while endpoints stay up) | **Yes, as a design idea** | Jarvis runs several models (specialist, critic, gate, embeddings, voice). Build a small model-swap/residency manager in front of colibri and InferSSD (M06 "jobs" tool). On unified memory a "park" is cheap because it's the same RAM |
| Driver path (CUDA remoting over Wi-Fi) | No | Our box is wired and runs its own models. It only matters if a laptop app must see the GPU as local |
| Anthropic-compatible gateway | Already covered | colibri serves `/v1/messages` (R07) |
| Coding-agent integration | Not yet | WiCi says the guide is "in development" |

## 5. Verdict on WiCi One hardware (D-011)
WiCi's **architecture is sound and well documented**, and its open engine is the core of our critic path. But for *this* project the WiCi One base gives a
**small expert cache (16 GB VRAM + unpublished RAM)**, no local training capacity, a gated SDK, a coding-agent path still "in development", and only vendor-run benchmarks.
**Deferred.** Revisit if WiCi publishes the system-RAM spec, independent benchmarks, refund terms and a coding-agent endpoint.
