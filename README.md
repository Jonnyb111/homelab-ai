# homelab-ai

Research, decisions and build runbooks for a home AI lab: a personal "Jarvis" with **Claude** as the front end, local **MoE inference** with
[colibri](https://github.com/Jonnyb111/colibri) and [InferSSD](https://github.com/wici-ai/inferssd), and **local self-review retraining**
of a MoE specialist. Main purchase ≤ $3,000, financed.

Organized with Jake Van Clief's [Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology):
numbered stages, each with a `CONTEXT.md` contract (inputs → process → outputs) and an `output/` folder that hands off to the next stage.
Agents start at [`CLAUDE.md`](CLAUDE.md), then [`CONTEXT.md`](CONTEXT.md).

```
homelab-ai/
├── CLAUDE.md · CONTEXT.md            agent entry points (L0, L1)
├── _config/                          owner profile, conventions, requirements (REQ-01…13)
├── shared/glossary.md
├── setup/questionnaire.md            open questions
└── stages/
    ├── 01-research/output/           R01–R24: colibri ×2, InferSSD/WiCi ×6, hardware/prices ×4, models + training ×3, Claude front end · INDEX (tree)
    ├── 02-mapping/output/            M01 colibri fit · M02 owned PCs · M03 WiCi variations · M04 critic loop · M05 models · M06 Jarvis · M07 retraining loop · M08 ≤$3k hardware · M09 tiered memory · M10 sleep training · M11 architecture · M12 phases
    ├── 03-budget/output/             budget.md
    ├── 04-decision/output/           recommendation.md · decision-log.md
    ├── 05-build/output/              B01 desktop node runbook
    └── 06-benchmark/output/          results-log.md (experiments E1–E15)
```

**Start here:** [current recommendation](stages/04-decision/output/recommendation.md) ·
[research tree](stages/01-research/output/INDEX.md) · [open questions](setup/questionnaire.md)

All prices are dated snapshots from the 2026 memory shortage. Re-check the links before buying.
