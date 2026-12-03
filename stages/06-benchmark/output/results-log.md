# Results log (ours only)

| Date | Machine | Engine@commit | Model + quant | Prompt tok | Prefill tok/s | Decode tok/s | Exp | Notes |
|---|---|---|---|---:|---:|---:|---|---|
| 2026-12-03 | MS-S1 MAX 128 GB (Ubuntu 26.04.1, TTM 120 GB) | llama.cpp 89a6a4704 (b12940), Vulkan RADV (kyuz0 toolbox `vulkan-radv`, 2026-12-02 build) | Qwen3.6-35B-A3B uncensored-heretic Native-MTP-Preserved Q4_K_M (llmfan46; 20.27 GiB) | 512 | 1,615 | **74.2** | E1/E4 (P7) | 3 runs: tg 74.28 / 74.13 / 74.24; `-ngl 999 -fa 1`; no MTP (llama-bench) |
| 2026-12-03 | same | llama.cpp 89a6a4704 (b12940), ROCm 10.0 (kyuz0 toolbox `rocm-10.0`) | same | 512 | 1,608 | 67.7 | E1/E4 (P7) | 2 runs: 67.73 / 67.74; Vulkan ~10% faster at decode, equal at prefill → Vulkan for llama.cpp jobs |
| 2026-12-03 | MS-S1 MAX 128 GB (Ubuntu 26.04.1, kernel 7.0.0-44-generic) | vLLM 0.33.0 (kyuz0 `vllm-therock-gfx1151:latest`, image `sha256:f8a7433d662b…a3966`), ROCm 10.0, attention ROCM_AITER_UNIFIED_ATTN, AITER env off | Qwen3.6-35B-A3B uncensored-heretic Native-MTP-Preserved, BF16 (served as `qwen3.6-local`), ctx 65536, 16 seqs, util 0.90 | — | — | — | E14 (P8) | Gate P8 pass: tool call `get_weather {"city":"Paris"}` correct; **8 parallel streams identical** to a single request and correct (2…47); no amdgpu reset/fault/timeout. Throughput (8 long streams, tok/s, TTFT) not yet measured |
| 2026-12-03 | same | same | same | — | — | — | E15 (P9) | Gate P9 pass: after `sudo reboot`, vLLM answered with no manual start after **4 min 10 s** (from login); 8-stream test passed again |
