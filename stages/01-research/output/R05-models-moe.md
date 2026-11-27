# R05: MoE models that fit 128 GB (community speeds on Strix Halo)
Researched: 2026-11-26 · Status: current · Provenance: second-hand (community blogs; numbers vary with quant/backend)

| Model | Size (approx) | Strix Halo decode (community) |
|---|---|---|
| Qwen3.8-Flash-Next 177B/A3B | 94 GB IQ4_XS · 111 GB Q4_K_XL · 76 GB IQ2_XS | 47–54 tok/s at 4-bit (R03) |
| gpt-oss-120B | ~65 GB MXFP4 | ~31–56 tok/s |
| Qwen3.5-122B-A10B | ~70 GB Q4 | ~18–28 tok/s |
| Qwen3 30B-A3B / Qwen3-Coder 30B | ~18–20 GB | ~70 tok/s |
| GLM-4.7-Flash 30B-A3B | ~20 GB | ~54–100 tok/s |
| Qwen3-235B | large | ~11 tok/s |

Measured memory bandwidth on Strix Halo is ~215 GB/s, and that is the main limit.

Sources: [datahardware.ai](https://datahardware.ai/blog/best-local-llm-models-128gb-mini-pc-2026) ·
[runaihome](https://runaihome.com/blog/best-local-llm-128gb-unified-memory-2026/) ·
[toolhalla](https://toolhalla.ai/blog/amd-strix-halo-local-llm-guide-2026) ·
[122B on Strix Halo](https://www.linkedin.com/pulse/running-122b-parameter-llms-locally-amd-strix-halo-deep-pellegrini-33cjc) ·
[InferSSD model list](https://github.com/wici-ai/inferssd)
