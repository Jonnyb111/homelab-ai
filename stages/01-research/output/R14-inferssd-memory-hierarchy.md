# R14: How InferSSD moves MoE weights between SSD, RAM and GPU memory
Researched: 2026-11-27 · Status: current · Provenance: direct (wici-ai/inferssd @ 73c6e75: `docs/configuration.md`, `docs/architecture.md`,
`docs/ssd-reader-configuration.md`, `engine/ggml/src/ggml-cuda/ssd/README.md`)

InferSSD is WiCi's open engine. WiCi's developer docs call the same layer "SSD Llama" (R15).

## The three tiers (per routed expert)
```
            dense layers + attention + KV ─────────────► GPU (always)
 routed     ┌──────────────┐  hit → GPU computes it
 expert ──► │ VRAM tier    │  (CUDA / ROCm only; slots sized to the largest expert)
 needed     └──────┬───────┘
                   │ miss
            ┌──────▼───────┐  hit → CPU computes it from RAM (or it is uploaded to the tier)
            │ RAM cache    │  count-decay replacement, kept across requests
            └──────┬───────┘
                   │ miss
            ┌──────▼───────┐  io_uring (Linux) / IoRing (Windows) / reader threads (macOS),
            │ SSD (GGUF)   │  O_DIRECT, expert byte ranges; optional 4 KiB-aligned expert packs
            └──────────────┘
```
- **VRAM tier** (`vram.budget=auto`): takes all the VRAM the GPU admits, then grows into memory other processes free.
  `vram.reserve_mib` / `vram.max_slots` cap it. Uploads are async/deferred with residency leases. When space is freed, the most valuable experts are kept.
- **Who computes:** experts the tier holds run on the GPU. The rest run **on the CPU from the RAM cache**. A measured cost table
  (`place.costs`, 11 terms such as `cpu_fixed_us`, `link_gbps`) decides placement.
- **Unified memory (GB10 / DGX Spark):** the tier *is* the host memory envelope, so the tier and the RAM cache share one pool.
  By the same code path, an AMD unified-memory GPU on ROCm (Strix Halo) behaves this way. Unverified on gfx1151.
- **Vulkan / Metal:** no tier. A "GPU lane" runs a *prompt's* heavy experts on the GPU, holds nothing across layers, and **decode experts run on the CPU**.

## Hiding SSD latency
| Mechanism | What it does | Knob |
|---|---|---|
| Decode prefetch | Each layer predicts the next layer's experts. Up to 64 likely, uncached experts are read SSD → RAM during the gap before the next router, likeliest first, **only if expected to pay off** (chance of use vs share of the read left when the gap ends) | `prefetch.depth` (64) |
| Prefill lookahead | While the GPU computes the next layer's attention and routing, the drive reads predicted experts into RAM. It can borrow other layers' slots | `prefill.lookahead` (1) |
| Warm start | At load, empty tier and RAM slots are filled in expert order. Nothing persists between runs | — |
| Memory admission | Every allocation is admitted against cgroup/MemAvailable (or the Windows commit/job limit). The caches shrink first, so a tight machine runs slower instead of failing | `host.headroom_mib` (512) |
| Long context | KV cache can spill to an SSD directory | `kv.spill_directory` |

## Observability
`ssd.place.layer` telemetry per layer: requests, completions, pending, bytes, **cache results**, wall/wait/compute time and routes
(`docs/ssd-reader-configuration.md`). That's how a real hit rate can be measured (E8).
