# R02: 128 GB hardware options
Researched: 2026-11-26 · Status: current (prices stale after ~2026-12-26) · Provenance: second-hand (reviews, trackers, retailer listings)

All "Strix Halo" boxes use the **same AMD Ryzen AI Max+ 395 + 128 GB LPDDR5X-8000
unified memory** (~256 GB/s theoretical, ~215 GB/s measured). Most of their price difference
comes from the brand, the networking, cooling/noise and support, not from AI speed.

## The three you named

| | Beelink GTR9 Pro | AMD Ryzen AI Halo Dev Platform | NVIDIA DGX Spark |
|---|---|---|---|
| Chip | Ryzen AI Max+ 395 (x86) | Ryzen AI Max+ 395 (x86) | GB10 Grace-Blackwell (**ARM64** + CUDA) |
| Memory | 128 GB unified | 128 GB unified | 128 GB unified (64 GB model also exists) |
| Bandwidth | ~256 GB/s | ~256 GB/s | ~273 GB/s |
| Network | **Dual 10GbE** | — (check spec) | 10GbE + ConnectX-7 200G for pairing two Sparks |
| Price now | **$4,199** Beelink (preorder) / $4,349 Amazon | **$3,999.99** Micro Center | **$6,950** (128 GB, raised Oct 2 2026); 64 GB from $4,999 |
| Launch price | $1,985 | $3,999 | $3,999 |
| Best at | Clustering 2 boxes, x86 compat | Official AMD Linux image/support | Fine-tuning (CUDA/Unsloth turnkey), colibri big-model speed |
| Weak at | Most expensive Strix Halo | Single retailer, scalpers elsewhere | Price; ARM64 means some x86 tools need rebuilds |

Links:
- GTR9 Pro: [datahardware.ai review (Nov 2026 price)](https://datahardware.ai/blog/beelink-gtr9-pro-review-2026) ·
  [computingforgeeks price comparison](https://computingforgeeks.com/ryzen-ai-max-395-mini-pc-comparison/) ·
  [launch coverage, $1,985 (wccftech)](https://wccftech.com/beelink-gtr9-pro-mini-pc-launched-140w-amd-ryzen-ai-max-395-128-gb-dual-10gbe-1985-usd/)
- AMD Halo: [VideoCardz launch ($3,999, one US retailer)](https://videocardz.com/newz/amd-launches-3999-ryzen-ai-halo-pc-limited-to-one-us-retailer) ·
  [review](https://www.compute-market.com/blog/amd-ryzen-ai-halo-review-2026) ·
  marked-up listings: [Walmart $4,759](https://www.walmart.com/ip/AMD-Ryzen-AI-Halo-Developer-Platform-Desktop-AMD-Ryzen-AI-Max-395-128GB-RAM-2TB-SSD-Linux/20775603669),
  [Newegg (Win) $4,999](https://www.newegg.com/amd-rah-001-windows-os-mini-pc/p/N82E16859992002),
  [eBay Linux ~$4,380](https://www.ebay.com/itm/227427485661) (**avoid; buy at Micro Center MSRP**)
- DGX Spark: [price history & every GB10 box](https://openclawdc.com/blog/dgx-spark-price-every-gb10-box/) ·
  [physicalailab price/specs](https://physicalailab.io/en/nvidia-dgx-spark-price-specs-buy/) ·
  [64 GB model at $4,999](https://tech-insider.org/nvidia-dgx-spark-64gb-4999-memory-surge-2026/)

## Cheaper alternatives with the same chip and 128 GB

| Box | Price | Notes | Link |
|---|---|---|---|
| **ACEMAGIC F9A** 128 GB/2 TB | **$3,299** (Black Friday, from $3,799) | Cheapest current deal found | [Digital Trends](https://www.digitaltrends.com/computing/acemagic-ai-workstation-deal/) · [TechPowerUp BF list](https://www.techpowerup.com/355108/black-friday-cyber-monday-2026-hardware-deals-list-updated-daily) |
| ACEMAGIC M1A PRO+ 128 GB/2 TB | $3,299 preorder (ships Dec 10) | | [acemagic.com](https://acemagic.com/products/m1a-395) |
| MOGINSOK MG01 128 GB/1 TB | $3,299 | 4 SSD slots, 10G LAN (good for colibri multi-disk) | [TechRadar](https://www.techradar.com/pro/slowly-going-down-buy-a-128gb-ryzen-ai-max-395-mini-pc-with-1tb-ssd-for-usd3-299-chinese-startup-releases-ai-workstation-with-4-ssd-slots-10g-lan-wifi-7) |
| Bosgame M5 128 GB | ~$3,324–3,599 | Most consistently in stock on Amazon | [computingforgeeks](https://computingforgeeks.com/ryzen-ai-max-395-mini-pc-comparison/) |
| Framework Desktop 128 GB | $3,449 DIY (no SSD) | Repairable, 5GbE, often out of stock | [hwbusters](https://hwbusters.com/news/framework-desktop-goes-to-192gb-with-gorgon-halo-and-the-price-nearly-doubles-to-6799/) |
| GEEKOM A9 Mega | $3,499.99 Best Buy | Best Buy return policy | [aipcs.store BF deals](https://www.aipcs.store/deals/black-friday/) |
| GMKtec EVO-X2 128 GB | $3,499–3,650 | | [Newegg AI Max deals](https://www.newegg.com/AMD-Ryzen-AI-Max/EventSaleStore/ID-2718) |
| Minisforum MS-S1 Max 128 GB | $3,959 (Newegg sale) | | [Newegg](https://www.newegg.com/AMD-Ryzen-AI-Max/EventSaleStore/ID-2718) |

64 GB versions (GMKtec EVO-X2 ~$2,200–2,400, [Minisforum MS-S1 Max 64GB](https://store.minisforum.com/products/minisforum-ms-s1-max-64gb))
are **not recommended** for this project (see M05: drafter + cache need 128 GB).

## Other paths considered

- **Mac Studio** (M5 Max 128 GB up to ~$5,899; used M4 Max 128 GB ~$6,150 on eBay).
  colibri has a Metal backend (M5 Max measured 2.0 tok/s on GLM-5.2), but it costs more than Strix Halo,
  and fine-tuning tooling is weaker than CUDA. [Engadget](https://www.engadget.com/2264291/why-apple-mac-studio-so-expensive/) ·
  [AppleInsider prices](https://prices.appleinsider.com/mac-studio-2025)
- **DIY desktop + used RTX 3090s**: used 3090s now cost ~$1,500–1,650 each (up from ~$700),
  so 2× 3090 is ~$3,200 for **just the GPUs** with 48 GB VRAM. colibri's data shows a 3090 barely
  helps GLM-5.2 (+0–6% from the GPU itself). Not cheaper anymore.
  [pcprice.watch](https://www.pcprice.watch/gpu-buying-guide/rtx-3090-price-used-and-specs) ·
  [bestvaluegpu history](https://bestvaluegpu.com/history/new-and-used-rtx-3090-price-history-and-specs/)
- **Cloud only**: H100 $1.99–2.89/hr (RunPod), RTX 4090 ~$0.34–0.69/hr. Good for trying models
  and for occasional fine-tuning; bad for a 24/7 agent.
  [RunPod pricing](https://www.runpod.io/gpu-cloud/pricing) · [Vast.ai live pricing](https://vast.ai/article/how-much-does-it-cost-to-rent-a-gpu-in-the-cloud-live-pricing-guide)

## Fine-tuning ("model correction") on these boxes

- **DGX Spark** is the lower-friction choice: CUDA, Unsloth works out of the box, and
  The Register measured it finishing a Llama 3.2 3B full fine-tune in ~2/3 the time of a Strix Halo box.
- **Strix Halo** can do LoRA, but it needs ROCm nightlies (gfx1151), patched bitsandbytes, etc.
  It works but is fragile.
- Sources: [The Register: Strix Halo vs DGX Spark](https://www.theregister.com/on-prem/2025/12/25/tested-amds-strix-halo-vs-nvidias-dgx-spark/2098514) ·
  [Spheron comparison](https://www.spheron.network/blog/dgx-spark-vs-amd-strix-halo-which-128gb-ai-box-wins-2026/) ·
  [Fine-tuning on Strix Halo guide](https://www.promptinjection.net/p/how-to-fine-tune-llms-on-amd-strix-halo-ryzen-ai-max-395-sft-lora) ·
  [Unsloth Studio on Strix Halo](https://sleepingrobots.com/dreams/unsloth-studio-strix-halo/)
