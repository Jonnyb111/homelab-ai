# M11: Target architecture: Claude orchestrator → local agents → external brain

Sources: `_config/requirements.md`, R12, R17–R24, M06, M09, M10. Status: proposed.

```
                      ┌──────────────── Anthropic API (Claude) ────────────────┐
                      │  orchestrator: plans, delegates, reviews, talks to you   │
                      └───────────────▲───────────────────────────┬────────────┘
                                      │ only what the GATE allows │ tasks / tool calls
   You (phone, laptop) ──Tailscale──► │                           ▼
 ┌──────────────────────────── BRAIN BOX (always on; 128 GB Strix Halo, phase 1) ─────────────────────────────┐
 │  [GATE] owner's governance supervisor hook on every outbound path (REQ-03)                                  │
 │  Orchestrator service: Claude Agent SDK (subagents) + MCP tool servers + agent registry (one manifest/agent)  │
 │  Job queue: submit_job / job_status / job_result for long or parallel jobs (R20 gap → build)                 │
 │  Local agents (6+ concurrent): code & build · home control · owner projects (REQ-04/05)                     │
 │  Serving:  vLLM (concurrent, 30B-A3B MoE) │ colibri/InferSSD (giant MoE jobs, single slot) │ embeddings      │
 │  EXTERNAL BRAIN: (a) memory: hot index (vector + temporal graph) on NVMe                                     │
 │                  (b) big model: giant MoE via InferSSD/colibri                                               │
 │                  (c) self-improving model: nightly weight edits (M10), gated, rollback                        │
 └─────────┬───────────────────────────────────────┬──────────────────────────────────────────────────────────┘
           │ 2.5/10GbE                              │ LAN
   ┌───────▼────────┐                       ┌───────▼───────────────────────────────┐
   │ NAS (RAID)     │ raw archive (TBs),    │ Home Assistant (small box)             │
   │ phase 2        │ model checkpoints,    │ MCP server ↔ agents; Wyoming voice     │
   │ snapshots      │ backups (REQ-06/12)   │ Zigbee/Thread/Matter radio (REQ-09)    │
   └────────────────┘                       └───────────────────────────────────────┘
   Laptop: client + dev + E9 experiments now     ·     RTX 3060 desktop: optional side node when repaired
```

## Requirement traceability
| REQ | Component(s) | Test |
|---|---|---|
| 01 orchestrator | Agent SDK service on the brain box | E11 |
| 02a memory | vector + temporal graph (R21) on NVMe; raw on NAS | E12 |
| 02b big model | InferSSD/colibri giant MoE (R14) | E8 |
| 02c self-improving | nightly WSP loop (M10) | E9, E10 |
| 03 governance | one `gate()` interface in front of every Claude-bound call | review of the code paths |
| 04 agent jobs | registry + MCP servers; HA MCP for home control | E11, E13 |
| 05 6+ concurrent | **vLLM** on ROCm (R19); colibri/InferSSD in their own queue | E14 |
| 06 1 TB+ | NAS phase 2 | capacity check |
| 07 24/7 | systemd services, auto power-on, UPS, monitoring (R24) | E15 |
| 08 VPN only | Tailscale; endpoints bound to tailnet/LAN | E15 port scan |
| 09 home stack | Home Assistant + Wyoming + MCP (R23) | E13 |
| 10 run budget | M12 running-cost table | monthly review |
| 11 phased | M12 phases | — |
| 12 NAS RAID | M12 phase 2 (R22) | restore test |
| 13 sleep training | M10 | E9, E10 |

## Memory pressure on the 128 GB box (estimate)
vLLM 30B-A3B 4-bit (~18–22 GB) + KV for 8 streams (~10–20 GB) + memory services and embeddings (~5–10 GB) + OS (~8 GB) ≈ **40–60 GB by day**.
That leaves ~60–80 GB for the giant-model expert cache or the nightly edit (a 30B MoE in bf16 ≈ 60 GB), which runs **at night**, when agent load is low.
If day-time contention shows up in E14, that's the trigger for phase 3 (a second node).
