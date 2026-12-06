# CLAUDE.md: Layer 0 ("Where am I?")

This is **homelab-ai**: a research → decision → build workspace for a home AI lab. It is organized with
Jake Van Clief's **Interpretable Context Methodology (ICM)**
([paper](https://arxiv.org/abs/2603.16021), [reference repo](https://github.com/RinDig/Interpretable-Context-Methodology)):
numbered stage folders, a `CONTEXT.md` contract per stage, plain-markdown handoffs through `output/` folders.

## Goal
A personal "Jarvis": **Claude** as the interactive front end, local MoE inference ([colibri](https://github.com/Jonnyb111/colibri) + InferSSD)
for sub-model and long actions, and **local self-review retraining** of a MoE specialist. Main purchase: **MS-S1 MAX 128 GB, $3,599.99, 0% Affirm** (D-025; the ≤ $3,000 cap was exceeded by owner choice).
**Now:** Hermes Agent on the box coordinates, Claude is on call behind an approval gate (D-027); Ubuntu Server 26.04.1 only (D-028); setup runbook B04.

## Map
```
homelab-ai/
├── CLAUDE.md                 L0  where am I (this file)
├── CONTEXT.md                L1  task routing: which stage handles what
├── README.md                     human overview + current recommendation pointer
├── _config/                  L3  stable facts: owner profile, conventions
├── shared/                   L3  glossary, cross-stage resources
├── setup/questionnaire.md        open questions for the owner
└── stages/
    ├── 01-research/          gather facts, one note per topic  → output/R##-*.md + INDEX.md (research tree)
    ├── 02-mapping/           map facts onto our goals/hardware → output/M##-*.md
    ├── 03-budget/            price the options                 → output/budget.md
    ├── 04-decision/          decide and record why             → output/recommendation.md, decision-log.md
    ├── 05-build/             bring-up runbooks per machine     → output/B##-*.md
    └── 06-benchmark/         measure, compare, feed back       → output/results-log.md
```

## Rules
1. Read `CONTEXT.md` next, then only the stage `CONTEXT.md` for the task at hand. Don't load everything.
2. Every fact has **one canonical home** (usually an R-note). Other files link to it rather than copying it.
3. References point **one way, downstream**: research ← mapping ← budget ← decision. Upstream notes never cite downstream ones.
4. Prices and benchmarks are **snapshots**: always record the date and source link (see `_config/conventions.md`).
5. Vendor benchmarks are labeled *vendor*; our own measurements live only in `06-benchmark`.
6. Never commit device IDs, product keys, credentials or personal data.

## Current status (update on every session)
- 2026-11-27 (session 2): Owner answered Q1–Q10 (local-only MoE retraining, ≤$3k financed, Claude front end, Jarvis).
  Added research R07–R13 and mapping M06–M08; the recommendation now points to a 128 GB Strix Halo ≤ $3k with a return window, gated by E5.
  Next: sync the colibri fork (984 commits behind), buy the box, run E5/E6. The desktop is down (specs deferred).
- 2026-11-27: Pushed to GitHub: https://github.com/Jonnyb111/homelab-ai
- 2026-11-27 (session 3): WiCi data-path analysis. R14 (InferSSD tiers), R15 (dev portal + arXiv paper), M09, E8, D-011.
  Cloud environment "homelab-ai" allows developer.wici.ai, wici.ai, arxiv.org.
  R16: NetworkChuck transcript checked claim by claim; M09 adds Strix Halo counterweights (PCIe 4.0 SSD, iGPU) and E8 adds a topic-switch test.
  WiCi One 5060 Ti BF price checked on wici.ai: $2,699 ($3,499 − $800), 1 TB, Core 3 100U, RAM unpublished. M08 option E; D-011 still deferred.
  CORRECTION: the ONEXStation $2,999 was an April launch price; 128 GB boxes are ~$3,199–3,299 now (over the cap), so D-012 is open.
  Live store prices (Shopify JSON): ACEMAGIC M1A PRO+ 128 GB, no SSD = $2,999, in stock, now the pick (D-012). The homelab-ai environment now has UNRESTRICTED network access (owner request).
  "Training" = training while you sleep: R17 (Weight-Space Programming), R18 (sleep consolidation), M10 nightly loop (primary, D-013), E9 (laptop, now), E10 (30B MoE).
  Owner shortlist: WiCi One vs AMD Ryzen AI Halo Dev Platform (Amazon B0H5RNZ43D, $3,999.99 list). M08 option F; D-014 proposes Halo.
  Owner asked about 2× WiCi One: no multi-box pooling in WiCi; $5,398; not recommended (M08 E×2).
  Owner asked Halo + WiCi: no memory pooling; roles split only; $6,699 (M08 combo, D-015).
- 2026-11-28 (session 4): Requirements refined (`_config/requirements.md`, D-016). Research R19–R24 (concurrency, orchestration, memory, NAS, Home Assistant, VPN), M11 architecture, M12 phases/costs, D-017/D-018, E11–E15.
  R25 vendor vetting: AMD Halo $4,700 = reseller markup (MSRP $3,999.99); ACEMAGIC OK if bought direct + clean Linux install (2024 malware incident); B02 checklist; D-019.
  Minisforum MS-S1 MAX 64 GB (Micro Center $2,599.99–2,999.99): rejected, 64 GB soldered < 128 GB need (M08 option G, D-020).
  AMD Halo Windows 11 Pro SKU (Micro Center 711962): same hardware/price as Linux SKU; prefer Linux SKU (R25).
  NIMO Mini 395 128 GB: $3,499.99+ on nimopc.com (Amazon B0H9R6V66F price unknown); fits specs, $500 over ACEMAGIC (R13).
  R26 wider sweep: no better platform at budget; ACEMAGIC stays the pick.
  Refurbished Beelink GTR9 Pro on eBay (206697600813, the owner's original listing): comparable to ACEMAGIC if price ≤ ~$3,300 with returns + warranty (R13).
  Distributed inference: ACEMAGIC 2×2.5GbE + USB4 + 3 M.2 slots vs Beelink 2×10GbE; both can cluster (USB4 point-to-point or an M.2 10GbE adapter on ACEMAGIC); phase-3 concern only (R13).
  Owner asked 2× ACEMAGIC: the second variant is the Intel i9 + RTX 5060 32 GB box ($1,399); optional phase-2 CUDA media worker, overlaps the laptop (M12).
  Owner asked laptop + WiCi + ACEMAGIC: WiCi adds no laptop memory; laptop agents use the ACEMAGIC over LAN; $5,998 = 2× ACEMAGIC 128 GB (M08 combo).
  R27 WiCi 800B article: SSD read-disturb wear → run 24/7 work on memory-resident models; giant SSD-streamed models only when needed; 4 TB TLC model drive as a consumable (M09 3c).
  F9A PRO 495 192 GB ($6,499 pre-order): capacity not speed; not worth 2× price (M08 option H, D-021).
  MS-S1 MAX 128 GB on Amazon ($3,959): same speed as ACEMAGIC, better I/O, +$660; alternative, not default (M08 G2, D-022).
  R28 Kai 256 GB video: bits > GB; Strix pair mostly buys memory (USB4 ~9.2 Gbps real); hybrid 3090 + DDR4 EPYC ~$6k = phase-3 giant-model option (M12, D-023).
- 2026-11-29: Owner can't pay for ACEMAGIC directly. R13 adds 128 GB boxes with pay-over-time: Best Buy NIMO 2 TB $2,799 / GEEKOM $2,999 (12-mo card financing, Marketplace caveat), Newegg Bosgame $2,999, Klarna/Affirm virtual cards.
  GMKtec EVO-X3 128 GB: $3,799.99 (2 TB) / $3,999.99 (4 TB); same chip, 1 × 2.5GbE, OCuLink, 7-day returns; worse value than the NIMO at Best Buy ($2,799) (R13).
  Owner: NIMO at Best Buy is now ~$3,800 (the $2,799 was stale), MS-S1 MAX ~$4k. Live: ACEMAGIC still $2,999/$3,299 with a PayPal installments button; Bosgame US out of stock (R13).
  Affirm check: yes at Micro Center (AMD Halo $3,999.99, "0% APR or from $130/mo", pickup only), Minisforum direct (MS-S1 MAX $3,959), GMKtec (EVO-X3 $3,799.99); no at ACEMAGIC (PayPal only) or NIMO (R13).
- 2026-11-30: D-024: Affirm pick = AMD Halo at Micro Center (if 0% APR + pickup) else MS-S1 MAX direct from Minisforum ($3,959).
  Weak-yen check (¥159.54/USD): JP prices for the same boxes ≈ US prices or higher with 10% tax; import duty, no warranty/returns/financing → not cheaper (R13).
  R25: AMD Halo vs MS-S1 MAX 128 GB review comparison (same speed; Halo = preinstalled AMD stack + Micro Center 0% Affirm + in-person returns; MS-S1 = more I/O, 2×10GbE, PCIe slot).
  Owner found MS-S1 MAX 128 GB at Micro Center (702314): $3,599.99, 0% APR Affirm, pickup → D-025 supersedes D-024 (now the pick over the AMD Halo).
  R20: Hermes Agent + n8n work with the box via a local OpenAI-compatible endpoint (vLLM/Ollama); AMD ROCm has a Hermes Agent guide; n8n Ollama node lacks tools → use the OpenAI Chat Model node.
  Cyber Monday re-check 05:03 UTC: no price changes; ACEMAGIC code M1APRO395 = −$200 (no Affirm); Micro Center MS-S1 MAX 128 GB $3,599.99 0% Affirm remains the pick (R13).
  Re-check 14:59 UTC: no price changes; Minisforum code MSBFCM100 (−3% ≥ $2,500) → ~$3,840, still above Micro Center $3,599.99 (R13).
  Shipped option: Minisforum direct MS-S1 MAX 128 GB $3,959 (~$3,840 w/ MSBFCM100), Affirm, 30-day returns per US policy (confirm); GMKtec EVO-X2 $3,649.99 has 7-day/15% restocking; Newegg Halo out of stock (R13).
  R29 bring-up facts + B04 runbook (MS-S1 MAX: store → BIOS → Ubuntu 26.04 → 120 GB GTT → containers → model → vLLM → services → Hermes → n8n → Claude round trip → 24/7 → keep/return), gates per phase.
- 2026-12-02: Owner inventory: Google Fiber, Archer BE800 (unused), Cat 8 cable, 2014 Raspberry Pi, down RTX 3060 desktop. R30 (BE800 2×10G + 4×2.5G; own router on Google Fiber 1/2 Gig; Pi can't run HA), D-026 (BE800 = main router, box on the 10G LAN port, swap before pickup), B04 P-1 (laptop + network prep before pickup), owner-profile + questionnaire Q6–Q7.
- 2026-12-02 (later): **Box picked up**; spare monitor, keyboard and mouse on hand. Owner: **Hermes = local coordinator, Claude on call behind an approval gate**; laptop = terminal; desktop = SSH worker; no VPS for now. R31 (Hermes features), M13 (roles + topology), D-027, REQ-01 updated, E11 redefined, B04 P10 (coordinator settings, delegation test) + P12 (ask-claude/claude-gate tested in a simulation; through-Claude route), questionnaire Q8–Q11.
- 2026-12-02 (later): Phones added: S23+ = daily phone (client only), spare S21 = watchdog/alert relay (battery + cellular; Hermes runs in Termux on aarch64; can hold the Signal-bot number) (R30, M13, owner-profile). Owner is clearing the desk to start B04 P1.
- 2026-12-02 (later): R32 Hermes beginner video (Metics Media) reviewed: our plan already covers always-on/separate/reachable + approvals; added B04 P10b (coordinator quality check, Desktop remote gateway over Tailscale, /sethome, /new, separate agent accounts, cron paused + pinned model, backups, Kanban later).
- 2026-12-02 (later): Owner in BIOS, Ubuntu USB being written (Rufus: GPT/UEFI, DD mode; ubuntu-26.04.1-live-server-amd64.iso, SHA-256 in R29). D-028: Ubuntu Server only, no dual boot/WSL. Synced stale files to the current choices: recommendation.md rewritten, options-layout.html (artifact) shows the bought MS-S1 MAX, README, budget, M12 phase 1, B02 marked superseded, B04 P-1/P3 exact ISO + Rufus settings.
- 2026-12-02 (later): Lab map page `stages/04-decision/output/homelab-map.html` (artifact A9Vy7cdK98qjXSvqu65bkp): system diagram, setup track P-1…P14 (P2 = now), phases after setup, research desk (researched / queued / waiting on owner). Update it as steps pass.
- 2026-12-02 (later): Owner powering on. B04 P3 now has screen-by-screen Ubuntu Server installer answers (BIOS first; Ethernet in on the current router; LVM, no LUKS; grow ubuntu-lv to full disk; OpenSSH + GitHub key; no snaps). New B05 (BE800: Stage A reset/config with house untouched, Stage B swap day; D-029). Even Realities G2 glasses + owner's Conversate-like app on local models: R33, M13 row, owner-profile, Q12. Map page updated.
- 2026-12-03: Owner: BIOS menus don't match B04 P2's labels → P2 deferred (AC power-on before P9; lower graphics memory only if free -g ≪ 120 GB); going straight to P3 Ubuntu install.
- 2026-12-03 (later): P3 done (per owner's side chat); starting B04 P4. P4 step 3 notes the Google router reservation (Google Home app) and 1000 Mb/s link until swap day.
- 2026-12-03 (later): Gate P4 passed (owner): SSH over LAN + Tailscale, ufw, password login off. Next: P5 pre-check (free -g / firmware VRAM) then amd-ttm 120 GB.
- 2026-12-03 (later): Gate P5 passed: TTM pages_limit 31457280 (120 GB), system memory 121.21 GB (firmware carve-out small, no BIOS change needed), /dev/kfd present, video+render groups. Next: P6 Docker + GPU images (tags verified on Docker Hub).
- 2026-12-03 (later): Gate P6 passed: rocminfo gfx1151 (Radeon 8060S), rocm-smi OK, Vulkan RADV sees 124,928 MiB. Next: P7 first model (unsloth Qwen3.6-35B-A3B UD-Q4_K_M, 22.1 GB).
- 2026-12-03 (later): Owner picked llmfan46 Qwen3.6-35B-A3B uncensored-heretic Native-MTP-Preserved Q4_K_M (21.78 GB, published SHA-256 recorded in B04 P7); MTP usable via llama.cpp --spec-type draft-mtp.
- 2026-12-03 (later): Gate P7 passed on owner's qualitative check (fast replies, Q&A correct); llama-bench numbers still to log. Next: P8 vLLM (stock profile first, then heretic BF16 71.9 GB).
- 2026-12-03 (later): P7 numbers logged (results-log): Vulkan pp512 1,615 / tg128 74.2 tok/s; ROCm 1,608 / 67.7 → Vulkan for llama.cpp. In the expected 50–80 range.
- 2026-12-03 (later): P8 = direct vLLM launch (no wizard) with the image's verified Qwen3.6 profile (qwen3_coder tool parser, ROCM_AITER_UNIFIED_ATTN, AITER env off), heretic BF16, served name qwen3.6-local, 16 seqs, 64K ctx. Runway page brain-box-runway.html (artifact TP8NuzjM9iVqmfQEcBoAnb) = P8–P14 commands.
- 2026-12-03 (later): Owner paused before P10 (P8/P9 reported done; gate outputs not yet pasted). Added the linger requirement (sudo loginctl enable-linger agent + XDG_RUNTIME_DIR) to B04 P10 and the runway page (now shows P10 current).
- 2026-12-03 (later): Gates P8 + P9 passed (results-log): vLLM image sha256:f8a7433d662b…, tool call OK, 8/8 parallel streams identical + correct, no GPU errors; back by itself 4 m 10 s after reboot. Kernel 7.0.0-44. Pending: 8-stream throughput numbers. Next: P10 Hermes.
- 2026-12-03 (later): E14 throughput BELOW target: BF16 heretic 8 streams = 50.6 tok/s total, 6.3/stream (target ≥10–15); next try a 4-bit vLLM build + thinking off. R34: S21 light server: US Snapdragon locked (no flashing), Exynos only pre-One UI 8, no LineageOS, pmOS boots only → Termux + Tailscale + Termux:Boot on stock.
- 2026-12-03 (later): Whiteboard 'Jarvis Lab Blueprint' (artifact De5ee6pG3C7Ev6caNZY6Qo): devices → Tailscale → brain box (Hermes, helpers, vLLM, llama.cpp, gate, n8n) → Claude; other machines; setup track; open questions.
- 2026-12-03 (later): Owner installed Hermes Desktop on the laptop. B04 P10 step 6b: Desktop Remote gateway needs 'hermes serve' (port 9119) as agent, bound to the Tailscale IP, basic auth in ~/.hermes/.env, systemd user service; skip Desktop's local provider setup/API keys; no SSH mode with admin.
- 2026-12-04: P10 done per owner: Hermes installed under the agent account (owner's own name for it, not 'agent'), gateway service installed, replies tested from the box and the laptop. Safety checks (id, vLLM log, delegation, Desktop on remote backend) to confirm. Next: P11 n8n.
- 2026-12-04 (later): B04 P10 step 6b done: hermes-serve user service on the Tailscale IP :9119 with basic auth; Hermes Desktop (laptop) signed in over the Remote gateway. Next: the box's model shows in Desktop's model list (hermes model → custom endpoint), then P11 n8n.
- 2026-12-06: P11 not started yet (owner). R35 Qwen4-35B-A3B (released 12-03; BF16 113.6 GB doesn't fit, GGUF Q4_K_M 36 GB; llama.cpp ≥ b12969; parsers qwen4; no side-by-side vs Qwen3.6 → E16, D-030). R36 T3 Code + Hermes forks (upstream ACP first, NateWeav fallback; D-032). M14 model roster + lifecycle automation design (watch → fetch/verify → stage → eval → owner approves → promote → auto-rollback; B06/E17; D-031).
- 2026-12-06 (later): Owner wants Qwen4 now, before P11 → B04 P9b: park vLLM (stopped, not deleted), llama.cpp Vulkan toolbox ≥ b12969, ggml-org Qwen4-35B-A3B Q8_0 (no Q6_K exists; --no-mmap removed), --parallel 4, 256K ctx, role name `local-main`; Hermes repointed; D-030 accepted. P11 n8n runs as the admin account (Docker), model `local-main`.
- 2026-12-06 (later): **Gate P9b passed**: Qwen4-35B-A3B Q8_0 on llama.cpp Vulkan as `local-main`; tool call OK; 4/4 parallel streams identical + correct; single 42.6 tok/s; 4 streams ~21–24 each (~88 aggregate) → meets REQ-05 (3.4× per stream vs vLLM BF16). No GPU errors. Next: Hermes → `local-main` (P9b step 4), then P11.
- 2026-12-06 (later): colibri check (R07 update): fork at v2.2.0 (`e479104`), upstream v2.3.0 + 720 commits (Vulkan hybrid-decode correctness fix); Qwen4-35B-A3B support in open PRs #3263/#3269/#3270 (2026-12-05, unmerged; same qwen4exp arch as Flash-Next; ported from basalt, which is Blackwell-only). Role unchanged (M11/M14): giant-MoE + System One + expert telemetry, single slot, own queue, after P14 via E8; Vulkan only on gfx1151, correctness line required.
- 2026-12-06 (later): **Gate P11 passed** (owner): n8n on section9 via tailscale serve (Serve enabled on the tailnet), test workflow on `local-main`. Owner building workflows. R37 Docker Sandboxes (sbx microVMs; Ubuntu ≥ 24.04 + kvm group, no Engine/docker group; host model via host.docker.internal; AMD GPU not supported) + Docker VMM (Desktop-only) → D-033, E18 (after P12). Next: P12 Claude gate.
- 2026-12-06 (later): Owner pauses P12–P14 to experiment with `local-main`. M14 roster update: Qwen4 covers chat/tools/code/vision/long context; still needed later = embedding model (memory), STT/TTS (voice), colibri (big model), night-only edit target (E10); 6+ agents via --parallel 8, no new model. Keep/return window (P14) still ends ~2026-12-14.
