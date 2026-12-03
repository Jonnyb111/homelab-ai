# Results log (ours only)

| Date | Machine | Engine@commit | Model + quant | Prompt tok | Prefill tok/s | Decode tok/s | Exp | Notes |
|---|---|---|---|---:|---:|---:|---|---|
| 2026-12-03 | MS-S1 MAX 128 GB (Ubuntu 26.04.1, TTM 120 GB) | llama.cpp 89a6a4704 (b12940), Vulkan RADV (kyuz0 toolbox `vulkan-radv`, 2026-12-02 build) | Qwen3.6-35B-A3B uncensored-heretic Native-MTP-Preserved Q4_K_M (llmfan46; 20.27 GiB) | 512 | 1,615 | **74.2** | E1/E4 (P7) | 3 runs: tg 74.28 / 74.13 / 74.24; `-ngl 999 -fa 1`; no MTP (llama-bench) |
| 2026-12-03 | same | llama.cpp 89a6a4704 (b12940), ROCm 10.0 (kyuz0 toolbox `rocm-10.0`) | same | 512 | 1,608 | 67.7 | E1/E4 (P7) | 2 runs: 67.73 / 67.74; Vulkan ~10% faster at decode, equal at prefill → Vulkan for llama.cpp jobs |
