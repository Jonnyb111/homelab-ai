# R28: Kai video "Every Way to Get 256 GB of VRAM for Local AI at Full Context"
Researched: 2026-11-28 · Status: current (prices stale after ~2026-12-28) · Provenance: second-hand (YouTube auto-captions of [JPHT9AvoPSA](https://www.youtube.com/watch?v=JPHT9AvoPSA), channel Kai; numbers are the presenter's or owners' reports, **not verified**; names in *italics* are caption spellings and may be misheard)

Target model throughout: **DeepSeek V4.1 Flash**: 552B parameters, ~16B active per token, plus a 196B "engram" lookup table. Full download ~510 GB (cf. R27 GGUF ~473 GiB).

## Key claims
**Engram table stays on SSD.** The model reads only a few rows of it per token, so newer engines (*"Anti-Res Dwarf Star"*) leave ~189 GB on the SSD. The core 2-bit build then needs only ~152 GB.

**What quantization costs** (token agreement with DeepSeek's reference, measured by *"the Animesh team"*):

| Bits | Matches reference | One different token every | Memory |
|---|---:|---:|---:|
| 1 (Unsloth) | — | ~8–9 tokens | — |
| 2 | 91.2% | ~11 tokens | ~165–200 GB |
| 3 | 95.1% | ~20 tokens | ~234–262 GB |
| 4 | 98.5% | ~67 tokens | ~298 GB |

So 256 GB is the "3-bit tier."

**Routes and measurements:**

| Route | Price (video) | DeepSeek V4.1 Flash | Notes |
|---|---:|---|---|
| Mac Studio M5 Ultra 256 GB | $9,499 / $10,799 (80-core) | *"TensorFlow/TensorFold"* engine: 70–105 tok/s with the draft head, ~1,800 prefill; MLX: 26–29 / <500 | 1.2 TB/s. 13–17 week ship. GPU limit defaults to ~192 GB; one command raises it to 248 GB (resets on reboot). Used M3 Ultra 256 GB: $6,700–9,200 |
| 2× DGX Spark | $6,950 each (was $3,999), $13,900 pair; out of stock | ~2,100 prefill (holds to 128K); 31 tok/s decode, 87 (code) / 131 (structured) with the draft head; 2.9-bit build ~196 GB | ~121 GB GPU-usable per unit; crashes above ~92% memory; 3 units is an awkward split, 4 needs a switch |
| **2× Strix Halo 128 GB** | Framework Desktop $3,449; **Minisforum MS-S1 MAX $3,639 sale / $4,549 regular**; GMKtec EVO-X2 ~$3,650; pair ~$6,900–7,800 | 27 tok/s decode, 700–750 prefill across two boxes | GPU memory: Windows 96 GB (~110 GB with the new driver); **Linux kernel setting ~120 GB/box**, which barely fits 3-bit and crashed for some owners. **USB4 40 Gbps link measured ~9.2 Gbps.** The second box adds ~+23% decode on short prompts and ~−13% fresh prefill: "**two boxes mostly buy memory**" |
| Gorgon Halo 192 GB (Minisforum) | **$7,399** | One owner runs 2-bit fully in memory | Single box. Cf. ACEMAGIC F9A $6,499 (R13) |
| **Single Strix Halo 128 GB, 1-bit** | one box | ~1,000 prefill, 23–28 tok/s decode | 1-bit quality is rough (see table) |
| **Hybrid: 1× RTX 3090 + 256 GB DDR4 (2019-era EPYC) + SSD** | ~$6,000 total (builder estimate) | **26 tok/s, 1 user; 41 tok/s across 4 users**; 600–800 prefill; 262K context | Hot layers on the GPU, experts in cheap RAM. DDR4 server 64 GB stick $399 ($6.23/GB) vs DDR5 ~$29.37/GB. **4-bit = +2 sticks ($798)** if slots are free (unpublished). Extreme proof: RTX Pro 6000 96 GB + 512 GB DDR4, unquantized, 65 tok/s for 1 user, 143 across 8. Loud, server power draw, engine forks change weekly |
| 8× 32 GB GPUs (AMD R9700 / Intel Arc Pro B70) | $1,280–1,700 each, $10,240–13,600 in cards | No DeepSeek number published. 4× R9700 runs Qwen3.8-Flash-Next at 236 tok/s | No upgrade slot left |
| Used 8× V100 32 GB / MI50 32 GB | V100 server sold ~$3,000; MI50 $250–700 each | 4× MI50 2-bit: 50 decode / 275 prefill (community ROCm build) | Dropped by CUDA 13, vLLM 0.20, official ROCm. A room passed 60 °C within 30 min |

**KV cache:** ~890 bytes/token, so 1M tokens ≈ 0.93 GB (negligible).

**First-read (prefill) time for a 1M-token prompt:**

| Machine | Time |
|---|---|
| Mac | ~12 min |
| 2× Spark | ~10 min |
| Strix Halo pair | ≥ 23 min |
| 3090 + DDR4 | 22–29 min |

Later turns reuse the cache: one Mac owner measured ~350 tok/s on new tokens.

**API economics:** the DeepSeek API is $0.60/M output tokens off-peak (input ~$0.15/M off-peak). $9,499 of API buys ~15.8B tokens. A box running 24/7 at 35–80 tok/s breaks even in 6–14 years. Two rented H200s cost ~$10.58/h on RunPod. **A box pays off when data must stay local, or when agents keep it busy all day.**

**Presenter's advice:** pick the number of bits first, then the cheapest box that reaches it and keeps getting software updates.

## Cross-checks
- DGX Spark $6,950 matches R26.
- Strix Halo ~256 GB/s and the USB4 clustering caveats match R02/R13.
- The SSD-resident engram table is the same idea as SSD expert streaming (R14/R27). It is a cold table read a few rows at a time, so it is lighter on SSD wear than expert streaming (not measured).
