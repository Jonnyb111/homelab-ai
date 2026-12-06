# Research tree

```
Goal: personal "Jarvis" = Claude front end + local MoE inference + LOCAL self-review retraining, main purchase ≤ $3k financed
│
├── Engines (SSD-streaming MoE inference)
│   ├── R01  colibri overview ..................... models, measured speeds, multi-disk, cluster
│   ├── R07  colibri deep dive .................... fork 984 commits behind v2.2.0; Anthropic API; .coli_usage expert counts; no training; gfx1151 HIP warning
│   ├── R04  WiCi / InferSSD overview ............. vendor benchmark vs colibri
│   ├── R08  InferSSD deep dive ................... 0.1.5; one slot; prefix caches for agents; LoRA refused on SSD experts; rig specs
│   └── R14  InferSSD memory hierarchy ............ SSD → RAM cache → VRAM tier; CPU computes misses; prefetch/lookahead; unified memory = one pool
│
├── WiCi hardware
│   ├── R04  WiCi One summary
│   ├── R09  WiCi One deep dive ................... Wi-Fi 7 4×4 320 MHz ~11.5 Gbps; driver/API modes; official: $3,499 − $800 = $2,699 (5060 Ti, 1 TB, Core 3 100U); NetworkChuck video
│   ├── R16  NetworkChuck video, claim by claim ... 4 SSD tricks match InferSSD; ~1 GB/token from SSD; 15→3–4 tok/s on topic switch; park 17 s→4 s
│   ├── R27  WiCi 800B InferSSD article ........... DeepSeek GGUF ~473 GiB (+269 GiB pack); read-disturb SSD wear: heavy 24/7 streaming can wear a TLC drive in months–years
│   └── R15  WiCi dev docs + arXiv paper .......... API path: weights stay on box (SSD Llama + Multitask Scheduler); driver path: CUDA remoting, 33–72% native
│
├── Hardware & prices
│   ├── R02  128 GB boxes ......................... Strix Halo family, Halo Dev, GTR9 Pro, DGX Spark, Mac
│   ├── R03  Kai video ............................ Qwen3.8-Flash-Next on 7 setups; Linux > Windows
│   ├── R06  component prices ..................... 5090, 5060 Ti, 3090, DDR4/5, NVMe
│   ├── R28  Kai: every route to 256 GB ........... bits > GB (2/3/4-bit = 91/95/98.5% match); Strix pair "mostly buys memory" (USB4 ~9.2 Gbps real); 3090 + 256 GB DDR4 EPYC ~$6k = 26 tok/s DeepSeek; API break-even 6–14 yr
│   └── R13  financing + ≤ $3k hardware ........... LIVE: ACEMAGIC M1A PRO+ 128 GB no-SSD $2,999; ONEXStation $3,199; Bosgame $3,099 (US OOS); Affirm/store cards; laptop 32 GB max
│
├── Models & training
│   ├── R05  MoE models for 128 GB
│   ├── R10  self-review training methods ......... ESFT, router variants, Self-Rewarding/DPO, RASET safety warning
│   ├── R17  Weight-Space Programming ............. Claude/Astra edit weights directly (no gradients); Qwen 0.8B loop fix; company facts 96.7% (9B); 8 GB laptop kit
│   ├── R18  sleep-phase consolidation ............ Google sleep framework (new low-rank MoE experts + dreaming); Lee et al. SSM fast weights
│   └── R11  local MoE training tooling ........... bf16 LoRA 30B-A3B ≈ 63–69 GB; MoE QLoRA WIP; gfx1151 _grouped_mm risk; GGUF round-trip
│
├── System requirements (2026-11-28)
│   ├── R19  concurrent agent serving ............. vLLM wins at c≥8 on Strix Halo; llama.cpp HIP multi-slot corrupts output; Spark 116–153 tok/s @8
│   ├── R20  orchestrator → local agents .......... Agent SDK subagents + per-subagent MCP; localagents bridge; no job queue (build one)
│   ├── R21  external brain memory ................ Graphiti / mem0 / Letta; Qdrant / LanceDB / pgvector; hot index on NVMe, raw on NAS
│   ├── R22  NAS + RAID ........................... UGREEN DXP4800 Plus 10GbE ~$584–730; 24 TB drives ~$33–36/TB; RAID is not backup
│   ├── R23  home automation ...................... Home Assistant + official MCP server + Wyoming voice
│   ├── R25  vendor vetting + financing ........... ACEMAGIC reviews good; 2024 malware incident → wipe OS; 30-day returns from order date; Halo $4,700 = reseller markup; PayPal Pay Monthly 9.99–35.99%
│   ├── R26  wider platform sweep ................. nothing beats ACEMAGIC at budget; Z13 laptop $2,969.99 w/ ID.me; Mac Studio used $4.2k+; GB10 $5,999+
│   ├── R29  MS-S1 MAX Linux bring-up facts ....... Ubuntu 26.04 = AMD-supported (kernel ≥ 6.18.4); BIOS VRAM 0.5 GB + amd-ttm 120 GB; RTL8127 in r8169; kyuz0 llama.cpp/vLLM containers; Hermes needs ≥64K ctx; Micro Center 15 (+14) day returns
│   ├── R30  home network + spare hardware ........ Archer BE800: 2×10G (one WAN, one LAN) + 4×2.5G; Google Fiber own router OK on 1/2 Gig (bridge mode on 2 Gig); 2014 Pi can't run Home Assistant (32-bit dropped)
│   ├── R31  Hermes as coordinator ................ gateway + many clients (Desktop app on Windows, chat apps, API :8642); delegate_task 10 parallel, per-child model; SSH/Docker backends; approvals smart/manual; no "approve before cloud" switch
│   ├── R32  Hermes beginner video (Metics Media) .. VPS + Nous Portal setup; habits: progressive trust, own agent accounts, cron created paused + pinned model, /new per topic, fallback chain, Kanban + profiles; "better on a flagship model"
│   ├── R33  Even Realities G2 platform ............ Even Hub web apps (TS SDK, simulator, CLI → .ehpk); logic runs on the phone; 576×288 mono display; no camera/speaker; mic access for apps unverified
│   ├── R34  Galaxy S21 as a light server .......... US Snapdragon = locked, no flashing; Exynos only pre-One UI 8; no LineageOS; pmOS boots only → Termux + Tailscale + Termux:Boot on stock
│   ├── R35  Qwen4-35B-A3B ......................... released 2026-12-03; 35B/3B + 20B n-gram + MTP; 1M ctx; Apache-2.0; BF16 113.6 GB (no fit), GGUF Q4_K_M 36 GB; llama.cpp ≥ b12969; vLLM parsers qwen4; no Qwen3.6 side-by-side
│   ├── R36  T3 Code + Hermes forks ................ coding-agent front end, server/client split; upstream generic ACP; NateWeav fork = native Hermes + Windows + Tailscale pairing (verified on Hermes v0.20)
│   ├── R37  Docker Sandboxes (sbx) + Docker VMM ... VMM = Docker Desktop only; sbx = agents in microVMs, Ubuntu ≥ 24.04 + kvm group, no Engine/docker group needed, free locally; host model via host.docker.internal; GPU passthrough NVIDIA-only
│   └── R24  24/7 + private VPN ................... Tailscale (6 users free), Headscale; UPS; ~$18/mo power
│
└── Front end
    └── R12  Claude front, local back ............. model IDs and prices; Agent SDK + local MCP; API MCP connector can't reach LAN; cost estimates
```

| Note | Researched | Provenance | Feeds into |
|---|---|---|---|
| [R01](R01-colibri.md) | 2026-11-26 | direct | M01–M04 |
| [R02](R02-hardware-128gb.md) | 2026-11-26 | second-hand + listings | M03, M08, budget |
| [R03](R03-video-kai-128gb.md) | 2026-11-26 | second-hand (YouTube blocked) | M02, M03, M05, M08 |
| [R04](R04-wici-inferssd.md) | 2026-11-27 | direct (repo) + press | M02–M04 |
| [R05](R05-models-moe.md) | 2026-11-26 | second-hand | M05 |
| [R06](R06-component-prices.md) | 2026-11-27 | second-hand | M02, M03, M08, budget |
| [R07](R07-colibri-deep-dive.md) | 2026-11-27 | direct (git) | M06, M07 |
| [R08](R08-inferssd-deep-dive.md) | 2026-11-27 | direct (repo) | M06, M07 |
| [R09](R09-wici-one-company.md) | 2026-11-27 | direct (price/specs) + press | M03, budget |
| [R10](R10-moe-self-review-training-methods.md) | 2026-11-27 | direct (arXiv) + summaries | M07 |
| [R11](R11-local-moe-training-tooling.md) | 2026-11-27 | second-hand (unsloth.ai blocked) | M07, M08 |
| [R12](R12-claude-front-local-back.md) | 2026-11-27 | direct (API reference) | M06, budget |
| [R13](R13-financing-and-sub-3k-hardware.md) | 2026-11-27 | direct (live store JSON) + second-hand | M08, budget |
| [R14](R14-inferssd-memory-hierarchy.md) | 2026-11-27 | direct (repo) | M09 |
| [R15](R15-wici-dev-docs-and-paper.md) | 2026-11-27 | direct (dev portal + arXiv) | M09 |
| [R17](R17-weight-space-programming.md) | 2026-11-27 | direct | M10 |
| [R18](R18-sleep-phase-consolidation.md) | 2026-11-27 | direct | M10 |
| [R19](R19-concurrent-agent-serving.md) | 2026-11-28 | direct + second-hand | M11, M12 |
| [R20](R20-orchestrator-local-agents.md) | 2026-11-28 | direct + second-hand | M11 |
| [R21](R21-external-brain-memory.md) | 2026-11-28 | second-hand | M11 |
| [R22](R22-nas-raid-storage.md) | 2026-11-28 | second-hand | M12 |
| [R23](R23-home-automation-stack.md) | 2026-11-28 | direct + second-hand | M11 |
| [R24](R24-remote-access-247.md) | 2026-11-28 | second-hand | M11, M12 |
| [R25](R25-vendor-vetting-financing.md) | 2026-11-28 | direct + second-hand | B02, budget |
| [R26](R26-wider-platform-sweep.md) | 2026-11-28 | direct + second-hand | D-019 |
| [R27](R27-inferssd-800b-article.md) | 2026-11-28 | direct (vendor article) | M09 |
| [R28](R28-kai-256gb-routes-video.md) | 2026-11-28 | second-hand (YouTube captions) | M12 phase 3 |
| [R29](R29-ms-s1-max-linux-bring-up-facts.md) | 2026-11-30 | direct (AMD docs, READMEs) + community | B04 |
| [R30](R30-home-network-and-spare-hardware.md) | 2026-12-02 | direct (vendor/ISP pages) + owner inventory | B04 P-1, D-026, owner-profile |
| [R31](R31-hermes-agent-coordinator-features.md) | 2026-12-02 | direct (official docs) | M13, B04 P10 |
| [R33](R33-even-realities-g2-platform.md) | 2026-12-02 | direct (Even Hub docs) + press | M13 |
| [R34](R34-galaxy-s21-as-a-light-server.md) | 2026-12-03 | direct (pmOS wiki, LineageOS list) + community | M13 |
| [R35](R35-qwen4-35b-a3b.md) | 2026-12-06 | direct (HF card/blog, vendor) + second-hand | M14, E16 |
| [R36](R36-t3-code-and-hermes-forks.md) | 2026-12-06 | direct (GitHub READMEs) + second-hand | M14 |
| [R37](R37-docker-sandboxes-and-vmm.md) | 2026-12-06 | direct (Docker docs/blog, sbx releases) + second-hand | D-033, E18 |
| [R32](R32-hermes-beginners-guide-video.md) | 2026-12-02 | second-hand (YouTube captions; sponsored links) | B04 P10b |
| [R16](R16-networkchuck-wici-video-analysis.md) | 2026-11-27 | second-hand (captions) + cross-checked | M09 |

**Research gaps (next R-notes):**
- Any published result of MoE LoRA training succeeding on gfx1151 (none found). E5 fills this with our own data.
- Current Unsloth MoE QLoRA status (verify on unsloth.ai, which was blocked here).
- ONEXStation stock and return policy; vendor-store financing (Affirm/Klarna/PayPal) at OneXPlayer, ACEMAGIC, Bosgame.
- WiCi One refund/deposit terms, **system-RAM spec**, independent (unsponsored) benchmarks after it ships.
- Anthropic terms on using Claude outputs as training labels (R12 policy note).
- Desktop specs (when it's back up).
