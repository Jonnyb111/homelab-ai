# R09: WiCi One: hardware, wireless link, terms, independent tests
Researched: 2026-11-27 · Status: current · Provenance: **direct for the official price/spec block below** (https://wici.ai/wici-one, read 2026-11-27); second-hand (press) for the rest.

## Official product page (direct, 2026-11-27)
| | 5060 Ti edition | 5090 edition |
|---|---|---|
| Price | **From $3,499**; "Exclusive offer: **$800 off**, code **WICIWELCOME** at checkout" → **$2,699** | higher (not shown in the extracted text; press: $9,999) |
| Shipping | "Ships in 8 weeks" (preorder) | same |
| GPU | RTX 5060 Ti · 16 GB GDDR7 | RTX 5090 · 32 GB GDDR7 |
| CPU | **Intel Core 3 100U** | Intel Core Ultra 7 255H |
| Storage | **NVMe 4 · 1 TB** | NVMe 5 · 4 TB |
| System RAM | **not published** | not published |
| Wi-Fi | Wi-Fi 7 · 4×4 MIMO · 320 MHz, "AirLink Multi-Link" | same |
| Vendor LLM benchmarks | Kimi K3 2.5 · DeepSeek V4.1 Flash 8 · Gemma 4 26B 140 tok/s | 5 · 20 · 500+ tok/s |
| Marketing terms | "TurboStream weight paging" (up to 4 TB NVMe as working VRAM), "ZeroTrip caching & trace replay", "AirCompute GPU sharing" | |
- The **Core 3 100U** is the same CPU as InferSSD's "RTX 5060 Ti" benchmark rig (R08: **8 GB RAM**, Gen4 SSD), which measured **2.55 tok/s** on DeepSeek V4.1 Flash Q8.
  The shipped 5060 Ti box likely has ~8 GB of RAM. *Inference, not confirmed by WiCi.*

## Hardware and link (press)
| Item | Detail | Source |
|---|---|---|
| Base edition | RTX 5060 Ti 16 GB + 4 TB SSD | [Engadget](https://www.engadget.com/2269877/this-external-gpu-uses-wi-fi-to-transform-any-device-into-a-gaming-rig/) |
| High-end edition | RTX 5090 32 GB GDDR7, Core Ultra 7 255H, 4 TB Gen5, **$9,999** | [voltgridnews](https://voltgridnews.com/story/wici-one-gpu-maker-s-rtx-5090-pc-hits-7-27-tok-s-level-with-dgx-spark) |
| Radio | Router-grade **Wi-Fi 7, 4×4 MIMO, 320 MHz**, ~**11.5 Gbps** PHY (vs 64 Gbps for TB5/OCuLink); WiCi "AirLink" transport | [tbreak](https://tbreak.com/wici-one-wireless-egpu-wi-fi-7/) · [Digital Trends](https://www.digitaltrends.com/computing/wici-unveils-the-first-wireless-external-gpu-for-gaming-and-local-ai/) |
| Driver mode | Appears as a local GPU on **macOS, Windows, Linux**. The driver does caching, dedup and compression before transmitting. One box can serve several users | Digital Trends · [Gear Diary](https://geardiary.com/2026/10/05/wici-one-wireless-local-gpu/) |
| API mode | OpenAI- / Ollama-compatible endpoint; runs InferSSD (R08) | [wccftech](https://wccftech.com/wici-one-turns-rtx-5090-into-wireless-gpu-shared-over-wi-fi-7-for-local-ai-gaming/) |

## Price and terms
- Press earlier quoted $1,999 preorder → $2,599 retail. **Superseded by the official page above: $3,499 list, $2,699 with WICIWELCOME (2026-11-27).**
- Press said the base edition had a 4 TB SSD; **the official spec is 1 TB (NVMe 4)** for the 5060 Ti edition.
- Developer preview is planned for **Q4 2026**. **No published deposit or refund terms were found.** Read the checkout terms before paying.

## Performance: vendor claims vs observed
| Claim / test | 5060 Ti | 5090 | Type |
|---|---|---|---|
| Gemma 4 26B | 140 tok/s | 500+ tok/s | vendor |
| DeepSeek V4.1 Flash (shop page) | 8 tok/s | 20 tok/s | vendor, conditions unstated |
| DeepSeek V4.1 Flash, InferSSD repo, 4k prompt | 2.55 | 7.27 (on a *desktop* rig, R08) | vendor, documented |
| NetworkChuck video (Oct 30, **sponsored by WiCi**) | — | ~15 briefly, 3–4 on another run, ~8 "verdict" | sponsored demo |
| Gizmodo hands-on | Cyberpunk ~10 fps without frame generation; performance varied with distance | | press hands-on |

Sources: [NetworkChuck summary](https://www.ai.joaoqueiros.com/blog/wici-one-networkchuck-wireless-gpu-inferssd-deepseek-local-ai) ·
[Gizmodo](https://gizmodo.com/wici-one-wireless-gpu-hands-on-2000821866) · [PopularAI](https://www.popularai.org/p/wici-one-wireless-gpu-local-ai-review)

**No measured latency figures and no independent LLM benchmarks exist yet.**

## NetworkChuck video (added 2026-11-27)
- "**local AI's biggest problem... they solved it?**" (https://www.youtube.com/watch?v=cFdoXn6yvE4; a companion Short is titled "this WiFi GPU is wild....."), ~Oct 30–31, 2026, **sponsored by WiCi**. Claim: run "750B parameter models… over WiFi".
- Transcript reviewed 2026-11-27 (owner-supplied captions): see **R16** for a claim-by-claim check. The claim is explained mechanically in R15 (API path) and R14:
  the giant model streams from the box's own SSD into its RAM/VRAM caches; only tokens cross the Wi-Fi.

## Related repos
- `kotoba-lang/wici` (described in search results as a "remote/wireless GPU compute layer") **could not be cloned**: it asks for credentials, so it is private or removed. Unverified; ignore it.
- [wici-ai/inferssd](https://github.com/wici-ai/inferssd): the open part (R04, R08).
