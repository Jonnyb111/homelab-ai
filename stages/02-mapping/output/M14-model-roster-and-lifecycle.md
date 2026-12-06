# M14: Model roster, routing, and the model lifecycle (how new models get onto the box)
Sources: R31 (Hermes delegation, per-child models), R19/R20 (vLLM concurrency, OpenAI-compatible endpoints), R35 (Qwen4-35B-A3B), R27 (memory-resident 24/7 work), M10 (nightly loop + frozen eval), M13 (roles, approval rule). Written 2026-12-06 after B04 P10.

## 1. One model now, a roster later
Today section9 serves **one** model on vLLM: the heretic Qwen3.6-35B-A3B in BF16 (71.9 GB weights + ~36 GB KV ≈ 108 GB of the ~120 GB GPU pool), served as `qwen3.6-local`. It measured **6.3 tok/s per stream at 8 streams**, below REQ-05 (06-benchmark E14).

Target roster after the keep/return decision (B04 P14), once the main model is 4-bit (~20–36 GB):
| Role | Candidate | Engine | Memory (approx.) | Who calls it |
|---|---|---|---|---|
| **Main** (coordinator + helpers) | Qwen3.6-35B-A3B 4-bit now; **Qwen4-35B-A3B** if it wins E16 | vLLM (concurrency) or llama.cpp | 20–36 GB + KV | Hermes parent + `delegate_task` children |
| **Specialist** (coding or vision) | picked by eval | vLLM 2nd instance or llama.cpp | 15–35 GB | Hermes `delegation.model_map` per task type |
| **Embeddings** (memory/RAG, REQ-02a) | small embedding model | llama.cpp / TEI | 1–2 GB | memory service |
| **Night jobs** (M10 weight edits) | 30B-A3B specialist in RAM | own process, nights only | ~60 GB | nightly loop |
| **Giant model** (rare, SSD-streamed) | colibri/InferSSD | own queue | expert cache | on request (R27) |
| **Claude** | via `ask-claude` gate | API | — | only after owner approval |

### Update 2026-12-06: roster after the Qwen4 switch (B04 P9b)
`local-main` = Qwen4-35B-A3B Q8_0 on llama.cpp (R35) already covers **chat, tool calls, coding, vision (image + video via mmproj) and long context**, so the "Specialist" row becomes optional (add only if E16-style evals show a gap). Per requirement:
| Need | Covered by `local-main`? | Extra piece |
|---|---|---|
| Agents, code, home control (REQ-01/04) | yes | — |
| 6+ concurrent agents (REQ-05) | yes, by raising `--parallel` 4 → 8 (smaller context per slot); re-run the parallel test | no new model |
| Memory/knowledge store (REQ-02a) | no | **embedding model** (small, ~1 GB) as `local-embed`, optional reranker |
| Voice: Home Assistant, glasses app (REQ-09, R33) | no | **speech-to-text** (Whisper-class) + **text-to-speech** (Piper-class); CPU is enough |
| Big model (REQ-02b) | no | colibri on demand (R07), not resident |
| Training while you sleep (REQ-13) | not as is: Qwen4 BF16 (113.6 GB) doesn't fit beside it | night-only edit target, chosen in E10 (e.g. the parked Qwen3.6 BF16, 71.9 GB) |

## 2. The orchestration on top
- **Hermes is the router.** The parent session decides what to do; `delegate_task` spawns up to 10 children; each child can use a different model (`delegation.model` / `model_map` / `profile_routes`, R31). So "send coding to the coding model, quick lookups to the main model, hard review to Claude (gated)" is configuration, not new software.
- **n8n** handles scheduled and event-driven flows (webhooks, timers) and calls either vLLM directly or Hermes's API server (`:8642`).
- **Stable names:** every client (Hermes, n8n, nod, T3) calls **role names**, not model names: today `qwen3.6-local`; proposed going forward: `local-main`, `local-coder`, `local-embed`. Swapping the model behind a name needs no client changes. (Renaming once from `qwen3.6-local` to `local-main` is a one-time client update; do it during the first promotion.)

## 3. The model lifecycle today (all manual)
1. Find a model (owner or Claude reads HF / news).
2. Download (`curl` / HF cache) and **verify the published SHA-256** (B04 P7).
3. Stop the old container, start the new one with the right flags (parsers differ per family: Qwen3.6 `qwen3_coder`/`qwen3`, Qwen4 `qwen4`/`qwen4`, R35).
4. Run the gates by hand: tool call, 8 parallel streams identical, throughput (E14), quality check.
5. Log results in `06-benchmark/output/results-log.md`; update B04 and CLAUDE.md.
6. No automatic rollback; the old command lives in B04.

## 4. Proposed automation (design; build after P14)
A pipeline with one **human gate at promotion**, the same pattern as `claude-gate` (REQ-03):

```
WATCH ──▶ FETCH+VERIFY ──▶ STAGE ──▶ EVAL ──▶ [OWNER APPROVES] ──▶ PROMOTE ──▶ WATCH-AFTER ──▶ RETIRE
 n8n       model-fetch       night      frozen     claude-gate-style    swap role     auto-rollback   delete old
 weekly    (admin)           window     suite      prompt / phone       name          on failure      after 7 days
```
| Step | What runs | Automated? |
|---|---|---|
| **Watch** | n8n weekly workflow: HF API for a watchlist (Qwen org, ggml-org, unsloth, chosen uploaders), plus new kyuz0 image tags and llama.cpp releases; posts a short digest to the owner via Hermes | Yes (read-only) |
| **Fetch + verify** | `model-fetch <repo> <file>` (admin script): download to `~/models/staging`, check size + SHA-256 against the HF API, refuse on mismatch or unknown publisher | Yes after the owner picks "try it" |
| **Stage** | Launch the candidate on a **staging port (8001)**. While the main model is BF16 (108 GB) there is no room, so staging runs in a **night window** (main paused, Hermes told "local model in maintenance") until the main model is 4-bit | Yes, scheduled |
| **Eval** | Frozen suite: tool-call check, 8-stream correctness, tok/s (E14 method), a fixed task set (coding: fib/primes + tests; Q&A; refusal/safety prompts; long-context recall), scored automatically; results **appended to results-log** with model hash + engine version | Yes |
| **Approve** | A report "candidate vs champion" lands on the phone/laptop; owner answers y/n (`model-gate`, same shape as `claude-gate`) | **No: human** |
| **Promote** | Write the new model into the role's compose/env file, restart that container, re-run the smoke test; the previous config is kept as `previous` | Yes after approval |
| **Watch-after** | 24 h: error rate, GPU resets in `dmesg`, latency; **auto-rollback** to `previous` if the smoke test fails or GPU errors appear | Yes |
| **Retire** | Delete the old weights after 7 days unless pinned | Yes |

Guardrails:
- **The agent account never runs this.** Download/launch needs Docker (admin-only, M13). Hermes may *propose* a candidate (via a request file, like `ask-claude`), never launch one.
- Every promotion and rollback is logged (results-log + a `/var/log/model-gate.log`).
- The eval set is **frozen** (versioned in the repo) so scores are comparable over time; M10's nightly loop uses the same set.
- Disk: models on the 2 TB drive; keep at most champion + previous + one candidate per role.

## 5. Where it goes in the plan
- **Now (P11–P14):** keep one model; finish setup and the keep/return decision.
- **Right after P14:** E16 (Qwen4 trial, manual, llama.cpp), 4-bit switch, re-run E14.
- **Then:** build the pipeline as **B06** (scripts + compose files + n8n workflow), smoke-tested by E17.
