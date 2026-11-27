# M04: Critic-loop architecture (colibri + InferSSD + resident drafter)

Sources: R01 (colibri), R04 (WiCi/InferSSD), R05 (models). Status: **proposed design, untested**.

> **Update 2026-11-27:** Claude is now the interactive front end (M06). The local drafter in this design becomes the *sub-model / specialist* layer, and the critic feeds the retraining loop (M07). The diagram's step 5 ("LEARN") is now local-only (D-006).

## Idea: a prefill-optimized giant-model critic

Your goal is **model correction**. A correction loop has an unusual shape: a critic mostly **reads**
(the task + the draft = thousands of tokens of prefill) and **writes very little** (a verdict or a short fix).
Prefill is exactly where InferSSD claims its biggest gains. So the two engines plus the fast resident model can combine like this:

```
                ┌──────────────────────────── 128 GB box (always on, wired LAN) ─────────────────────────┐
 task ──► Agent │ 1. DRAFT    Qwen3.8-Flash-Next (resident in RAM, ~47–54 tok/s)                          │
                │ 2. GATE     colibri System One (Laya / GLiNER2.5-Decide): "does this need review?" + prob │
                │ 3. CRITIC   InferSSD streaming DeepSeek-V4.1-Flash 763B: reads draft (fast prefill),     │
                │             returns PASS/FAIL + short correction                                         │
                │ 4. LOG      (draft, critique, final) → corrections dataset                               │
                │ 5. LEARN    periodic LoRA/DPO on the drafter (rent a GPU, or local on DGX Spark)          │
                └─────────────────────────────────────────────────────────────────────────────────────────┘
```

**Why it's practical now:** with the vendor's DGX Spark numbers, a 4,000-token draft is read in ~31 s (127.5 tok/s)
and a 150-token verdict takes ~21 s (7.26 tok/s). That's **under a minute per review by a 763B model**. With colibri's
prefill on the same box, a 4k-token prompt would take over an hour. That turns a giant model from an overnight batch tool into a
usable **reviewer**, and the gate (step 2) means only risky outputs pay that minute.

**Over time:** logged corrections train the small drafter, so it needs the critic less often.
That is "model correction" in the full sense: the system teaches itself your business.

**colibri's role:** System One decision gating, cluster mode, routing telemetry/dashboard, models InferSSD doesn't run
(GLM-5.2/5.3, Kimi K3, MiMo), and your fork as the place to build the glue. Both engines expose
OpenAI-compatible APIs, so a small orchestrator script can route between them without modifying either.

**Memory budget on 128 GB:** the drafter (~94 GB at IQ4_XS) plus the critic's expert cache won't both fit comfortably.
Options:
- (a) A smaller drafter: Qwen3.6-35B-A3B (22 GB) or Qwen3.8-Flash-Next UD-IQ2_XS (76 GB).
- (b) Time-share: the critic runs when the drafter is idle.
- (c) Two boxes: drafter on box 1, critic on box 2 (10GbE between them).


## Experiments that validate this
See `stages/06-benchmark/CONTEXT.md`: E1–E4.
