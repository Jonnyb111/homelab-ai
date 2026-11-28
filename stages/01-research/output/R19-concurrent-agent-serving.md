# R19: Serving 6+ concurrent agents on one box (Strix Halo vs DGX Spark)
Researched: 2026-11-28 · Status: current · Provenance: direct (benchmark write-ups read in full) + second-hand (search summaries); community numbers

## Strix Halo (Ryzen AI Max+ 395, gfx1151)
| Source | Setup | Finding |
|---|---|---|
| [nabe2030/qwen38-evo-x2](https://github.com/nabe2030/qwen38-evo-x2) (read directly) | Qwen3.8-27B (dense), GMKtec EVO-X2 | **llama.cpp Vulkan + MTP wins at c ≤ 4** (16.65 tok/s at c=1, 24.13 aggregate at c=4). **vLLM wins at c ≥ 8** (continuous batching; 57.73 aggregate at c=32, ~2 tok/s per request). Crossover between c=4 and c=8. ⚠ **llama.cpp HIP backend corrupts output with `--parallel > 1`** (verified at c=8/16/32; fix under review, llama.cpp PR #27311). The best-looking HIP number was "throughput of garbage" |
| [soothill.io: SGLang vs vLLM vs llama.cpp](https://www.soothill.io/blog/2026/08/10/sglang-vllm-llamacpp-evox3/) (read directly) | SGLang 0.5.17, vLLM 0.26.0, llama.cpp b10333, ROCm 7.14, EVO-X3 128 GB; incl. **Qwen3-Coder-30B-A3B BF16 (MoE)** | **vLLM fastest** throughput and TTFT at every concurrency; llama.cpp ≈ vLLM at 1 client (81.0 vs 81.9 tok/s on Qwen3-8B) but **vLLM 36.5% ahead at 8 clients**; SGLang 51–69% behind vLLM on the MoE. AMD validates vLLM on gfx1151 in the ROCm 7.14 ecosystem |
| [kyuz0 vLLM toolboxes](https://deepwiki.com/kyuz0/amd-strix-halo-vllm-toolboxes) | context capacity table | gpt-oss-120B fits 128k context at 1/4/8/16 concurrent; Qwen3-Coder-30B (4-bit) 256k at each level |
| Search summary | vLLM, 27B-class | ~221 tok/s aggregate at concurrency 8 reported for a 27B model; prefix caching +64% at c=16 in one test |

## DGX Spark (GB10, CUDA)
| Source | Finding |
|---|---|
| [gpuwerk engine comparison](https://gpuwerk.com/dgx-spark/guides/choosing-inference-engine-llama-cpp-vllm-sglang/) | gpt-oss-120b: ~60.7 tok/s single stream (vLLM); **116–153 tok/s aggregate at 8 concurrent**; Ollama doesn't batch (~42) |
| [luka-loehr/gptoss-spark](https://github.com/luka-loehr/gptoss-spark) | patched vLLM: 68.9 tok/s single, **~300 tok/s at 30 users**, 1.2 s median TTFT |
| [eurokommerz](https://eurokommerz.at/blog/one-dgx-spark-for-a-team/) | rule of thumb: ~10 tok/s per request up to ~16 simultaneous requests |

## Implications
- colibri and InferSSD are **single-request** engines (R07, R08). REQ-05 (6+ agents) needs **vLLM** as the main serving engine, with colibri/InferSSD for giant-model jobs in a separate queue.
- On Strix Halo, **vLLM on ROCm** is the path for 6+ streams. Avoid llama.cpp HIP multi-slot until PR #27311 lands, and verify outputs (a correctness check per E14).
- A 30B-A3B MoE in 4-bit (~18–22 GB) leaves room for KV cache for 8 streams plus the memory services on a 128 GB box. Giant models and nightly edits get time-shared (night).
- The DGX Spark is the more mature concurrent server (CUDA vLLM) but is over budget. It's the phase-3 option if Strix Halo concurrency disappoints.
