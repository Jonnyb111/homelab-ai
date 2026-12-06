# R35: Qwen4-35B-A3B (the successor to our Qwen3.6-35B-A3B)
Researched: 2026-12-06 · Status: current (model is 3 days old; numbers will move) · Provenance: direct (HF model card + HF blog, vendor) + second-hand (Thomas Wilde blog, Tokios docs, HF finetune listing)

## What it is
- First **open-weight Qwen4**. Released **2026-12-03** (weights on HF; HF blog dated 2026-12-04). The bigger **Qwen4-Max** (2.4T, 71B active) is proprietary ([MarkTechPost](https://www.marktechpost.com/2026/11/16/alibaba-qwen4-max-release/)).
- Model card: "35B with 3B activated, **plus 20B n-gram embedding and 2B MTP**"; 40 layers, 256 routed experts (8 routed + 1 shared active). The HF blog says ~3.8B active / ~56B total; the HF page lists 57B ([model card](https://huggingface.co/Qwen/Qwen4-35B-A3B), [HF blog](https://huggingface.co/blog/qwen4)).
  - The **n-gram embedding** is a 20B lookup table read at layer 2 (bigrams/trigrams), not a weight matrix: cheap to compute, but it costs memory unless offloaded.
- **Context 1,048,576 tokens** natively; image + video input; **Apache-2.0**.

## Repos and sizes (2026-12-04 snapshot)
| Repo | Format | Size |
|---|---|---|
| `Qwen/Qwen4-35B-A3B` | BF16 | **113.6 GB** (Tokios, summed from the HF tree) |
| `Qwen/Qwen4-35B-A3B-FP8` | FP8 (official) | 60.2 GB |
| `ggml-org/Qwen4-35B-A3B-GGUF` | **Q4_K_M / Q8_0** (3-part splits) + `mmproj` + `mtp-*` (BF16/Q8_0/Q4_0) | 36.0 / 59.4 GB per Tokios (Q8_0 + mmproj measured 47 GiB on disk on 2026-12-06, so the Tokios figure looks high). **No Q6_K** in the repo (llama-server file listing on section9, 2026-12-06), though the HF blog lists one |
| `unsloth/Qwen4-35B-A3B-GGUF` | 21 quants; n-gram table as a separate file | varies |
- No official AWQ/GPTQ found. Quant quality (ggml-org KL vs BF16): Q8_0 0.036, Q6_K 0.048, **Q4_K_M 0.125** (Tokios).

## Scores (vendor unless marked)
- Vendor launch charts compare it to **Qwen3.8-27B**, not to Qwen3.6-35B-A3B: ahead on all charted benchmarks, e.g. DeepSWE **61.8 vs 42.2**, NL2Repo 51.7 vs 42.3 ([Neowin](https://www.neowin.net/news/qwen4-35b-a3b-is-here-and-it-can-run-locally-on-your-pc/), [askthisguy](https://www.askthisguy.com/en/blog/qwen-4-vs-qwen-3-8-27b/)). GPQA Diamond 86.9 (card).
- *Independent* (Artificial Analysis, via the card/Tokios): Terminal-Bench 4.1 21.2%, FrontierCode-AA 16.1%, AutomationBench-AA 57.9%.
- **No side-by-side with Qwen3.6-35B-A3B was found.** "Better than ours" is likely (it beats a bigger, newer Qwen3.8-27B) but **unmeasured for our tasks** → our own eval decides (E16).

## Engines
- **llama.cpp:** day-0 support, PR #33626 (merged 2026-12-03); first build **b12969** (Tokios). Our toolbox was b12940 at P7 → needs a newer nightly. n-gram table can live on disk/CPU (`--ple`, or `-ot per_layer_token_embd=CPU`). MTP works: `--spec-type draft-mtp --spec-draft-n-max 3` (≈1.2–1.3× in user reports).
- **vLLM:** day-0 `vllm/vllm-openai:qwen4` image (CUDA); a ROCm image is named only by a third party (Tokios). Parsers: **`--tool-call-parser qwen4 --reasoning-parser qwen4`** (different from Qwen3.6's `qwen3_coder`/`qwen3`). Our kyuz0 gfx1151 image (vLLM 0.33) **is not known to support it yet**.
- Ollama: no library entry yet (2026-12-04). LM Studio: none.
- Thinking control: `reasoning_effort` = xhigh / high (default) / low / off. Reported quirk: llama-server returns HTTP 500 when `off` is sent alone (Tokios, unverified).
- Sampling (card): thinking T 1.0, top_p 0.95, top_k 20; non-thinking T 0.7, top_p 0.8, top_k 20, presence_penalty 1.5.

## On a 128 GB Strix Halo
- **No measured tok/s on Strix Halo yet.** Closest reports: M4 Max 128 GB llama.cpp Q4 ≈ 72 tok/s; Radeon AI PRO R9700 ≈ 120–130 tok/s (user reports, Thomas Wilde). Expect roughly our Qwen3.6 numbers (same 3B-active class) plus the n-gram lookup.
- **BF16 (113.6 GB) doesn't fit** with any KV cache in our ~120 GB GPU pool. **FP8 (60 GB)** fits, but FP8 on RDNA 3.5 (gfx1151, no FP8 hardware) is unverified in vLLM-ROCm. **GGUF Q4_K_M/Q6_K via llama.cpp Vulkan** is the realistic first path.

## Uncensored variants
- The HF finetune list (188 entries on 2026-12-06) already has "Uncensored" / "Heretic" / "abliterated" uploads (e.g. `OpenUncensored/Qwen4-35B-A3B-Uncensored`, `synthetic0x/Qwen4-35B-A3B-Heretic`, `yanauto/Qwen4-35B-A3B-Heretic`). **None checked**; treat as unverified third-party uploads (check publisher history, file hashes, and our eval, as with the llmfan46 pick in B04 P7).

Sources: [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B), [HF blog](https://huggingface.co/blog/qwen4), [Thomas Wilde](https://thomaswildetech.com/blog/2026-12-04/qwen4-35b-a3b-first-numbers/), [Tokios](https://docs.tokios.com/models/qwen4), [Neowin](https://www.neowin.net/news/qwen4-35b-a3b-is-here-and-it-can-run-locally-on-your-pc/), [HF finetunes](https://huggingface.co/models?other=base_model:finetune:Qwen/Qwen4-35B-A3B).
