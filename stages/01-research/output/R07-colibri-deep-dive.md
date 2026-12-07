# R07: colibri deep dive (fork status, APIs, telemetry, limits)
Researched: 2026-11-27 · Status: current · Provenance: direct (git fetch of JustVugg/colibri main @ e479104, 2026-11-22; docs read in-repo). The GitHub API is blocked from the research environment, so issues/PRs are cited only where the docs reference them.

## Fork vs upstream
| | Commit | Date |
|---|---|---|
| Jonnyb111/colibri (fork) | `0a5504a` | 2026-10-31 |
| JustVugg/colibri (upstream) | `e479104` (v2.2.0 released 2026-11-21) | 2026-11-22 |

**The fork is 984 commits behind upstream.** Sync it before any benchmarking.

**Update 2026-12-06 (git ls-remote + shallow clone):** the fork was synced to `e479104` (v2.2.0), but upstream has moved on: **v2.3.0 (2026-12-02)**, HEAD `2a89b1d` (2026-12-03), **720 commits** past the fork. v2.3.0 is mostly CUDA/Vulkan fixes, incl. a **Vulkan hybrid-decode bug that silently dropped CPU-computed experts** (broken answers) and KV/expert-tier planning fixes. Sync again before E8.
- **Qwen4-35B-A3B: in progress, not merged (corrected same day after the owner flagged it).** Qwen4-35B-A3B is built on the same `qwen4exp` architecture colibri's Flash-Next engine already runs, at smaller widths. Open upstream PRs from 2026-12-05 add the missing pieces: **#3270** Qwen4 GGUF tokenizer rule ("checked on the real Qwen4-35B-A3B tokenizer", 81,012 tokens equal to HF), **#3269** the `indexed_attention` layer kind newer exports use, **#3263** the Qwen4 DFlash drafter. As of main `2a89b1d` (2026-12-03) none is merged and no release carries them. Several are ported from **basalt** (below). Upstream README lists e.g. `qwen38-flash-next-iq3` (88 GB, 33.0–33.4 tok/s Vulkan half on a 24 GB card), `glm-5.3` (419 GB), `mimo-v2.6-pro` (564 GB), `qwen3-coder` (17.7 GB).
- docs/benchmarks.md now **requires a correctness line next to every GPU-backend number** because of #1502 (gfx1151 HIP: perplexity 727 vs 7.0 at identical tok/s).

## v2.2.0 highlights (CHANGELOG)
- `coli setup` now picks the model that **runs best**: it measures RAM and GPU bandwidth and disk type, estimates each model's decode speed
  (fitted to 19 measured runs), and defaults to the most capable model at **≥20 tok/s**. Examples: an 8 GB card gets 2-bit Inkling-2-Mini;
  a 24 GB card gets Qwen3.8-Flash-Next UD-IQ3_XXS.
- New model: **Inkling-2-Mini** (26.4B, 3.4B active, Apache-2.0). 40.9–46.5 tok/s with the CUDA chain on an RTX PRO 4000; 8.0 tok/s on an i5-13500 CPU.
- The Windows CUDA package now carries every CUDA engine. OLMoE, Laya and GLiNER2.5-Decide build with CUDA on Linux too.
- Hardening: the cluster coordinator can require a shared secret; DNS-rebinding guard behind the UI proxy; chat UI escaping.

## APIs and integration points (docs/api.md, docs/MCP_SERVER.md)
- **OpenAI-compatible** `/v1/chat/completions` and **Anthropic Messages** `/v1/messages`.
  Claude Code and the Anthropic SDKs work against it via `ANTHROPIC_BASE_URL=http://host:8000`.
- **Tool calling** (OpenAI `tools` and Anthropic `tool_use`): GLM-5.2, GLM-5.3-Flash, DeepSeek V4, Kimi K3, MiMo-V2.6, **Qwen3.6, Qwen3.8-Flash-Next**.
  Not supported on Inkling or OLMoE. `COLI_TOOL_SALVAGE=1` recovers malformed GLM int4 tool calls.
- **Concurrency:** one generation at a time. Further requests wait in a FIFO queue (`--max-queue 8`, `--queue-timeout 300`) and get HTTP 429 when it's full.
- **Auth:** binds to localhost by default; set `COLI_API_KEY` before exposing it. `COLI_ALLOWED_HOSTS` extends the DNS-rebinding allowlist.
- **MCP server (`coli mcp`):** standard-library stdio server whose tools *manage* colibri (detect hardware, recommend, install,
  start/stop/status). **It is not an inference tool.** Inference goes through the HTTP API.
- **System One** (`POST /v1/systemone`): typed closed questions answered with a probability per option and a confidence score.
  Native decision models: Laya, GLiNER2.5-Decide, Clef.

## Routing telemetry and cache-aware routing
- `.coli_usage` (via `route_trace.h`) is a sparse text history of **`<layer> <expert> <count>`**, i.e. how often each expert fired on *your* prompts.
  It is written by 7 of 8 MoE engines (GLM-5.2, Kimi K3, Inkling, OLMoE, DeepSeek V4, **Qwen3.8**, GLM-5.3); **Qwen3.6 is the exception**.
  `ROUTE_TRACE=` streams per-token traces. Source: `docs/routing-telemetry.md`.
- `CACHE_ROUTE=1` (opt-in) prefers already-resident experts within a top-M window (after arXiv:2412.00099). It changes routing, so output can differ (`docs/CACHE_ROUTE.md`).
- Research colibri credits: REAP and EASY-EP (domain-specific expert importance), ReMoE (cache-locality-aware **router fine-tuning**), SERE, MC-SMoE.

## Limits relevant to this project
- **No training, LoRA or adapter loading.** The "lora" strings in the code are MLA attention dimensions (`kv_lora_rank`). A fine-tuned model must be
  merged, exported to GGUF and imported (`coli import`).
- **AMD caution:** `docs/benchmarks.md` records that on **gfx1151 (Strix Halo)** a HIP build produced **perplexity 727 vs 7.0** on the CPU at
  identical tok/s (issue #1502). GPU-backend results need a correctness check alongside the speed number.
- Measured data points: see R01.

## Related engine: basalt (jesdga95/basalt), checked 2026-12-06
- Separate local engine (OpenAI + Anthropic APIs). **0.7.0 (2026-12-05)** ships a **Qwen4-35B-A3B pack** (NVFP4 experts, int8 dense, n-gram table read from SSD or RAM, vision, MTP + DFlash 2 drafters) and **continuous batching up to 64 slots** ([README](https://github.com/jesdga95/basalt), docs/models/qwen4-35b-a3b.md).
- HF model file [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) (checked 2026-12-07): one `Qwen4-35B-A3B-NVFP4.basalt`, 34.4 GB; card title "Qwen4-35B-A3B for Basalt, on Blackwell". *Author's* speed on an RTX 5090: 312 tok/s decode (no drafter), up to 1,060 with DFlash 2 on structured output; 3,458 tok/s aggregate at 8 requests. NVFP4 experts need Blackwell FP4 hardware.
- **Hardware: NVIDIA Blackwell only** (sm_120 or GB10/DGX Spark, CUDA 13). **Doesn't run on our MS-S1 MAX (AMD gfx1151)**, nor on the laptop's RTX 4070 (Ada) or the RTX 3060 desktop (Ampere). Relevant only as the source of colibri's Qwen4 fixes.

