# M05: Model plan (draft)

Sources: R01, R03, R04, R05.

> **Update 2026-11-27:** Claude handles interaction (M06), so local models focus on tool calling/coding sub-actions, the giant-model critic, and a **retrainable 30B-A3B-class specialist** (M07). The "Hybrid note" below is superseded by M06.

## Two-tier design

| Tier | Job | Speed needed | Candidates (fit in 128 GB) | Expected on Strix Halo |
|---|---|---|---|---|
| **Daily driver** | Agent loop: email, tickets, tool calls, drafting, 24/7 | 20+ tok/s | **Qwen3.8-Flash-Next** 4-bit (94–111 GB; vision + tools; colibri supports it) | **47–54 tok/s** ([R03](../../01-research/output/R03-video-kai-128gb.md)) |
| | | | **gpt-oss-120B** (~65 GB MXFP4) | ~31–55 tok/s |
| | | | **Qwen3.5-122B-A10B** (Q4) | ~18–28 tok/s |
| | | | **Qwen3.6-35B-A3B** / Qwen3-Coder-30B-A3B (colibri runs these too) | ~70 tok/s |
| | | | GLM-4.7-Flash (30B-A3B) | ~54–100 tok/s |
| **Deep thinker / reviewer** | Strategy, contract review, hard reasoning; checks the daily driver's work | batch is fine | colibri: **GLM-5.2 744B**, DeepSeek V4 Flash 284B, MiMo-V2.6 Flash 309B | ~1–2 tok/s |
| **Decisions** | Fast yes/no routing with a probability | ms | colibri System One: Laya, GLiNER2.5-Decide | sub-second |

The speed figures come from community benchmarks and vary with quantization, backend (ROCm vs Vulkan) and context length:
[datahardware.ai: best local LLM for 128 GB](https://datahardware.ai/blog/best-local-llm-models-128gb-mini-pc-2026) ·
[runaihome: 128 GB unified memory models](https://runaihome.com/blog/best-local-llm-128gb-unified-memory-2026/) ·
[toolhalla Strix Halo guide](https://toolhalla.ai/blog/amd-strix-halo-local-llm-guide-2026) ·
[122B on Strix Halo deep dive](https://www.linkedin.com/pulse/running-122b-parameter-llms-locally-amd-strix-halo-deep-pellegrini-33cjc)

Memory budget check (128 GB): daily driver ~65–75 GB + KV cache ~10–20 GB + OS ~8 GB leaves
~25 GB for colibri's expert cache when both run at once. That works, but it's tight. Expect to schedule
colibri jobs when the agent is idle, or add a second box later.

## "Model correction" options (pick one: setup/questionnaire.md Q1)

1. **Fine-tuning (LoRA/QLoRA)** on your company's data/style: on Strix Halo, use small models (≤30B) locally,
   and rent an H100 for bigger ones. On DGX Spark, it's turnkey.
2. **Verifier/critic loop**: the daily driver acts, and a bigger model (colibri) or rules check and correct it.
   No training is needed, and it works on any of the boxes.
3. **Eval + preference data → DPO**: log corrections you make by hand and train on them periodically.
   This combines 1 and 2, and it's the usual path for "an agent that gets better at my business".

## Hybrid note

For anything with real money or legal risk, keep a frontier API model as an
escalation path. Local handles volume and privacy, and the API handles the rare hard calls.
