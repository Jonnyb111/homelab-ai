# R01: colibri (Jonnyb111/colibri, fork of JustVugg/colibri)
Researched: 2026-11-26 · Status: current · Provenance: direct (repo README + docs/benchmarks.md, upstream commit 0a5504a, 2026-10-31)

## What it is
- A pure-C engine for MoE models. The dense part stays in RAM; routed experts stream from NVMe through a learned cache.
  It runs on CPU, with Vulkan (any GPU, incl. iGPU), CUDA, Metal, and an x86-64/aarch64 Makefile.
- Minimum to run: 8 GB RAM and 22 GB of disk for the smallest model. Setup is `./start-here.sh` (recommends a model per machine).
- Extras: OpenAI + Anthropic-compatible API (`coli serve`), MCP server, **System One** decision endpoint
  (`/v1/systemone`, calibrated yes/no), **cluster mode** (experts spread over machines via TCP; doc written for Macs),
  multi-disk mirrors (`COLI_MODEL_MIRROR`, +37.5% measured with 2 drives, issue #1249).

## Models (selection) and measured speeds (community / author)
| Model | Download | RAM min/good | Measured |
|---|---|---|---|
| Qwen3.6-35B-A3B | 23 GB | 10/20 GB | 104.8 tok/s CUDA (RTX PRO 4000 24 GB); 25–30 tok/s RTX 3070 8 GB w/ DeltaNet on GPU |
| Qwen3.8-Flash-Next (125B+51B) | 186 GB (IQ2_XS GGUF 68 GB) | 24/32 GB | 50.6 tok/s Vulkan, RTX PRO 4000 24 GB + 62 GB RAM |
| DeepSeek V4 Flash 284B | 167 GB | 16/32 GB | 0.93–1.24 tok/s CPU desktops |
| GLM-5.2 744B | 429 GB | 16/24 GB | **1.83 tok/s Ryzen AI Max+ 395 128 GB**; **3.33 tok/s DGX Spark (GB10)**; 0.71 i9-14900K + RTX 3090; 9.0–9.2 on 6× RTX 5090 |
| Kimi K3 2.8T | 1.56 TB | 32/64 GB | ~9.4 s/token |

## Hardware lessons from its benchmark table
- The disk sets the speed for large models: a QLC Gen3 drive gave 0.10 tok/s vs 0.28 on a Gen5 drive on the same PC.
- A 24 GB RTX 3090 tier added only +0–6% for GLM-5.2 (CPU AVX-512 can match a 5090 on expert math).
- Sources: [README](https://github.com/Jonnyb111/colibri), [benchmarks.md](https://github.com/JustVugg/colibri/blob/main/docs/benchmarks.md)
