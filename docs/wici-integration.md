# WiCi (WiCi One + InferSSD) and how it combines with colibri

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

## The "something new": a prefill-optimized giant-model critic

Your goal is **model correction**. A correction loop has an unusual shape: a critic mostly **reads**
(the task + the draft = thousands of tokens of prefill) and **writes very little** (a verdict or a short fix).
Prefill is exactly where InferSSD claims its biggest gains. So the two engines plus the fast resident model can combine like this:

```
                ┌──────────────────────────── 128 GB box (always on, wired LAN) ─────────────────────────┐
 task ──► Agent │ 1. DRAFT    Qwen3.8-Flash-Next (resident in RAM, ~47–54 tok/s)                          │
                │ 2. GATE     colibri System One (Laya / GLiNER2.5-Decide): "does this need review?" + prob │
                │ 3. CRITIC   InferSSD streaming DeepSeek-V4.1-Flash 763B: reads draft (fast prefill),     │
                │             returns PASS/FAIL + short correction                                         │
                │ 4. LOG      (draft, critique, final) → corrections dataset                               │
                │ 5. LEARN    periodic LoRA/DPO on the drafter (rent a GPU, or local on DGX Spark)          │
                └─────────────────────────────────────────────────────────────────────────────────────────┘
```

**Why it's practical now:** with the vendor's DGX Spark numbers, a 4,000-token draft is read in ~31 s (127.5 tok/s)
and a 150-token verdict takes ~21 s (7.26 tok/s). That's **under a minute per review by a 763B model**. With colibri's
prefill on the same box, a 4k-token prompt would take over an hour. That turns a giant model from an overnight batch tool into a
usable **reviewer**, and the gate (step 2) means only risky outputs pay that minute.

**Over time:** logged corrections train the small drafter, so it needs the critic less often.
That is "model correction" in the full sense: the system teaches itself your business.

**colibri's role:** System One decision gating, cluster mode, routing telemetry/dashboard, models InferSSD doesn't run
(GLM-5.2/5.3, Kimi K3, MiMo), and your fork as the place to build the glue. Both engines expose
OpenAI-compatible APIs, so a small orchestrator script can route between them without modifying either.

**Memory budget on 128 GB:** the drafter (~94 GB at IQ4_XS) plus the critic's expert cache won't both fit comfortably.
Options:
- (a) A smaller drafter: Qwen3.6-35B-A3B (22 GB) or Qwen3.8-Flash-Next UD-IQ2_XS (76 GB).
- (b) Time-share: the critic runs when the drafter is idle.
- (c) Two boxes: drafter on box 1, critic on box 2 (10GbE between them).

## What this does to the hardware decision

| | Strix Halo 128 GB ($3,300–4,200) | DGX Spark 128 GB ($6,950) | WiCi One ($1,999 / $9,999) |
|---|---|---|---|
| InferSSD support | ROCm path exists, **unproven** (no published results); a chance to contribute | **Published numbers** (7.26 decode / 127.5 prefill on a 763B model) | Ships with it |
| colibri support | Measured (GLM-5.2 1.83 tok/s) | Measured (3.33 tok/s) | Not tested |
| Resident 94 GB drafter | Yes | Yes | **No** (16 or 32 GB VRAM) |
| Fine-tuning | Fragile (ROCm) | Turnkey (CUDA) | Limited by VRAM |
| Verdict | Best value; the critic needs testing | **Strongest fit for the critic loop**, at 2× the price | **Don't buy as the main box.** It's a wireless accessory for laptops; a wired server suits a 24/7 agent better |

**Updated recommendation:**
- If the critic loop is the core of "model correction", the DGX Spark's premium now buys more than
  fine-tuning: it's the only 128 GB box where both engines are proven.
- If budget rules, buy Strix Halo, run InferSSD-on-ROCm as the first experiment, and fall back to a
  smaller critic or a rented GPU if it disappoints.
- Use the WiCi software for free on either box. Skip the WiCi One hardware for now (preorder-stage, vendor-only benchmarks,
  small VRAM).

## Experiments to run on day one
1. InferSSD vs colibri vs llama.cpp on the same box, same model (Qwen3.8-Flash-Next, DeepSeek V4.x), 4k prompt: prefill + decode.
2. Critic latency: a 4k-token draft → verdict, end to end.
3. Gate quality: System One's probability vs the critic's verdict on ~200 logged drafts.
4. Upstream the Strix Halo results to both projects (neither has them).
