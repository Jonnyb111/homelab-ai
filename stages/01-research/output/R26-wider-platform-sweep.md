# R26: Wider platform sweep: anything better than a 128 GB Strix Halo for our needs? (2026-11-28)
Researched: 2026-11-28 · Status: current · Provenance: direct (Apple refurbished store page) + second-hand (price trackers, search summaries; some undated)

| Platform | Cheapest seen (128 GB-class) | Fit vs REQs | Source |
|---|---|---|---|
| **Strix Halo mini PCs** (Ryzen AI Max+ 395) | **$2,999** ACEMAGIC M1A PRO+ (no SSD), $3,299 with 2 TB | Best value; meets every REQ (AMD software caveats) | R13 (live) |
| ASUS ROG Flow Z13 laptop (same chip, 128 GB/1 TB) | **$3,299.99** at Best Buy/Amazon/ASUS (2026-11-02); **$2,969.99 at ASUS with ID.me** (eligibility-based, post undated) | Same chip and memory; portable, built-in battery, but a 2-in-1 laptop isn't a 24/7 server (thermals, 1 TB, sustained power) | [hwbusters](https://hwbusters.com/systems/rtx-spark-vs-ryzen-ai-max-395-vs-macbook-m5-max-ai-laptops/2/) · [Slickdeals](https://slickdeals.net/f/20175084-asus-rog-flow-z13-13-4-2-5k-180hz-touch-2-in-1-laptop-ryzen-ai-max-395-128gb-ram-1tb-ssd-3299-99-at-asus-2969-99-with-id-me) |
| Mac Studio (M2 Ultra / M4 Max 128 GB) used | ~$4,200–5,400 (M2 Ultra private sales Sep–Oct); eBay asks $4,400–6,200; **Apple refurbished store lists no Mac Studio today** | 2× memory bandwidth (faster tokens), but over budget; weak concurrent serving (no vLLM-class batching on macOS); no CUDA/ROCm training | [macpro-la guide](https://macpro-la.com/blogs/news/mac-studio-price-guide-2026) · [eBay](https://www.ebay.com/shop/mac-studio-128-gb-ram?_nkw=mac+studio+128+gb+ram) · apple.com/shop/refurbished (read directly) |
| NVIDIA GB10 boxes (128 GB) | ASUS Ascent GX10 1 TB **$5,999** (NVIDIA Marketplace); Staples $5,849.99 (unverified); Dell Pro Max GB10 $5,903–7,964 (sources conflict); DGX Spark $6,950 | Best software (CUDA), best training and concurrency, but ~2× budget | [physicalailab](https://physicalailab.io/en/nvidia-dgx-spark-price-specs-buy/) · [insiderllm](https://insiderllm.com/guides/gb10-boxes-compared/) |
| Used RTX 3090 builds | ~$1,600 per 24 GB card (R06) | Can't hold 30B MoE weights for overnight edits; desktop is down | R06 |
| Used EPYC servers (big DDR4/DDR5 RAM) | not covered by search results | Strong for colibri streaming (430 GB EPYC measured 1.00 tok/s, R01); RAM prices high; noisy rack gear | research gap |

**Conclusion (2026-11-28):** nothing beats the ACEMAGIC M1A PRO+ for our requirements at our budget. The only near-equal deal is the ROG Flow Z13 at $2,969.99 **if eligible for ID.me**, but it's a laptop.
