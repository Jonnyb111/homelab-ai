# System requirements (canonical; owner answers 2026-11-28)

Target shape: **Claude (Anthropic API, heavy model) orchestrates local server agents; the local agents feed a large back end that acts as an external brain.**

| ID | Requirement | Owner's answer / source | Verified by |
|---|---|---|---|
| REQ-01 | **Hermes Agent on the brain box is the coordinator**; it delegates to local child agents and workers. **Claude is on call** for hard planning/review, and only after the owner approves what leaves the house. The laptop, phone, desktop or a VPS are terminals attached to that one coordinator | Owner answers 2026-12-02 (was: "Claude orchestrates", 2026-11-28, D-007); D-027, M13 | E11 (Hermes → local child round trip + gated ask-claude round trip) |
| REQ-02 | External brain = **(a) memory/knowledge store + (b) big local model + (c) self-improving model** | Q: brain role, all three | E12 (memory recall), E8 (big model), E9/E10 (self-improving) |
| REQ-03 | A **local data-governance supervisor** decides what may leave the home. The owner designs and builds it; we provide a **hook on every outbound path** | Q: privacy | M11 traceability: every Claude-bound call passes the gate interface |
| REQ-04 | Local agents do **code & build**, **home/device control**, and run **future owner projects/tools** (an extensible registry) | Q: agent jobs | E11, E13 |
| REQ-05 | **6+ agents working concurrently** | Q: concurrency | E14 (aggregate and per-agent tok/s at 6–8 streams) |
| REQ-06 | Brain storage **1 TB+** and growing | Q: brain size | M12 phase 2 capacity |
| REQ-07 | **24/7**, reachable **when away** | Q: uptime | E15 (reboot/power-loss recovery, remote reachability) |
| REQ-08 | Remote access by **private VPN only**, nothing exposed to the internet | Q: remote | E15 (external port scan shows nothing open) |
| REQ-09 | Home automation **from scratch**: recommend a stack | Q: home stack | E13 |
| REQ-10 | Running budget **$150–400/month** (Claude API + electricity) | Q: run cost | M12 running-cost table |
| REQ-11 | Hardware **phased**: phase 1 ≤ $3,000 (financed), add pieces as needs prove out | Q: HW budget (D-008 extended) | M12 |
| REQ-12 | **NAS with RAID** for expanded local storage and backups; data stays local | Q: backups | M12 phase 2; restore test |
| REQ-13 | Training while you sleep: nightly weight edits, local-only training | D-006, D-013 | E9, E10 |
