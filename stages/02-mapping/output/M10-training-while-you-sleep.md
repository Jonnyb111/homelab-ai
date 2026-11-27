# M10: Training while you sleep: the nightly weight-correction loop (primary "model correction" path)

Sources: R17 (Weight-Space Programming), R18 (sleep consolidation), R07 (colibri telemetry), R08/R14 (InferSSD), R11 (training memory), R12 (Claude),
M06 (Jarvis), M07 (gradient loop). Status: **proposed design.** The owner confirmed that this research is what "training model weights" means.

## The loop
```
 DAY (wake)                                         NIGHT (sleep)
 ┌─────────────────────────────┐                   ┌──────────────────────────────────────────────────────────────────────┐
 │ Jarvis: Claude front end     │   failure log     │ 1 TRIAGE   critic + System One rank today's failures; colibri         │
 │ → local specialist answers   │ ───────────────►  │            .coli_usage shows which experts fired on them             │
 │ critic/gate flags bad ones   │                   │ 2 DIAGNOSE Claude (Agent SDK harness) + sandboxed Python kernel over   │
 │ owner corrections = gold     │                   │            the local model's weights + N forward passes on the box    │
 └─────────────────────────────┘                   │ 3 EDIT     Weight-Space Programming: targeted edits (directions, few  │
              ▲                                     │            experts), no gradients; optional LoRA/new low-rank expert │
              │ new GGUF (or rollback)              │ 4 GATE     frozen eval: task + general + SAFETY + length; must beat   │
              └─────────────────────────────────────│            yesterday's model on held-out prompts                     │
                                                    │ 5 DEPLOY   merge → GGUF → colibri/InferSSD; keep the last good model   │
                                                    └──────────────────────────────────────────────────────────────────────┘
```

## Why this fits the project better than gradient LoRA (M07)
| | Weight-Space Programming nightly loop | Gradient LoRA (M07) |
|---|---|---|
| Who edits | Claude, which you already use as the front end | an optimizer |
| Local compute needed | **RAM to hold the weights + inference passes** (a 30B MoE ≈ 60 GB bf16 in RAM) | **~63–69 GB training stack** (bf16 LoRA, R11) |
| AMD/ROCm risk | **Low**: only needs inference (llama.cpp/vLLM/transformers) and a CPU Python kernel | High (`_grouped_mm` segfault on gfx1151) |
| Evidence | Up to 9B (4-bit) in replications; Exp 9 *company facts*: Opus 96.7% vs QLoRA 47% (R17) | Mature on dense models; MoE QLoRA still WIP |
| Edit size | Tiny (0.016% of weights in Exp 8), so less forgetting | Adapter-sized |
| Limits | Removes obstacles, may not add abilities (Gemma null, shapor control); **no MoE result yet** | Needs data volume |
**Plan:** Weight-Space Programming is the primary path. Gradient LoRA or a Google-style **new low-rank expert** (R18) is the fallback for teaching genuinely new skills.

## MoE-specific idea (new; untested)
colibri already logs which experts fire per layer (`.coli_usage`). Restricting the editor's search to the experts that fire on the failures shrinks the space Claude has to read,
which is the main scaling problem for Weight-Space Programming on big models. It pairs with the Google idea of appending a low-rank expert instead of overwriting.

## Hardware implications (feeds M08/M09)
| Machine | Can host the nightly loop? |
|---|---|
| **Laptop (RTX 4070 8 GB, 32 GB)** | **Yes, for ≤ ~4–9B (4-bit) models now.** The HomoHabilis kit targets exactly this GPU (E9) |
| **128 GB Strix Halo (ACEMAGIC M1A PRO+)** | **Yes, for 30B-A3B MoE**: weights in RAM + inference passes. Doesn't need ROCm *training* |
| WiCi One 5060 Ti (~8 GB RAM inferred) | No, for anything beyond small models: not enough RAM to hold the weights for the Python kernel |
| DGX Spark | Yes (over budget) |
This **strengthens** the 128 GB pick and **lowers its main risk**: E5 (ROCm training) becomes optional, while E10 (a weight edit on a 30B MoE) becomes the key test.

## Cost (estimate)
The HomoHabilis kit reports ~$30–80 API-equivalent per 0.8B Exp-8 run at Opus 5.5 `high` (6–12 h), or subscription usage via Claude Code.
Nightly runs on bigger models will cost more. Budget for a monthly cap and use the System One gate so only real failure clusters trigger a night run.

## Risks and open items
- **Anthropic terms:** confirm that using Claude to modify another model's weights is within Anthropic's usage policy/commercial terms (questionnaire).
- **Over-claiming:** replicate the shapor-style control. Measure with the sampling settings you'll actually use, since thinking on/off and the presence-penalty window change results.
- **Safety:** targeted edits can remove safety behaviour; keep a safety suite in the gate (R10 RASET).
- **Scale:** nothing published yet above ~9B or on MoE. E10 is new ground.
