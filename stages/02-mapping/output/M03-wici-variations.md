# M03: WiCi variations: ways to reach "DGX Spark-class" inference

Sources: R02, R04, R06, M02. Status: comparison mixes vendor numbers (InferSSD, WiCi) with prices. **Verify by measuring (E1–E2).**

## What "wireless" really buys us
- **WiCi One driver mode** makes a remote GPU appear local to *apps and games*. This part is proprietary and is what makes it special.
- **For an AI agent, all that's needed is an API over the network.** InferSSD (`inferssd serve --host 0.0.0.0`) and colibri
  (`coli serve`) both expose OpenAI-compatible endpoints, so **any LAN box becomes a "wireless GPU"** for laptops and phones on Wi-Fi.
- Security: InferSSD's API has **no auth**. Put it behind Tailscale or a reverse proxy with an API key.

## Routes to giant-model (763B) critic speed

DeepSeek-V4.1-Flash Q8 numbers are from the InferSSD vendor benchmark (R04); costs are from R02/R06.

| Route | Upfront | Decode / prefill (tok/s) | Holds a ~94 GB drafter in memory? | Notes |
|---|---|---|---|---|
| DGX Spark 128 GB | $6,950 | **7.26 / 127.5** | Yes | Also best for fine-tuning |
| WiCi One 5090 | $9,999 | ≈ 7.27 / 164.5 (same GPU class; WiCi claims 8–20) | No (32 GB) | Wireless + driver mode; worst value |
| **Your desktop + RTX 5090** | $5,600–6,900 + PSU/SSD | **7.27 / 164.5** (vendor's 5090 test rig *was* a desktop) | Only with lots of system RAM | Same cost as a Spark; keeps a general-purpose PC |
| WiCi One 5060 Ti | $1,999 preorder | ≈ 2.55 / 75 | No (16 GB) | Ships "Q4 2026" |
| **Your desktop + RTX 5060 Ti 16 GB** | ~$800 + SSD | ≈ 2.55 / 75 | No | Same GPU as the WiCi base, ~$1,200 cheaper |
| **Your desktop as-is (3060)** | ~$0–650 (SSD) | untested; expect below 5060 Ti | No | **Phase 0 test node** |
| Strix Halo 128 GB | ~$3,300 | untested (InferSSD ROCm path exists) | Yes | Best value for the resident drafter |

## Takeaway
- The cheapest Spark-class critic is **not** a new box. It's the desktop you own, upgraded in steps, with InferSSD serving over the LAN.
- What a Spark or Strix Halo adds is **128 GB of unified memory** for a big resident drafter (Qwen3.8-Flash-Next 4-bit) at 40–54 tok/s.
- A strong combination: **owned desktop = critic node** plus **one 128 GB box = drafter**. The laptop is the client.

## Earlier hardware comparison (from R04 analysis)

| | Strix Halo 128 GB ($3,300–4,200) | DGX Spark 128 GB ($6,950) | WiCi One ($1,999 / $9,999) |
|---|---|---|---|
| InferSSD support | ROCm path exists, **unproven** (no published results); a chance to contribute | **Published numbers** (7.26 decode / 127.5 prefill on a 763B model) | Ships with it |
| colibri support | Measured (GLM-5.2 1.83 tok/s) | Measured (3.33 tok/s) | Not tested |
| Resident 94 GB drafter | Yes | Yes | **No** (16 or 32 GB VRAM) |
| Fine-tuning | Fragile (ROCm) | Turnkey (CUDA) | Limited by VRAM |
| Verdict | Best value; the critic needs testing | **Strongest fit for the critic loop**, at 2× the price | **Don't buy as the main box.** It's a wireless accessory for laptops; a wired server suits a 24/7 agent better |

**Updated recommendation:**
- If the critic loop is the core of "model correction", the DGX Spark's premium now buys more than
  fine-tuning: it's the only 128 GB box where both engines are proven.
- If budget rules, buy Strix Halo, run InferSSD-on-ROCm as the first experiment, and fall back to a
  smaller critic or a rented GPU if it disappoints.
- Use the WiCi software for free on either box. Skip the WiCi One hardware for now (preorder-stage, vendor-only benchmarks,
  small VRAM).

## Experiments to run on day one
1. InferSSD vs colibri vs llama.cpp on the same box, same model (Qwen3.8-Flash-Next, DeepSeek V4.x), 4k prompt: prefill + decode.
2. Critic latency: a 4k-token draft → verdict, end to end.
3. Gate quality: System One's probability vs the critic's verdict on ~200 logged drafts.
4. Upstream the Strix Halo results to both projects (neither has them).
