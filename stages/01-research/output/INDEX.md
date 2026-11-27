# Research tree

```
Goal: local MoE inference + model-correction loop
│
├── Engines (SSD-streaming MoE)
│   ├── R01  colibri ............................ pure C, CPU/Vulkan/CUDA/Metal; System One; cluster mode
│   └── R04  WiCi / InferSSD .................... llama.cpp-based, Apache-2.0; vendor: 4–48× prefill vs llama.cpp
│
├── Hardware
│   ├── R02  128 GB boxes ....................... Strix Halo family, AMD Halo Dev, GTR9 Pro, DGX Spark, Mac, cloud
│   ├── R03  Kai video: every way to 128 GB ..... Qwen3.8-Flash-Next on 7 setups; Linux > Windows; engine choice 23→2 min
│   ├── R04  WiCi One hardware .................. wireless eGPU: 5060 Ti $1,999 / 5090 $9,999
│   └── R06  component prices ................... 5090, 5060 Ti, 3090, DDR4/DDR5, NVMe (for upgrading owned PCs)
│
└── Models
    └── R05  MoE models for 128 GB .............. Qwen3.8-Flash-Next, gpt-oss-120B, Qwen3.5-122B, 30B-A3B class
```

| Note | Researched | Provenance | Feeds into |
|---|---|---|---|
| [R01](R01-colibri.md) | 2026-11-26 | direct | M01, M02, M03, M04 |
| [R02](R02-hardware-128gb.md) | 2026-11-26 | second-hand + listings | M03, budget |
| [R03](R03-video-kai-128gb.md) | 2026-11-26 | second-hand (YouTube blocked) | M02, M03, M05, budget |
| [R04](R04-wici-inferssd.md) | 2026-11-27 | direct (repo) + press | M02, M03, M04 |
| [R05](R05-models-moe.md) | 2026-11-26 | second-hand | M05 |
| [R06](R06-component-prices.md) | 2026-11-27 | second-hand | M02, M03, budget |

**Research gaps (next R-notes):**
- InferSSD on Strix Halo / ROCm gfx1151: no data anywhere
- WiCi One independent review (post-ship)
- Desktop's full specs (owner to supply) → would extend the owner profile, not an R-note
- Fine-tuning ("correction") tooling: Unsloth/TRL DPO on CUDA 12 GB
