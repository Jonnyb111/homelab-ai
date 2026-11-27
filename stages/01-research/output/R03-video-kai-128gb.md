# R03: Kai video, "Every Ways to Get 128GB VRAM for Local AI at Full Context" (Oct 2026)
Researched: 2026-11-26 · Status: current · Provenance: second-hand (companion site built from the video description; YouTube blocked)

Video: https://www.youtube.com/watch?v=NA9D49kQFuU

**Provenance:** YouTube was unreachable from the research environment, so these figures come
second-hand from [Tradunsky/local-ai-advisor](https://github.com/Tradunsky/local-ai-advisor), a site built
from the video's description (prices checked Sep 22–Oct 10, 2026; rows marked *est* are that
site author's estimates). Watch the video to confirm the numbers before relying on them.

## Test model: Qwen3.8-Flash-Next (MoE)
- GGUFs by Unsloth: UD-Q3_K_XL (3-bit, 90 GB), **UD-IQ4_XS (4-bit, 94 GB)**, UD-Q4_K_XL (4-bit, 111 GB),
  [unsloth/Qwen3.8-Flash-Next-GGUF](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF) ·
  MLX: [mlx-community/Qwen3.8-Flash-Next-4bit](https://huggingface.co/mlx-community/Qwen3.8-Flash-Next-4bit)
- **colibri supports this model too** (`--model qwen38-flash-next`), and also reads these GGUFs directly.
  colibri measured IQ2_XS (68 GB) at **50.6 tok/s** on a 24 GB GPU + 62 GB RAM.
- Main point of the video: 128 GB mostly buys **4-bit quality** at full context, not a big speed jump over cheaper offload setups.

## Options compared

| Option | Price | Quant | Generation tok/s | Notes |
|---|---|---|---|---|
| Existing PC w/ 12 GB GPU + add 64 GB DDR5 | **~$930** (RAM only); ~$2,400 from scratch *est* | 3-bit | **50–62** (21–33 at 4-bit) | Uses [Strata](https://github.com/Niko1221/Strata) expert offloading |
| **Strix Halo 128 GB mini PC** | **$3,099** | 4-bit | **47–54** | Use **Linux**: Windows caps GPU memory at 96 GB. Raise the GPU memory limit ([AMD Strix Halo guide](https://rocm.docs.amd.com/en/latest/how-to/system-optimization/strixhalo.html)). Tuned engines (Gufo/Strata/Halogen) cut a 160k-token prompt from **23 min to 2 min** vs baseline |
| Mac Studio M5 Max 128 GB | $5,099 | 4-bit MLX | 40 prose / 75 code | 614 GB/s; GPU capped ~96 GB until `sysctl iogpu.wired_limit_mb` |
| NVIDIA DGX Spark | $6,950 | 4-bit | 41 | Strongest prompt processing (prefill) for coding agents; ~122 GB usable, part of the 111 GB file offloaded to SSD |
| Surface Laptop Ultra 128 GB (RTX Spark) | $5,899.99 | 4-bit | n/a | Windows GPU memory cap |
| 4× 32 GB GPUs (B70 / R9700 / V620 / MI50) | ~$6,200 *est* | 4-bit | n/a | Real VRAM; power, noise and driver work |
| Rent RTX PRO 6000 (96 GB) on RunPod | ~$2.49/hr | 4-bit | — | Buying pays off quickly if used daily |

## Implications flagged at research time (mapped in M02, M03, M05)
1. **Confirms Strix Halo 128 GB is the value pick for "128 GB at full context"**: about the same speed as the DGX Spark
   (47–54 vs 41 tok/s) at less than half the price. The Spark only wins on prefill (long-prompt processing) and CUDA.
2. **Run Linux, not Windows**, on a Strix Halo box. This affects the AMD Halo Dev Platform choice (buy the Linux SKU)
   and the GTR9 Pro (it ships with Windows, so reinstall).
3. **Engine choice matters as much as hardware** for long prompts (23 → 2 min). Budget time to benchmark
   llama.cpp vs tuned engines vs colibri on day one.
4. **New ultra-cheap entry**: if you already own a PC with a ≥12 GB NVIDIA GPU, adding RAM (~$930 for 64 GB)
   gets ~50–60 tok/s at 3-bit on the same model. That's the cheapest way to validate the whole plan.
5. **Qwen3.8-Flash-Next becomes the lead daily-driver candidate**: tested in the video, supported by colibri, and fits at 4-bit in 128 GB.
