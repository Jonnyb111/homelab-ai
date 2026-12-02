# homelab-ai

Research, decisions and build runbooks for a home AI lab: a personal "Jarvis" with **Claude** as the front end, local **MoE inference** with
[colibri](https://github.com/Jonnyb111/colibri) and [InferSSD](https://github.com/wici-ai/inferssd), and **local self-review retraining**
of a MoE specialist. **Box bought 2026-12-02: Minisforum MS-S1 MAX 128 GB ($3,599.99, 0% Affirm), Ubuntu Server 26.04.1, Hermes Agent as the local coordinator.**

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
    ├── 01-research/output/           R01–R32: engines, hardware/prices, training, orchestration, bring-up, network, Hermes · INDEX (tree)
    ├── 02-mapping/output/            M01 colibri fit · M02 owned PCs · M03 WiCi variations · M04 critic loop · M05 models · M06 Jarvis · M07 retraining loop · M08 ≤$3k hardware · M09 tiered memory · M10 sleep training · M11 architecture · M12 phases · M13 machine roles
    ├── 03-budget/output/             budget.md
    ├── 04-decision/output/           recommendation.md · decision-log.md
    ├── 05-build/output/              B01 desktop node · B02 ACEMAGIC (superseded) · **B04 MS-S1 MAX bring-up**
    └── 06-benchmark/output/          results-log.md (experiments E1–E15)
```

**Start here:** [current recommendation](stages/04-decision/output/recommendation.md) · [setup runbook B04](stages/05-build/output/B04-ms-s1-max-bring-up.md) ·
[research tree](stages/01-research/output/INDEX.md) · [open questions](setup/questionnaire.md)

All prices are dated snapshots from the 2026 memory shortage. Re-check the links before buying.
