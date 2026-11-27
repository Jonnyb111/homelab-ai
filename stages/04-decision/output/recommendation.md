# Current recommendation (2026-11-27)

Builds on: M06 (Jarvis), M07 (retraining loop), M08 (≤ $3k hardware), budget.md.

## The plan in four lines
1. **Front end:** Claude through the **Claude Agent SDK / Claude Code running locally**, with local MCP servers for local-LLM calls, a job queue, a System One gate and a second brain (M06).
2. **Main purchase (≤ $3k, financed):** a **128 GB Strix Halo box at ≤ $3,000** (e.g. ONEXStation $2,999). It's the only option under $3k that can
   **train a 30B-A3B-class MoE locally** (bf16 LoRA ~63–69 GB) *and* run the 94 GB daily driver resident (M08).
3. **Model correction:** the self-review loop in M07: colibri routing telemetry picks your experts → ESFT-style training of only those →
   critic-made preference pairs → DPO → merge → GGUF → eval gate → deploy. It retrains a **30B-A3B specialist**; the 177B daily driver stays inference-only.
4. **Engines:** sync your colibri fork (984 commits behind, v2.2.0 upstream). Use InferSSD for giant-model critic/jobs and colibri for gate, telemetry and tool-calling models.

## Do this in order
| Step | What | Gate |
|---|---|---|
| 1 | Sync `Jonnyb111/colibri` with upstream v2.2.0 | — |
| 2 | Buy the 128 GB box **from a seller with a ≥30-day return window** | price ≤ $3,000 |
| 3 | **E5 in week 1:** bf16 LoRA steps on Qwen3-30B-A3B or Qwen3.6-35B-A3B with AMD gfx1151 wheels; compare loss and logits against CPU | ✔ keep / ✘ return → option B (used RTX 3090 in the desktop) |
| 4 | E6: fine-tuned model → merged GGUF → loads in colibri and InferSSD | ✔ |
| 5 | Build the M06 harness with 2–3 tools; log every local answer | — |
| 6 | First M07 cycle on 3–5 recurring task types (questionnaire Q3) | eval gate passes |

## Not now
- WiCi One hardware (R09): unverified, pricier than DIY, no refund terms found.
- DGX Spark: best training box but $6,950, over budget.
- Retraining the 177B daily driver: doesn't fit in 128 GB for LoRA (M07).
