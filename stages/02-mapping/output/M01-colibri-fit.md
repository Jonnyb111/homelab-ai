# M01: colibri fit and storage plan

Sources: R01, R02.

Short answer: **yes, all three run it**, and colibri's own benchmark tables already
include a Ryzen AI Max+ 395 128 GB box and a DGX Spark (GB10).

## How colibri uses hardware (from the repo README)

- Pure C engine for **mixture-of-experts** models. The dense part stays in RAM;
  routed experts are **streamed from NVMe** as the router asks for them, through a
  learned cache. CPU works; Vulkan (any GPU, incl. Strix Halo iGPU) and CUDA are optional speedups.
- So speed for the huge models is set by **RAM size (expert cache hit rate) + NVMe read
  speed + CPU matmul**, not raw GPU power.
- **Multi-disk helps**: `COLI_MODEL_MIRROR` reads from copies on several NVMe drives
  (measured **+37.5%** going from one drive to two on independent controllers, issue #1249).
  More M.2 slots is a plus.
- **ARM64 (DGX Spark)** is supported: the Makefile has an aarch64 path, and a GB10 is in the benchmarks.
- **Cluster mode** (`coli cluster`, docs/cluster.md) spreads experts across machines over TCP.
  The doc is written for Macs, but it's a possible upgrade path: a second box later, and 10GbE helps there.

## Measured speeds relevant to you (from colibri docs/benchmarks.md)

| Model (colibri) | Ryzen AI Max+ 395, 128 GB | DGX Spark / GB10 | Notes |
|---|---|---|---|
| GLM-5.2 744B (429 GB download) | **1.83 tok/s** warm (issue #200), 0.06 cold | **3.33 tok/s** with `CACHE_ROUTE` (#199), 2.4 full-k8 | Strix Halo number on a PCIe 4.0 SK hynix P41 |
| Qwen3.6-35B-A3B (23 GB) | not listed; fits fully in RAM, expect fast | not listed | 92–105 tok/s on a 24 GB RTX PRO 4000 |
| DeepSeek V4 Flash 284B (167 GB) | **not measured yet**, a chance to contribute | not listed | 0.93–1.24 tok/s on desktop CPUs w/ 32–63 GB |
| Kimi K3 2.8T (1.56 TB) | would need a 2 TB+ data drive | | ~9 s/token: a demo, not usable |

**Takeaway:** colibri's giant models run at 1–3 tok/s on any of these boxes. That works for
"think hard about this overnight" jobs, but not for an interactive agent. Plan for a fast resident model plus
colibri as the deep thinker (see [M05](M05-model-plan.md)).

## Storage plan for colibri

- Strix Halo has **PCIe 4.0** lanes, so a Gen5 SSD (e.g. Samsung 9100 PRO) would run at Gen4 speed. Buy Gen4.
- The included 2 TB fits the OS + GLM-5.2 (429 GB) + DeepSeek V4 Flash (167 GB) + a daily-driver model. **Enough to start.**
- Phase 2: add a second 4 TB Gen4 drive as a `COLI_MODEL_MIRROR` (+~37% on disk-bound models).
  4 TB Gen4 prices are inflated: WD SN850X 4TB ~$650–670
  ([Digital Citizen](https://www.digitalcitizen.life/wd-black-sn850x-4tb-ssd-drops-to-653-as-storage-prices-stay-painful/),
  [Windows Central](https://www.windowscentral.com/hardware/storage/sandisks-absurd-price-is-finally-chipped-away-sn850x)).
  Avoid QLC/DRAM-less drives: colibri measured a QLC drive at 0.10 vs 0.28 tok/s on a Gen5 drive.
- Before buying a box, confirm **how many M.2 slots** it has (MOGINSOK MG01 advertises 4).

## Bring-up commands (once the box arrives)

```bash
sudo apt install git python3 build-essential
git clone https://github.com/Jonnyb111/colibri
cd colibri
./start-here.sh --list
```

Then try `DIRECT=1 PIPE=1` (the settings behind the 1.83 tok/s Strix Halo result).
