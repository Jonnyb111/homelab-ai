# Decision log

| ID | Date | Decision | Status | Why | Revisit when |
|---|---|---|---|---|---|
| D-001 | 2026-11-27 | Organize the project with ICM (numbered stages, CONTEXT.md contracts) | Accepted (owner) | Traceable research tree | — |
| D-002 | 2026-11-27 | ~~Buy BF deal now vs. prove on the desktop first~~ | **Superseded by D-009** | Desktop is down; budget rule changed | — |
| D-003 | 2026-11-27 | Use InferSSD and colibri side by side | Proposed | Complementary strengths (R07, R08) | After E1 |
| D-004 | 2026-11-27 | Don't buy WiCi One hardware; replicate it with DIY + LAN API | Proposed | Same GPUs cheaper; unverified claims; no refund terms (R09) | Independent reviews ship |
| D-005 | 2026-11-27 | Minimum 128 GB unified memory for the main box | Proposed (strengthened) | Local bf16 LoRA of a 30B-A3B MoE needs ~63–69 GB (R11) | If MoE QLoRA becomes reliable |
| D-006 | 2026-11-27 | **Training is local-only** | Accepted (owner) | Owner requirement | — |
| D-007 | 2026-11-27 | **Claude is the interactive front end**; the harness runs locally (Agent SDK / Claude Code) | Accepted (owner); harness choice proposed | API MCP connector can't reach the LAN (R12) | — |
| D-008 | 2026-11-27 | **Main purchase ≤ $3,000, financed** | Accepted (owner) | Owner budget | — |
| D-009 | 2026-11-27 | Main purchase = 128 GB Strix Halo ≤ $3k, bought with a return window; E5 decides keep/return | Proposed | M08 | After E5 |
| D-011 | 2026-11-27 | **WiCi software yes (InferSSD tiering + Multitask-Scheduler idea); WiCi One hardware deferred** | Proposed | Small expert cache (16 GB VRAM + ~8 GB RAM inferred), **1 TB SSD**, **no local training**, gated SDK, coding-agent path "in development", vendor-only benchmarks (M09). Even at the BF price of **$2,699** (M08 option E) | WiCi publishes the RAM spec, independent benchmarks, refund terms, coding-agent endpoint; **or the owner adds "wireless GPU for laptop apps/games" as a goal** (then buy it as a second device) |
| D-012 | 2026-11-27 | Main box = **ACEMAGIC M1A PRO+ 128 GB, no SSD, $2,999** (+ own NVMe); fallback ONEXStation 128 GB/1 TB $3,199 | Proposed (owner asked to refine with current searches) | Only 128 GB box under the cap in live store data (R13) | If it sells out / ship date is too late |
| D-013 | 2026-11-27 | **Primary model-correction path = nightly Weight-Space Programming by Claude (M10)**; gradient LoRA / new low-rank expert = fallback | Proposed (owner defined "training" as this research) | Needs RAM + inference, not a ROCm training stack; Claude is already the front end; company-facts results (R17) | After E9 (laptop) and E10 (MoE) |
| D-014 | 2026-11-27 | Owner shortlist: WiCi One 5060 Ti ($2,699) vs AMD Ryzen AI Halo Dev Platform ($3,999.99 list). Proposed: **Halo**, if the owner accepts going over the cap (or the cart price is ~$3,399) | Proposed | Halo meets every goal (nightly weight edits on a 30B MoE, local training, ~100 GB expert cache); WiCi meets only the wireless and small-model goals (M08 E/F) | Cart price; owner's cap decision |
| D-015 | 2026-11-27 | **Halo + WiCi doesn't extend the Halo's memory.** Pair them only as brain + helper, and only if the wireless GPU for laptop apps/games becomes a goal. For more memory, consider 2× 128 GB Strix Halo pooled over a wired link | Proposed | No memory pooling over a network; Halo + WiCi = $6,699, close to a DGX Spark (M08 combo) | Wireless GPU becomes a goal |
| D-016 | 2026-11-28 | **Requirements baseline** = `_config/requirements.md` (REQ-01…13) | Accepted (owner answers) | Owner Q&A 2026-11-28 | Requirement changes |
| D-017 | 2026-11-28 | **Phased build** (M12): P0 laptop experiments → P1 128 GB brain box ≤ $3k → P2 NAS + HA + UPS → P3 second node only if E14 shows contention | Proposed | REQ-05/06/11/12 | After E14 |
| D-018 | 2026-11-28 | **vLLM is the concurrent serving engine**; colibri/InferSSD handle giant-model jobs in their own queue; avoid llama.cpp HIP multi-slot until PR #27311 | Proposed | R19 | When PR #27311 lands |
| D-019 | 2026-11-28 | Phase-1 box = **ACEMAGIC M1A PRO+ 128 GB, bought direct from acemagic.com** (warranty), paid via PayPal Pay Monthly if offered, vetted with B02; **or** the AMD Halo **only at MSRP ($3,999.99, Micro Center)**, never at reseller markup | Proposed | R25: positive reviews; 2024 malware incident mitigated by a clean Linux install; 30-day returns from the order date | After the week-one tests |
| D-010 | 2026-11-27 | Retrain a 30B-A3B specialist, not the 177B daily driver | Proposed | Memory limits (M07) | New methods / more memory |
