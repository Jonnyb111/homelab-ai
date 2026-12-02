# M13: Machine roles, with Hermes as the local coordinator
Sources: R31 (Hermes features), R20/R29 (Hermes on vLLM), R30 (network), R24 (Tailscale), M11 (target architecture). Owner answers 2026-12-02 (`_config/requirements.md` REQ-01).

## Owner's answers (2026-12-02)
| Question | Answer |
|---|---|
| Coordinator | **Hermes runs locally as the coordinator; Claude is on call** for hard planning and review |
| How to talk to it | Terminal over SSH, a phone chat app, through Claude, and later voice at home |
| What may leave the house | **Ask me first** before anything goes to Claude |
| Machine roles (owner's words) | "The MS-S1 is the workhorse running models; the desktop runs a mini model, or I have admin access to it; a VPS if needed; the **laptop (Windows) is my terminal**; I can orchestrate from the laptop, VPS or desktop" |

## Topology
```
            you (laptop · phone · desktop · optional VPS) ── all are just terminals
                         │  Tailscale only (REQ-08); Hermes Desktop / SSH / chat app
                         ▼
 ┌──────────── MS-S1 MAX "brain" (24/7) ─────────────┐
 │ Hermes gateway = THE coordinator (one, always on) │
 │   ├─ main model: vLLM 127.0.0.1:8000 (local)      │
 │   ├─ delegate_task children (≤ 10 parallel) ──────┼── same vLLM (6+ agents, E14)
 │   ├─ terminal: non-admin `agent` user (on the box)│
 │   ├─ profile "desktop": SSH backend ──────────────┼──► RTX 3060 desktop (when repaired)
 │   │                                               │    `agent` account; mini model
 │   │                                               │    server for cheap children
 │   └─ ask-claude (gated tool) ── your OK ──────────┼──► Claude API (on call)
 │ n8n (workflows/webhooks)   memory store (later)   │
 └───────────────────────────────────────────────────┘
```

## Role per machine
| Machine | Role | Runs | Why |
|---|---|---|---|
| **MS-S1 MAX** | Workhorse **and** coordinator host | vLLM, Hermes gateway, n8n, later the memory store and nightly jobs | Always on with 128 GB. A coordinator on the laptop would stop whenever the laptop sleeps. |
| **Laptop** (Windows) | **Terminal**, plus your Claude Code | Tailscale, SSH, **Hermes Desktop** (native Windows) connected to the box, Claude Code, VS Code Remote-SSH | Nothing that must stay on runs here. |
| **Desktop** (RTX 3060, down) | **Worker**, when repaired | Linux, an `agent` account Hermes reaches over SSH, and a small model server (8–12 GB VRAM: 7–14B at 4-bit) for cheap child tasks or CUDA-only tools | Adds a second, CUDA worker. It does **not** add memory to the box (D-015). |
| **VPS** | **Not needed now** | — | Tailscale already gives remote access to the box. A VPS would be a second place your data lives (REQ-03) and costs money every month. Revisit only for an always-on watcher outside the home. |
| **Raspberry Pi** | Optional LAN watchdog | ping and alert | R30 |
| **Galaxy S21** (spare) | **Watchdog + alert relay**, preferred over the Pi | Termux: a ping loop that checks the box and router; texts or pushes you over cellular when home power or internet is down. Optional: hosts the Signal bot's number | Battery = UPS, cellular = an outside path. Not a second coordinator (one brain only) |
| **Galaxy S23+** | Your daily phone: client only | Tailscale, SSH app, chat app; approve `claude-gate` requests | Never reflashed |
| **Even Realities G2** (owner's app, Conversate-like) | **Heads-up client** | Owner's Even Hub web app on the S23+ → over Tailscale → the box: local speech-to-text + vLLM (or Hermes's API server, R31) → short text back to the 576 × 288 display | Private conversations stay on local models. Open questions on mic audio and web-view networking are in R33 |
| **Archer BE800** | Main router (after the swap) | Wi-Fi 7 for the house; 10G port for the box | Staged first, swapped later (R30) |

**"Orchestrate from the laptop, VPS or desktop"** means each of those machines **attaches** to the one Hermes gateway on the box. Work keeps running when you close the window (R31). There is never a second coordinator, so there's no split brain.

## How "ask me first" is enforced (REQ-03 hook)
Hermes has no built-in "approve before sending to a provider" switch (R31). So:
1. Hermes's main model **and** its delegated children point only at local endpoints (vLLM; later the desktop). **No Anthropic key is stored in Hermes.**
2. Claude is reached through **one tool**, `ask-claude`:
   - it shows you the exact outgoing text (terminal or phone);
   - it sends only after you approve;
   - it logs what left the house.

   This tool is the stub of the **governance supervisor** the owner will build.
3. The Anthropic key lives in a **root-only file** that `agent` can't read. The owner's `claude-gate` command (B04 P12) is the only thing that uses it.
   - **Don't add `agent` to the `docker` group.** Docker group membership is root-equivalent and would let the agent read the key.
   - A container sandbox with egress isolation (R31) comes later, with rootless Docker.
4. `approvals.mode: manual` to start, so every flagged command waits for you. Move to `smart` after a week of clean runs.

## Access levels (owner asked for admin on the desktop)
| Account | Where | Power |
|---|---|---|
| your admin user | box and desktop | full sudo; **you** only, SSH key + Tailscale |
| `agent` | box | non-admin; **not** in the `docker` group; no sudo |
| `agent` | desktop | non-admin; **sudo only for a short allowlist** (e.g. restart its model service, `apt upgrade`), set in `/etc/sudoers.d/agent` |

Giving the agent unrestricted admin on another machine is the one change that turns a bad model reply into a wiped machine. Widen access only once the gate and logs exist.

## Changes to earlier notes
- **REQ-01** changes from "Claude orchestrates" to "Hermes coordinates locally; Claude is on call, gated by you" (`_config/requirements.md`).
- **E11** (orchestrator round trip): tested as **Hermes → local child agents**, plus **Hermes → ask-claude → Claude**, with your approval in the loop.
- M11's diagram stays valid for the data stores. Only the top box changes from Claude to Hermes.
