# CLAUDE.md: Layer 0 ("Where am I?")

This is **homelab-ai**: a research → decision → build workspace for a home AI lab. It is organized with
Jake Van Clief's **Interpretable Context Methodology (ICM)**
([paper](https://arxiv.org/abs/2603.16021), [reference repo](https://github.com/RinDig/Interpretable-Context-Methodology)):
numbered stage folders, a `CONTEXT.md` contract per stage, plain-markdown handoffs through `output/` folders.

## Goal
Run [colibri](https://github.com/Jonnyb111/colibri) and InferSSD-style SSD-streaming MoE inference locally, with a
**model-correction loop** (drafter → critic → logged corrections → fine-tune), as the brain of a small AI-run company.

## Map
```
homelab-ai/
├── CLAUDE.md                 L0  where am I (this file)
├── CONTEXT.md                L1  task routing: which stage handles what
├── README.md                     human overview + current recommendation pointer
├── _config/                  L3  stable facts: owner profile, conventions
├── shared/                   L3  glossary, cross-stage resources
├── setup/questionnaire.md        open questions for the owner
└── stages/
    ├── 01-research/          gather facts, one note per topic  → output/R##-*.md + INDEX.md (research tree)
    ├── 02-mapping/           map facts onto our goals/hardware → output/M##-*.md
    ├── 03-budget/            price the options                 → output/budget.md
    ├── 04-decision/          decide and record why             → output/recommendation.md, decision-log.md
    ├── 05-build/             bring-up runbooks per machine     → output/B##-*.md
    └── 06-benchmark/         measure, compare, feed back       → output/results-log.md
```

## Rules
1. Read `CONTEXT.md` next, then only the stage `CONTEXT.md` for the task at hand. Don't load everything.
2. Every fact has **one canonical home** (usually an R-note). Other files link to it rather than copying it.
3. References point **one way, downstream**: research ← mapping ← budget ← decision. Upstream notes never cite downstream ones.
4. Prices and benchmarks are **snapshots**: always record the date and source link (see `_config/conventions.md`).
5. Vendor benchmarks are labeled *vendor*; our own measurements live only in `06-benchmark`.
6. Never commit device IDs, product keys, credentials or personal data.

## Current status (update on every session)
- 2026-11-27: Research R01–R06 done; mapping M01–M05 done; budget drafted; decision **pending owner answers**
  (`setup/questionnaire.md`). Next: B01, turning the RTX 3060 desktop into a test node (no new box needed yet).
