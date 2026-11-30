# R25: Vendor vetting (ACEMAGIC), AMD Halo pricing, and pay-over-time terms
Researched: 2026-11-28 · Status: current · Provenance: direct (acemagic.com warranty/refund/product pages read) + second-hand (reviews, press, PayPal help via search)

## AMD Ryzen AI Halo: is $4,700 a price change? No
- AMD's price is **$3,999.99** (launch: [Tom's Hardware](https://www.tomshardware.com/desktops/mini-pcs/amd-challenges-nvidias-dgx-spark-with-usd3-999-ryzen-ai-halo-with-windows-11-support-strix-halo-desktop-undercuts-nvidia-by-usd700-packs-128gb-of-unified-memory),
  [HotHardware](https://hothardware.com/news/amd-ryzen-ai-halo-dev-kits-hit-retail-128gb-ram-3999-price-tag)), sold through **Micro Center** (initially exclusive, in-store pickup) at $3,999.99 (R13).
- Amazon at ~$4,700 matches the pattern of **third-party reseller markups** already seen: eBay ~$4,380, Walmart $4,759, Newegg $4,999 (R02). The shared link's seller ID isn't Amazon's own.
- **Windows 11 Pro SKU** at Micro Center ([711962](https://www.microcenter.com/product/711962/amd-ryzen-ai-halo-developer-platform-windows-11-pro)): same hardware as the Linux SKU (711961), same **$3,999.99** list (launch coverage). For this project, prefer the **Linux SKU** (AMD's preinstalled Linux AI stack); with the Windows SKU you'd reinstall Linux yourself. Store stock isn't readable automatically.
- One report mentions lower configurations ($2,699 with 1 TB, $3,399 with 4 TB): **unverified**; check at Micro Center.

## ACEMAGIC M1A PRO+ (Ryzen AI Max+ 395, 128 GB)
| Topic | Finding | Source |
|---|---|---|
| Reviews | TechPowerUp: "one of the most impressive systems" tested; up to 140 W performance mode. ServeTheHome: strong for large models in system memory; **~43 dBA** under load. Up to 96 GB assignable to the iGPU | [TechPowerUp](https://www.techpowerup.com/review/acemagic-tank-m1a-pro/) · [ServeTheHome](https://www.servethehome.com/acemagic-m1a-pro-review-an-amd-powered-128gb-ai-mini-pc/4/) · [Notebookcheck](https://www.notebookcheck.net/Acemagic-M1A-Pro-with-128-GB-RAM-and-AMD-Ryzen-AI-Max-395-Mini-PC-as-a-serious-alternative-to-high-RAM-prices.1249577.0.html) |
| ⚠ 2024 incident | Some ACEMAGIC mini PCs (AD08, possibly S1/AD15) shipped with **malware in the preinstalled Windows image** (Bladabindi, Redline); the company called it an isolated batch, offered refunds/rebates | [The Register](https://www.theregister.com/2024/02/29/acemagic_chinese_pc_malware_infection/) · [TechSpot](https://www.techspot.com/news/101796-mini-pcs-sold-amazon-contained-factory-installed-spyware.html) · [Risky Biz](https://news.risky.biz/risky-biz-news-acemagic-mini-pcs-shipped-with-pre-installed-malware/) |
| Returns | **30-day money-back for any reason, counted from the order date**; undamaged, all accessories + original packaging; buyer pays return shipping for non-defect returns; cancel within 24 h before shipping | [acemagic.com refund policy](https://acemagic.com/pages/refund-policy) (read 2026-11-28) |
| Warranty | **2 years, official-store purchases only** (3 years for orders before 2025-08-01); third-party purchases go through that seller | [acemagic.com warranty](https://acemagic.com/pages/warranty-policy) |
| Availability | Product page today: **PRE-ORDER, estimated shipping Dec 10, 2026**; free US shipping (3–5 business days); a free gift Nov 27–Dec 1 | [acemagic.com/products/m1a-395](https://acemagic.com/products/m1a-395) |
| Return-window math | Order ~Nov 28 → window ends ~Dec 28. Ship Dec 10 + 3–5 days → arrives ~Dec 13–15 → **~2 weeks to test** | derived |

## Pay over time
| Option | Terms | Source |
|---|---|---|
| **PayPal Pay Monthly** (US) | Purchases **$49–$10,000**, **3–24 months**, fixed APR **9.99–35.99%** by credit (issued by WebBank); occasional 0% promos | [PayPal help](https://www.paypal.com/us/cshelp/article/what-are-the-terms-of-my-pay-monthly-installment-loan-help841) · [NerdWallet](https://www.nerdwallet.com/personal-loans/reviews/paypal-buy-now-pay-later) |
| PayPal Pay in 4 | 0% APR, 4 payments every 2 weeks (short term; suits small amounts) | NerdWallet |
| WiCi | Owner reports installments are offered | owner |
| Micro Center (AMD Halo) | Affirm; Insider credit card | R13 |
Whether ACEMAGIC's checkout offers PayPal Pay Later wasn't confirmed in the store data. Check at checkout.
**Example:** $2,999 over 24 months is ~$145/mo at 15% APR, ~$168/mo at 30% APR, ~$177/mo at 35.99% APR (R13 math).

## AMD Ryzen AI Halo vs Minisforum MS-S1 MAX 128 GB: what the reviews say (2026-11-30)
Same chip (Ryzen AI Max+ 395), same 128 GB / ~256 GB/s, so token generation speed is the same. The differences:

| | AMD Ryzen AI Halo | Minisforum MS-S1 MAX |
|---|---|---|
| Power | 120 W TDP; boost 140 W drops to 120 W after ~5 min; under 200 W at the wall ([Linux Compatible](https://www.linuxcompatible.org/story/amd-ryzen-ai-halo-the-pocketsized-developer-kit-for-local-llms/), LTT via [Gigazine](https://gigazine.net/gsc_news/en/20260707-amd-ryzen-ai-halo)); idle 11–13 W ([STH](https://www.servethehome.com/amd-ryzen-ai-halo-developer-system-review-amd-goes-for-local-ai/)) | Performance mode, internal PSU; STH: "the best Ryzen AI Max mini PC yet" ([STH](https://www.servethehome.com/minisforum-ms-s1-max-review-the-best-ryzen-ai-max-mini-pc-yet/)) |
| Noise | Split: [Tom's](https://www.tomshardware.com/pc-components/gpus/embargo-mon-july-6-8am-pt-1100-edt-amd-ryzen-ai-halo-review) says blowers are audible even at idle and louder than a GB10 under load; [HotHardware](https://hothardware.com/reviews/amd-ryzen-ai-halo-hands-on-review?page=4) and LTT say mild | Fans ramp under load; BIOS 1.03 made idle much quieter; tunable in UEFI ([Notebookcheck](https://www.notebookcheck.net/Minisforum-MS-S1-Max-mini-PC-review-Performance-modes-compared-performance-balanced-quiet.1126035.0.html)); STH "not loud" |
| Network / ports | **1 × 10GbE**, 2 × USB4, 1 × USB 3.2, HDMI; 240 W brick; no QSFP ([The Register](https://www.theregister.com/a/5266711)) | **2 × 10GbE**, 2 × USB4 + **2 × USB4 v2 (80 Gbps)**, HDMI; **PCIe x16 slot (x4)**; 2 M.2 (R13) |
| Software | **Linux + AMD's local-AI stack and playbooks preinstalled** (validated ROCm) | Windows 11 preinstalled; you install Linux + ROCm yourself |
| Buying | **Micro Center, in-store pickup, $3,999.99, Affirm "0% APR"** (R13); return in person | Minisforum direct $3,959 shipped, Affirm (rate per approval); mail-in returns |
| LLM tests | HotHardware: slowest of 3 (vs GB10, Mac) on large models, but acceptable | TechRadar: two units ran 235B models at 10+ tok/s |
