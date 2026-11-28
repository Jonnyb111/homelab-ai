# R27: WiCi article "Running 800B-Parameter LLMs on Consumer Hardware with InferSSD"
Researched: 2026-11-28 · Status: current · Provenance: direct (https://wici.ai/article/running-800b-models-with-inferssd, dated 2026-10-29; vendor article)

## What's new versus R04/R08/R14
- **Same benchmark snapshot** as the InferSSD README (vendor): DeepSeek-V4.1-Flash 4K prompt, RTX 5090 164.5 prefill / 7.27 decode; DGX Spark 127.5 / 7.26; 5060 Ti 75.1 / 2.55;
  M5 Max 48 GB 26.27 / 2.70. Muse-Spark-Open 816B: 5090 106.6 / 1.52; Spark 83.9 / 2.14.
- **Storage sizing:** the benchmarked DeepSeek GGUF is **~473 GiB**; an optional 4 KiB-aligned expert pack adds **~269 GiB** (≈742 GiB both). The text GGUF has 748.49B params (no vision/MTP modules).
- **Prefill batching** cuts SSD reads: in one Linux experiment, batch 64 → 128 on a 436-token prompt dropped SSD reads from 465.1 GB to 314.5 GB (+47.5% prefill).
- **Execution:** discrete GPUs keep hot experts in VRAM while the CPU computes host-resident ones; coherent-memory CUDA systems (GB10) read host expert buffers via page tables;
  Apple = Metal dense + CPU experts. The article's Linux instructions mention a CUDA toolkit; the repo added ROCm in 0.1.5 (R08). **Strix Halo is still unbenchmarked.**

## ⚠ SSD endurance (read disturb)
- Reading static weights adds no host writes, but **repeated NAND reads cause internal refresh rewrites** that consume P/E cycles (studies cited: DEAR, read-latency relaxation).
- WiCi's own scenario on the DGX Spark: 8 h/day at 50% duty ≈ **~85 TB of host reads per day** (an estimate from prefill expert-copy volume, not a measured device total).
- Their formula: **Years ≈ (Capacity × remaining P/E cycles) / (365 × daily reads × R)**, where R = internal refresh writes ÷ host reads. In DEAR's SATA tests R was **~3% and ~8% (TLC) and ~27.3% (QLC)**; WiCi says these aren't constants for NVMe and large aligned reads.
- **Worked examples** (our arithmetic, assuming 4 TB TLC with ~1,000 remaining P/E cycles; illustrative only):
  - WiCi's 85 TB/day scenario: R=3% → ~4.3 years; R=8% → ~1.6 years.
  - **24/7 at the same intensity (~255 TB/day):** R=3% → ~1.4 years; R=8% → **~0.5 years**.
  - QLC (~600 P/E, R=27%) at 85 TB/day: **~0.3 years**.
- WiCi's advice: size the SSD for the full checkpoint (+pack), keep it cool, and monitor memory pressure, host writes, temperature and drive health counters.
