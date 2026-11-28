# Current recommendation (2026-11-27)

Visual layout of all options: [options-layout.html](options-layout.html) (published privately at https://claude.ai/artifact/EENpZfLEdq8PUVUpRiprff).

Builds on: M06 (Jarvis), M07 (retraining loop), M08 (≤ $3k hardware), budget.md.

## The plan in four lines
1. **Front end:** Claude through the **Claude Agent SDK / Claude Code running locally**, with local MCP servers for local-LLM calls, a job queue, a System One gate and a second brain (M06).
2. **Main purchase (≤ $3k, financed):** **ACEMAGIC M1A PRO+, Ryzen AI Max+ 395, 128 GB, no SSD: $2,999** (live ACEMAGIC store price, in stock, 2026-11-27),
   plus your own Gen4 NVMe (small extra). Runner-up: ONEXStation 128 GB/1 TB at $3,199. (The earlier "$2,999 ONEXStation" was a stale launch price.) It's the only option under $3k that can
   **train a 30B-A3B-class MoE locally** (bf16 LoRA ~63–69 GB) *and* run the 94 GB daily driver resident (M08).
3. **Model correction: training while you sleep (M10, primary).** Claude edits the local model's weights overnight (Weight-Space Programming, R17), gated by a frozen eval.
   Older gradient design, now the fallback: **Model correction:** the self-review loop in M07: colibri routing telemetry picks your experts → ESFT-style training of only those →
   critic-made preference pairs → DPO → merge → GGUF → eval gate → deploy. It retrains a **30B-A3B specialist**; the 177B daily driver stays inference-only.
4. **Engines:** sync your colibri fork (984 commits behind, v2.2.0 upstream). Use InferSSD for giant-model critic/jobs and colibri for gate, telemetry and tool-calling models.

## System shape (2026-11-28)
Claude orchestrates → local agents (6+ concurrent, vLLM) → external brain (memory + giant model + self-improving model). Build in phases (M11 architecture, M12 roadmap and costs).
Running budget: Sonnet orchestrates, Opus for hard work, weight-edit runs weekly or via subscription, about $233–433/mo (M12).

## Do this in order
| Step | What | Gate |
|---|---|---|
| 0 | **E9 on your laptop now** (M10): the HomoHabilis kit with Claude Opus 5.5 on the RTX 4070; costs only Claude usage | WSP works for you? |
| 1 | Sync `Jonnyb111/colibri` with upstream v2.2.0 | — |
| 2 | Buy the 128 GB box **from a seller with a ≥30-day return window** | price ≤ $3,000; confirm ship date and return policy at checkout |
| 3 | **E5 + E8 in week 1:** bf16 LoRA steps on a 30B-A3B MoE with AMD gfx1151 wheels (loss vs CPU), and InferSSD's ROCm expert tier vs Vulkan with cache-hit telemetry (M09) | ✔ keep / ✘ return → option B (used RTX 3090 in the desktop) |
| 4 | E6: fine-tuned model → merged GGUF → loads in colibri and InferSSD | ✔ |
| 5 | Build the M06 harness with 2–3 tools; log every local answer | — |
| 6 | First M07 cycle on 3–5 recurring task types (questionnaire Q3) | eval gate passes |

## Not now
- WiCi One hardware (D-011, M09): small expert cache (16 GB VRAM + unpublished RAM), gated SDK, coding-agent path still in development. Use its open engine (InferSSD) and borrow the Multitask-Scheduler idea instead.
- DGX Spark: best training box but $6,950, over budget.
- Retraining the 177B daily driver: doesn't fit in 128 GB for LoRA (M07).
