# R04: WiCi One (hardware) + InferSSD (engine)
Researched: 2026-11-27 · Status: current · Provenance: direct (InferSSD repo, commit 73c6e75) + press; benchmarks are vendor-run

Researched 2026-11-27. wici.ai itself was unreachable from the research environment. Facts below come from
the InferSSD GitHub repo (read directly) and press coverage. **All InferSSD benchmark numbers are
vendor-run**; no independent retail-unit review exists yet.

## What WiCi is: two separate things

### 1. WiCi One: hardware (a wireless eGPU box)
- A GPU, RAM and an SSD in a box. Laptops and phones use it over **Wi-Fi 7** as if it were a local GPU (driver mode), via an SDK, or
  through an **OpenAI-compatible / Ollama-compatible** endpoint (`http://wici-one.local/v1/...`).
- **Base: RTX 5060 Ti 16 GB + 4 TB SSD**, **$1,999 preorder** ($2,599 later), shipping "Q4 2026".
- **High-end: RTX 5090 32 GB, Core Ultra 7 255H, 4 TB Gen5**, reported at **$9,999**, no ship date.
- Vendor claims: DeepSeek V4.1 Flash at 8–20 tok/s, Kimi K3 at 2.5–5 tok/s. NetworkChuck's live demo was roughly 8 tok/s.
- Sources: [Engadget](https://www.engadget.com/2269877/this-external-gpu-uses-wi-fi-to-transform-any-device-into-a-gaming-rig/) ·
  [wccftech](https://wccftech.com/wici-one-turns-rtx-5090-into-wireless-gpu-shared-over-wi-fi-7-for-local-ai-gaming/) ·
  [noted.lol (homelab angle)](https://noted.lol/wici-one-wireless-gpu-homelab/) ·
  [PopularAI: "why we'd wait before spending $2,599"](https://www.popularai.org/p/wici-one-wireless-gpu-local-ai-review) ·
  [NetworkChuck test writeup](https://www.ai.joaoqueiros.com/blog/wici-one-networkchuck-wireless-gpu-inferssd-deepseek-local-ai) ·
  [5090 at 7.27 tok/s vs DGX Spark](https://voltgridnews.com/story/wici-one-gpu-maker-s-rtx-5090-pc-hits-7-27-tok-s-level-with-dgx-spark)

### 2. InferSSD: free open-source engine (the valuable part)
- [github.com/wici-ai/inferssd](https://github.com/wici-ai/inferssd), **Apache-2.0**, built on llama.cpp. Runs **standard GGUF** files
  and streams MoE experts from the SSD. This is **the same core idea as colibri**, with a different implementation.
- Has a web UI and an OpenAI-compatible API (`inferssd serve`, port 8080, **no auth**, so keep it on the LAN).
- Models: DeepSeek-V4.1-Flash (763B), Muse-Spark-Open (816B), **Qwen3.8 Flash Next** (177B, A3B), Qwen3.6-35B-A3B, Gemma4 E4B.
- Platforms: macOS (Metal), Windows (CUDA), Linux (CUDA, **ROCm**; Vulkan "in progress"). The AMD ROCm expert tier landed recently (PR #297).
  **No Strix Halo results are published yet.**
- Design: io_uring read ring, a RAM expert cache, a CUDA/ROCm VRAM tier, a "GPU lane" that batches a prompt's heavy experts
  on unified-memory GPUs, and a learned cost model for placement and prefetch ([architecture](https://github.com/wici-ai/inferssd/blob/main/docs/architecture.md)).

## InferSSD vs colibri (vendor benchmark, 4K prompt, 256 output tokens, tok/s)

DeepSeek-V4.1-Flash Q8_0 (508 GB):

| Machine | Prefill: colibri | Prefill: InferSSD | Decode: colibri | Decode: InferSSD |
|---|---:|---:|---:|---:|
| RTX 5090 desktop | 39.2 | **164.5** | 1.88 | **7.27** |
| **DGX Spark** | 0.83 | **127.5** | 0.36 | **7.26** |
| RTX 5060 Ti desktop | 7.0 | **75.1** | 0.90 | **2.55** |
| MacBook Pro M5 Max 48 GB | 0.71 | **28.8** | 0.44 | **2.87** |

**Caveats:** WiCi ran these tests. On the Mac, colibri ran CPU-only with 8 cached experts per layer, which handicaps it.
colibri's own docs show much better results on tuned setups. Neither engine has published Strix Halo numbers for this
model. Treat this as "InferSSD is probably much faster at **prefill**", and verify on our own box.

How this maps onto the project: see `stages/02-mapping/output/M03-wici-variations.md` and `M04-critic-loop-architecture.md`.
