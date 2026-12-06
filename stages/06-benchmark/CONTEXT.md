# Stage 06: Benchmark

**Job:** measure, on our own machines, the claims that decisions depend on. Results are the only "ours"-labeled numbers in the repo.

## Experiments
| ID | Question | Machine(s) | Decides |
|---|---|---|---|
| E1 | InferSSD vs colibri vs llama.cpp, same GGUF, 4k prompt: prefill + decode | desktop node (later: 128 GB box) | which engine plays which role |
| E2 | Critic latency: 4k-token draft → verdict, end to end | desktop node | whether the critic loop (M04) is practical; whether to upgrade the GPU |
| E3 | Gate quality: System One probability vs critic verdict on ~200 drafts | desktop + laptop | how often the critic must run |
| E4 | Drafter speed: Qwen3.6-35B (laptop) vs Qwen3.8-Flash-Next (desktop w/ RAM) | both | whether a 128 GB box is needed for the drafter |
| **E5** | **Local MoE training works?** bf16 LoRA steps on Qwen3-30B-A3B / Qwen3.6-35B-A3B: step time, peak memory, loss vs CPU reference (catches silent gfx1151 errors) | 128 GB box (within the return window) | keep or return (D-009) |
| E6 | GGUF round-trip: LoRA → merge → GGUF → quantize → loads and answers in colibri and InferSSD | 128 GB box | M07 deploy step works |
| **E8** | **InferSSD expert tiering on the 128 GB box:** ROCm tier vs Vulkan, DeepSeek-V4.1-Flash (smallest GGUF first) and Qwen3.8-Flash-Next. Record decode/prefill and `ssd.place.layer` cache results (hit rate, bytes, wait vs compute); check the M09 hit-rate estimate; **topic-switch test** (same model, 5 unrelated prompts in a row: tok/s and hit rate per prompt, cf. 15 → 3–4 tok/s in R16); SSD GB/s with and without aligned expert packs; **SSD bytes read per hour + SMART wear counters (feeds the R27 wear budget)**; same-prompt CPU comparison for correctness | 128 GB box (within the return window) | keep/return together with E5; critic viability |
| **E9** | **Training-while-you-sleep on the laptop, now:** HomoHabilis kit, Claude Opus 5.5 via Claude Code. (a) Exp 8 check (base vs published edit, ~1 h, no API); (b) Exp 9 company-facts edit on Qwen3.5-0.8B/4B; run the shapor control (thinking off) | laptop (RTX 4070 8 GB) | whether WSP works for us before buying anything |
| **E10** | **WSP edit on a 30B-A3B MoE:** weights in RAM, forward passes via llama.cpp/vLLM, edit search limited to experts from `.coli_usage`; gate on held-out + safety | 128 GB box | whether the nightly loop scales to MoE; replaces E5 as the key test |
| E11 | Coordinator round trip (M13): **Hermes** on the box splits a coding task across ≥ 3 `delegate_task` children on the local vLLM and merges a correct result; then one **ask-claude** call goes out **only after the owner approves**, and is logged | brain box | REQ-01/03/04 |
| E12 | Memory recall: ingest a test corpus, then measure retrieval precision + latency; check facts survive a restart | brain box + NAS | REQ-02a |
| E13 | Home control: agent turns a light on via the HA MCP server; voice turn via Wyoming within ~4 s | HA box | REQ-09 |
| **E14** | **6–8 concurrent agents on vLLM (ROCm):** aggregate and per-agent tok/s, TTFT, outputs verified (no HIP multi-slot corruption), memory headroom | brain box (return window) | REQ-05; phase-3 trigger |
| E15 | 24/7 + VPN: pull the power, check auto-recovery; external port scan shows nothing open; reachable over Tailscale from the phone | all | REQ-07/08 |
| **E16** | **Qwen4-35B-A3B vs our Qwen3.6 heretic:** same frozen task set (tool call, coding + tests, Q&A, refusals, long-context recall), llama.cpp Vulkan Q4_K_M/Q6_K first (R35); pp/tg tok/s, with/without MTP; then vLLM if a gfx1151 image supports it | brain box (after P14) | main-model choice (M14) |
| E17 | Model pipeline smoke test (M14 §4): fetch → verify → stage → eval → approve → promote → forced failure → auto-rollback | brain box | B06 works |
| E18 | Docker Sandboxes for the agent account (R37): install sbx (.deb, ubuntu2604), agent account in `kvm` only; a sandbox reaches `local-main` via host.docker.internal:8000 with a Locked Down policy; it cannot read the agent's home, the gate key or the host network; Hermes delegates a code-run task into it | brain box (after P12) | D-033 |
| E7 | `.coli_usage` expert counts vs ESFT gate-score relevance on the same task prompts | 128 GB box | whether telemetry is a valid expert selector (M07) |

## Record format (append to `output/results-log.md`)
`date · machine · engine@commit · model+quant · prompt tokens · prefill tok/s · decode tok/s · notes`

## Feedback
A result that contradicts an R-note or a vendor number becomes a new R-note, and decision is revisited.
