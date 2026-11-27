# R08: InferSSD deep dive
Researched: 2026-11-27 · Status: current · Provenance: direct (wici-ai/inferssd @ 73c6e75, 2026-11-27: README, CHANGELOG, docs/, engine source)

## Releases
- **0.1.5 (2026-11-18):** CUDA package for Windows; signed Windows packages; **expert VRAM tier on AMD GPUs via ROCm (#297)**;
  more GGUF layouts (unsloth DeepSeek V4.1, NextN blocks, native Q2_0); one-pass prefill with next-layer expert read-ahead;
  KV cache allocated as the context fills; default context 65,536.
- **0.1.4 (2026-11-10):** Qwen3.8 Flash Next (IQ4_XS, SSD expert offload) and Gemma 4 E4B; prebuilt macOS/Windows packages. Linux still builds from source.

## Serving behaviour
- `inferssd serve` exposes the web UI and an OpenAI-compatible API on `127.0.0.1:8080`. `--host 0.0.0.0` opens it to the LAN with **no authentication**.
- **One request at a time:** `serve` passes `-np 1` (one slot), per `docs/server-log.md`.
- **Prefix caches** (`docs/prefix-cache.md`): coding agents start every conversation with a 10k–50k-token system prompt and tool list.
  InferSSD can keep or download that computed prefix, so Claude Code / Codex requests skip it. This matters directly for agent workloads.
- **KV spill to SSD:** `kv.spill_directory` holds long contexts on disk (`docs/configuration.md`).
- **Machine profile:** measures CPU, RAM, GPU and drives once. `inferssd profile --model … --json` prints per-model speed estimates.

## LoRA / fine-tuned weights
- **LoRA adapters are refused with SSD-streamed experts:** `engine/src/ssd/model-adapter.cpp` returns
  "LoRA adapters are not supported with SSD experts".
- Non-streamed models keep llama.cpp's adapter support, and prompt state is isolated per adapter (#394).
- Consequence: a self-trained MoE must be **merged and re-exported as GGUF** before InferSSD can stream it.

## Platform notes
- Linux install needs Git, Python ≥ 3.9, a compiler, **systemd with cgroup v2**, and the CUDA toolkit or ROCm HIP SDK. It builds in ~2–12 min, without sudo.
- There is no published Strix Halo (gfx1151) result. The ROCm tier is new in 0.1.5.
- Architecture decisions are documented as ADRs 0001–0005 (owned runtime, I/O boundaries, resource admission, configuration evidence, one read ring).

## The vendor benchmark rigs (benchmark.md, needed to read the numbers in R04)
| Rig | CPU | System RAM | Model SSD |
|---|---|---|---|
| RTX 5060 Ti 16 GB | Core 3 100U (6C/8T) | **8 GB** | ZHITAI TiPro9000 2 TB, Gen4 ×4 |
| RTX 5090 32 GB | Core Ultra 5 230F (10C) | 32 GB | ZHITAI TiPro9000 2 TB, Gen5 ×4 |
| DGX Spark | GB10 (20C) | 128 GB unified | Samsung 4 TB, Gen5 ×4 |
Linux rates are tester-reported summaries.
