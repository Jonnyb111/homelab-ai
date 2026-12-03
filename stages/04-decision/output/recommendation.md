# Current recommendation (updated 2026-12-02)

Visual layout: [options-layout.html](options-layout.html) (published privately at https://claude.ai/artifact/EENpZfLEdq8PUVUpRiprff).
Visual blueprint (whiteboard): https://claude.ai/artifact/De5ee6pG3C7Ev6caNZY6Qo.
Setup runway P8–P14 with copy-ready commands: [brain-box-runway.html](../../05-build/output/brain-box-runway.html) (https://claude.ai/artifact/TP8NuzjM9iVqmfQEcBoAnb).
Lab map + setup track + research desk: [homelab-map.html](homelab-map.html) (published privately at https://claude.ai/artifact/A9Vy7cdK98qjXSvqu65bkp).

Builds on: D-025 (box), D-026 (network), D-027 (coordinator), D-028 (OS); M13 (machine roles), M10 (training while you sleep), M11/M12 (architecture, phases). Runbook: [B04](../../05-build/output/B04-ms-s1-max-bring-up.md).

## The plan in five lines
1. **Box (bought 2026-12-02):** **Minisforum MS-S1 MAX, Ryzen AI Max+ 395, 128 GB, 2 TB**, Micro Center, **$3,599.99 on 0% APR Affirm** (D-025).
   - It replaced the ACEMAGIC pick ($2,999), which couldn't be financed (PayPal only).
   - Same chip as every 128 GB option, plus 2 × 10GbE, USB4 v2 and a PCIe slot.
2. **OS: Ubuntu Server 26.04.1 LTS on the whole 2 TB drive.** Windows is wiped; **no dual boot, no WSL** (D-028).
   - Linux gives the GPU ~120 GB (vs ~96 GB on Windows) and runs vLLM and the ROCm containers.
   - It stays up 24/7.
3. **Coordinator: Hermes Agent on the box** (D-027, M13).
   - It runs a local model on vLLM and up to 6–10 parallel helper agents.
   - **Claude is on call** only through the `ask-claude` gate, which needs your approval for every request.
   - Laptop = terminal (SSH, Hermes Desktop, Claude Code). The RTX 3060 desktop = SSH worker once repaired. The S21 = watchdog. No VPS.
4. **Model correction: training while you sleep (M10, primary).**
   - Claude edits the local model's weights overnight (Weight-Space Programming, R17), gated by a frozen eval and by the same approval rule.
   - Fallback: the M07 gradient loop on a 30B-A3B specialist.
5. **Engines:** vLLM for concurrent agents (D-018); colibri + InferSSD for giant-model and expert-streaming jobs (sync the colibri fork first).

## Do this in order
| Step | What | Gate |
|---|---|---|
| 1 | **B04 P1–P4:** unbox → (BIOS deferred: P2) → Ubuntu Server 26.04.1 (USB made with Rufus: GPT/UEFI, DD mode) → SSH + Tailscale + firewall | each phase's gate |
| 2 | **B04 P5–P9:** ~120 GB GPU memory → containers → first model → vLLM → 24/7 service | tokens/s + correctness; 8-way concurrency |
| 3 | **B04 P10–P12:** Hermes coordinator (+ P10b habits) → n8n → `ask-claude` gate + the through-Claude route | E11 |
| 4 | **B04 P13–P14:** power-cut, port scan, soak; **keep/return by day 12** | E14, E15 |
| 5 | Week 2: E8 (giant-model streaming), E10 (weight edit on a MoE); a 4 TB TLC model drive only if E8 needs it | — |
| 6 | D-026 router swap (BE800 as main router) on a day with **no** box changes | speed test |

## Not now
- **VPS:** not needed; Tailscale covers remote access (M13).
- **WiCi One hardware** (D-011, M09).
- **DGX Spark** ($6,950) and second nodes: phase 3 only, if E14 shows contention (D-023).
- **Retraining the 177B daily driver:** doesn't fit in 128 GB for LoRA (M07).
