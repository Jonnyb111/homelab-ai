# M06: "Jarvis" architecture: Claude in front, local hardware behind

Sources: R07, R08, R12, `_config/owner-profile.md`. Status: proposed design.

## Shape
```
 You (voice / chat / phone / laptop)
        │
        ▼
 ┌─────────────────────────────── harness: Claude Agent SDK (or Claude Code), runs LOCALLY ───────────────────────────────┐
 │  Claude (Sonnet 5.5 for chat; Opus 5.5 for hard planning)  ── fast replies, planning, deciding what to hand off           │
 │        │ MCP (stdio, local)                                                                                               │
 │        ├─ local-llm      → colibri /v1/messages or InferSSD /v1 (sub-model actions: drafting, extraction, code edits)      │
 │        ├─ jobs           → queue long actions (overnight critic reviews, giant-model research, builds), returns job IDs  │
 │        ├─ gate           → colibri /v1/systemone (calibrated yes/no: "needs review?", "safe to auto-run?")                │
 │        ├─ brain          → second-brain search/write: this ICM repo + a markdown notes vault + a local embedding index    │
 │        └─ tools          → shell, git, home-lab scripts, the build pipeline                                               │
 └──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
        │ LAN (wired where possible; Tailscale for remote)
        ▼
 Local inference node(s): colibri + InferSSD, the training loop (M07), logs → corrections dataset
```

## Why the harness must run locally
The Messages API's MCP connector only reaches **remote URL** servers (R12), so it can't see the LAN. The Agent SDK or Claude Code runs on your
machine and starts local stdio MCP servers, which can reach the home-lab endpoints.

## Division of labour
| Work | Where | Why |
|---|---|---|
| Conversation, quick answers, planning, choosing tools | Claude | Lowest latency, best reasoning |
| Bulk drafting, extraction, summarizing private data, repetitive code edits | Local model (Qwen3.8-Flash-Next / Qwen3.6 / gpt-oss) | Privacy, no per-token cost |
| Long actions (reviewing a repo, research over thousands of pages) | Local job queue → giant MoE via InferSSD/colibri | Minutes to hours are fine; free |
| Decisions to automate | System One gate | Gives a probability, not prose |
| Learning from mistakes | Local training loop (M07) | Owner requirement: training stays local |

## Cost and latency budget
- Claude front end: ~$15–190/month depending on model and use (R12). Pushing bulk work local is the main cost lever.
- Local endpoints serve **one request at a time** (colibri queue, InferSSD `-np 1`), so the `jobs` tool must serialize work per node.
- Use InferSSD **prefix caches** for the local agent's fixed system prompt (R08) so local sub-calls don't re-read 10–50k tokens each time.

## Machine roles
| Machine | Role |
|---|---|
| Laptop (32 GB, RTX 4070 8 GB) | Runs the harness + Claude; small local model (Qwen3.6-35B-A3B) for offline/quick sub-actions |
| New 128 GB box (M08) | Main local model, giant-model jobs, **training** (M07) |
| RTX 3060 desktop (when it's back up) | Secondary node: System One gate, embeddings, small-MoE CUDA experiments |
| Network | Wired from box to router; spare router/Ubiquiti as a dedicated lab VLAN/AP is optional |

## Security
- Local APIs have weak or no auth (InferSSD none; colibri via `COLI_API_KEY`). Bind them to the LAN/tailnet only, never port-forward them.
- Give the agent's shell tool an allowlist; require confirmation for destructive commands.
