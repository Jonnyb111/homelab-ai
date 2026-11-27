# R11: Local MoE training tooling and hardware requirements
Researched: 2026-11-27 · Status: current · Provenance: second-hand (unsloth.ai was unreachable; figures come from search summaries of Unsloth docs, the Unsloth GitHub, Signal65 and Spheron). Re-verify on unsloth.ai.

## Memory needed to fine-tune MoE models
| Model | Method | Memory | Source |
|---|---|---|---|
| Qwen3-30B-A3B | QLoRA (4-bit), seq 2048 | ~17.5 GB VRAM | [Unsloth Qwen3 guide](https://unsloth.ai/docs/models/tutorials/qwen3-how-to-run-and-fine-tune) |
| Qwen3-30B-A3B | **bf16 LoRA** | **~63 GB** | [Unsloth 2026 MoE update](https://unslothai.substack.com/p/unsloth-2026-update-faster-moe) |
| gpt-oss-20b | LoRA | ~12.8 GB | [Unsloth faster-MoE](https://unsloth.ai/docs/basics/faster-moe) |
| Nemotron-3-Nano-30B-A3B | bf16 LoRA r16 on DGX Spark | ~69 GB | [Signal65 case study](https://signal65.com/research/ai/rag-inference-by-day-fine-tuning-by-night/) |
| 30B-A3B (estimate) | QLoRA / LoRA | ~21 / ~69 GB | [Spheron](https://www.spheron.network/blog/gpu-vram-requirements-fine-tune-llm-2026/) |

## ⚠ The catch: 4-bit QLoRA for MoE is not reliable yet
- An Unsloth maintainer (Feb 2026) said MoE **QLoRA is WIP** because transformers changes broke bnb-4bit; the docs say *use bf16 for LoRA*
  ([discussion #4020](https://github.com/unslothai/unsloth/discussions/4020)).
- Signal65 also ran **bf16** LoRA because transformers did not support QLoRA for MoE.
- So in practice a 30B-A3B-class MoE needs **~63–69 GB of (unified) memory** to train. That's beyond any 24 GB card and fits a 128 GB box.
  The 17.5 GB QLoRA figure applies only if MoE QLoRA works in the version installed. **Verify this first (E5).**

## AMD Strix Halo (gfx1151) status
- Unsloth lists gfx1150/1151/1152 as **fully supported**, and AMD documents Strix Halo support on Windows/WSL/Linux
  ([Unsloth AMD blog](https://unsloth.ai/docs/blog/unleash-the-power-of-amd-official-support-for-unsloth-is-here) · [AMD article](https://www.amd.com/en/developer/resources/technical-articles/2026/train-and-run-models-on-amd-gpus-with-unsloth.html)).
- **MoE-specific risk:** Unsloth's ROCm Docker image documents a **`_grouped_mm` segfault on gfx1151**, and `import unsloth` probes `_grouped_mm` for MoE support
  ([Docker Hub](https://hub.docker.com/r/unsloth/unsloth-rocm)).
- Community workarounds (fp32, `HSA_ENABLE_SDMA=0`) and TheRock nightly wheels are reported for dense models only
  ([toolbox repo](https://github.com/Justin-Noel/amd-strix-halo-unsloth-toolboxes) · [dev.to](https://dev.to/ankk98/observations-from-finetuning-gemma-model-on-strix-halo-fedora-43-2cdo)).
  Unsloth Studio on gfx1151 is still a "trial" ([nix-amd-ai #368](https://github.com/noamsto/nix-amd-ai/issues/368)).
- See also R07: colibri saw a **silently wrong HIP build** on gfx1151.
- **No published result of MoE LoRA training succeeding on Strix Halo was found.**

## Frameworks
Unsloth (fastest MoE kernels, claims up to 12× and >35% less VRAM), TRL (DPO/KTO/ORPO/GRPO trainers), LLaMA-Factory, Axolotl
([MarkTechPost comparison](https://www.marktechpost.com/2026/07/22/unsloth-vs-axolotl-vs-trl-vs-llama-factory-a-fine-tuning-framework-comparison-on-speed-vram-and-multi-gpu/)).

## Getting trained weights back into the engines
1. Train a LoRA (bf16) → **merge** it into the base weights.
2. Convert to GGUF (llama.cpp `convert_hf_to_gguf.py`), then quantize (e.g. Q4_K_M / IQ4_XS).
3. Load with `coli import` (colibri, R07) or `inferssd serve -m` (R08). **Neither engine accepts a live adapter on streamed experts**, so always merge first.
