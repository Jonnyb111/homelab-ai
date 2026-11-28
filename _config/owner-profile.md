# Owner profile (canonical: update here only)

## Goals
- A personal **"Jarvis"**: Q&A, building, coding, tool calling, second brain, custom assistant.
- **Claude (Anthropic API) is the fast interactive front end**; every sub-model action and long-running action runs **locally** (M06).
- **Model correction = retraining MoE weights under self-review, and training must be LOCAL** (no cloud GPUs) (M07).
- Run colibri (fork Jonnyb111/colibri) and InferSSD. Interested in WiCi-style ways to reach Spark-class inference (M03).
- Research is tracked in an ICM tree with live, dated sources.

## Budget rule
- **Phased** (2026-11-28): phase 1 ≤ $3,000 main purchase, financed; later phases as needs prove out (M12). Small extras may be on top.
- **Running budget $150–400/month** (Claude API + electricity).

## System requirements
See `_config/requirements.md` (REQ-01…13): Claude orchestrator → local agents → external brain (memory + big model + self-improving model);
6+ concurrent agents; 1 TB+ brain; 24/7 + remote via private VPN; NAS with RAID; Home Assistant from scratch; the owner builds the data-governance supervisor.

## Hardware owned (as of 2026-11-27)

### Laptop: Lenovo Legion Pro 5i Gen 8 (16IRX8), main daily machine, Windows 11
| Part | Spec |
|---|---|
| CPU | Intel Core i9-13900HX (8P+16E, 32 threads) |
| RAM | **32 GB** installed (2× DDR5 SO-DIMM; Lenovo's official max is 32 GB) |
| GPU | RTX 4070 Laptop **8 GB** + Intel UHD |
| Storage | 1.82 TB, ~200 GB free; **second M.2 2280 slot is free** |
| Note | The Amazon listing (64 GB, 2×2 TB) was a reseller config, not this unit |

### Desktop: RTX 3060 (**currently down**; specs deferred)
- Can take a new SSD. CPU/RAM/motherboard/PSU/VRAM variant: unknown, to revisit when it's back up.

## Environment
- **Network:** Wi-Fi 7 router; spare routers (possibly Ubiquiti) available; can hardwire.
- **Enclosures:** can 3D print anything, so noise and placement aren't constraints.
- **OS:** undecided; Linux or dual-boot is fine.
