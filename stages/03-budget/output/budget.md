# Budget (USD, before tax; snapshot 2026-11-26)

## Tier 0: try before you buy (~$0–50)
| Item | Cost | Link |
|---|---|---|
| Run colibri's small models on your current PC (`./start-here.sh`, 8 GB+ RAM) | $0 | [colibri](https://github.com/Jonnyb111/colibri) |
| Rent an H100 for 5–10 h to test gpt-oss-120B / Qwen3.5-122B with your agent prompts | ~$10–30 | [RunPod](https://www.runpod.io/gpu-cloud/pricing) · [Vast.ai](https://vast.ai/article/how-much-does-it-cost-to-rent-a-gpu-in-the-cloud-live-pricing-guide) |

## Tier 0.5: turn the owned RTX 3060 desktop into a node (M02, R06; updated 2026-11-27)
| Item | Cost | Gets you |
|---|---|---|
| 4 TB Gen4 NVMe (SN850X class) | ~$650 | Phase 0: giant-model critic test, InferSSD + colibri on the LAN |
| + 64 GB RAM | DDR4 ~$225–500 · DDR5 ~$1,050–1,400 | Qwen3.8-Flash-Next 3-bit at ~50–62 tok/s (R03) |
| + RTX 5060 Ti 16 GB | ~$770–800 | ≈ WiCi One base ($1,999) |
| + RTX 5090 32 GB (+ PSU) | ~$5,600–6,900 | ≈ DGX Spark on the giant-model critic (vendor numbers) |

## Tier 1: cheapest real entry (recommended) ≈ $3,300–3,600
| Item | Cost | Link |
|---|---|---|
| 128 GB Ryzen AI Max+ 395 mini PC, 2 TB (ACEMAGIC F9A BF deal, or Bosgame M5) | $3,299–3,599 | [Digital Trends](https://www.digitaltrends.com/computing/acemagic-ai-workstation-deal/) · [computingforgeeks](https://computingforgeeks.com/ryzen-ai-max-395-mini-pc-comparison/) |
| Small UPS *(estimate, not researched)* | ~$100–200 | |
| **Total** | **≈ $3,400–3,800** | |

## Tier 2: same chip, more support/networking ≈ $4,000–4,350
| Item | Cost | Link |
|---|---|---|
| AMD Ryzen AI Halo Dev Platform (Linux) at Micro Center | $3,999.99 | [VideoCardz](https://videocardz.com/newz/amd-launches-3999-ryzen-ai-halo-pc-limited-to-one-us-retailer) |
| *or* Beelink GTR9 Pro (dual 10GbE) | $4,199–4,349 | [datahardware.ai](https://datahardware.ai/blog/beelink-gtr9-pro-review-2026) |

## Tier 3: CUDA/fine-tuning focus ≈ $6,950
| Item | Cost | Link |
|---|---|---|
| NVIDIA DGX Spark 128 GB | $6,950 | [openclawdc](https://openclawdc.com/blog/dgx-spark-price-every-gb10-box/) |

## Phase-2 add-ons (later, as needed)
| Item | Cost | Why |
|---|---|---|
| 2nd NVMe, 4 TB Gen4 (e.g. WD SN850X) | ~$650–670 | colibri mirror (+~37% on disk-bound models), more models ([Digital Citizen](https://www.digitalcitizen.life/wd-black-sn850x-4tb-ssd-drops-to-653-as-storage-prices-stay-painful/)) |
| 2nd 128 GB box + 10GbE link | ~$3,300+ | colibri cluster mode / separate the agent and the deep thinker |
| Cloud fine-tuning | ~$2–3/hr H100 | Occasional LoRA runs instead of buying a Spark |

## Running cost (estimate)
Strix Halo boxes are ~140 W under load. At ~100 W average 24/7, that's ~72 kWh/month, or **~$12/month
at $0.17/kWh** (plug in your rate). A DGX Spark draws somewhat more.

## Break-even: DGX Spark vs Strix Halo + cloud
The Spark premium is ~$3,650 over a $3,300 Strix Halo. At ~$2.50/hr for an H100, that buys **~1,460 GPU-hours** of
cloud fine-tuning, so the Spark only pays off if you'll fine-tune heavily and continuously.

## Price-volatility warnings
- All prices are up 50–100%+ since 2025 launch because of the 2026 memory shortage
  (GTR9 Pro $1,985 → $4,199; DGX Spark $3,999 → $6,950; used RTX 3090 ~$700 → ~$1,600).
- Black Friday / Cyber Monday runs **Nov 27–Dec 1**. The $3,299 deals are below the
  previous low of ~$3,499 for 128 GB.
- Avoid marked-up 3rd-party listings (the AMD Halo goes for $4,380–4,999 on eBay/Walmart/Newegg vs $3,999.99 MSRP).
