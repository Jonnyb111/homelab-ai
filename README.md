# Home Lab AI: Scoping & Budget

Goal: a local AI box that can (1) run [colibri](https://github.com/Jonnyb111/colibri)
(fork of [JustVugg/colibri](https://github.com/JustVugg/colibri)), (2) run a fast
"daily driver" model for agent work (eventually "running a small company"), and
(3) support **model correction**: fine-tuning / evaluating a local model.

Research date: **2026-11-26** (day before Black Friday). Every price is a
snapshot during the 2026 memory shortage, when RAM/SSD prices rose 50–100%+. Re-check the links
before buying.

| Doc | What's in it |
|---|---|
| [docs/hardware-options.md](docs/hardware-options.md) | The 3 boxes you named + cheaper alternatives, with live price links |
| [docs/budget.md](docs/budget.md) | Budget tiers, cheapest entry, running costs |
| [docs/colibri-fit.md](docs/colibri-fit.md) | What colibri actually needs and measured speeds on each box |
| [docs/model-plan.md](docs/model-plan.md) | Model candidates (MoE) for the "run a company" agent |
| [docs/open-questions.md](docs/open-questions.md) | Decisions still needed from you |
| [docs/video-notes.md](docs/video-notes.md) | Notes from Kai's "Every Ways to Get 128GB VRAM" video (Oct 2026) |
| [docs/wici-integration.md](docs/wici-integration.md) | WiCi One + InferSSD, InferSSD vs colibri, and the hybrid "giant-model critic" design |

## TL;DR recommendation

1. **Buy 128 GB, not 64 GB.** 64 GB can't comfortably hold a 120B-class MoE
   model and leaves colibri little room for its expert cache.
2. **Cheapest sensible entry: a 128 GB Ryzen AI Max+ 395 mini PC for about $3,300**
   (Black Friday: ACEMAGIC F9A $3,299; Bosgame M5 ~$3,300–3,600). It's the same chip
   and the same 128 GB as the Beelink GTR9 Pro and the AMD Halo Dev Platform, for $700–1,000 less.
3. **Pay more (≈$4,000–4,200) only for a specific feature**: the AMD Halo Dev
   Platform for official AMD/Linux support, or the Beelink GTR9 Pro for **dual 10GbE**
   (useful if you later cluster a second box with colibri's cluster mode).
4. **Skip the DGX Spark ($6,950 for 128 GB) for now** unless fine-tuning on
   CUDA is your main job. It's ~1.8× better for colibri's huge-model streaming
   (3.33 vs 1.83 tok/s on GLM-5.2), but both are "batch/overnight" speeds. Rent an H100
   (~$2–3/hr) for the occasional LoRA run. Spending $3,600+ on a Spark only pays off after
   1,000+ GPU-hours.
5. **Run Linux, not Windows** (Windows caps Strix Halo GPU memory at 96 GB), and benchmark
   inference engines: [Kai's video](docs/video-notes.md) shows a 160k-token prompt going from 23 min to 2 min on the same box.
6. **If you already own a PC with a ≥12 GB GPU**, adding 64 GB RAM (~$930) runs the 3-bit build of
   Qwen3.8-Flash-Next at ~50–60 tok/s. That's the cheapest way to validate the plan before spending $3,300.
7. **WiCi:** use **InferSSD** (WiCi's free Apache-2.0 engine) alongside colibri, and skip the WiCi One hardware for now.
   InferSSD's prompt-reading speed makes a **763B-model critic** review a draft in under a minute, which is the core of a
   model-correction loop ([design](docs/wici-integration.md)). If that loop is central, the DGX Spark becomes more attractive:
   it's the only 128 GB box with published numbers for both engines.
8. **Architecture:** a fast resident MoE model (gpt-oss-120B / Qwen3.5-122B-A10B /
   Qwen3.6-35B-A3B, 20–70 tok/s) handles day-to-day agent work, and colibri's 300B–744B
   streaming models act as a slow "senior reviewer" for hard decisions. A
   1.8 tok/s model can't run a company's real-time loop alone.

## Next steps

- [ ] Answer [open questions](docs/open-questions.md), especially what "model correction" means for you
- [ ] (Optional, $10–30) Rent a cloud GPU for an afternoon to try candidate models before buying
- [ ] Buy the box (Black Friday/Cyber Monday window: Nov 27–Dec 1)
- [ ] Bring-up: Ubuntu, `./start-here.sh` for colibri, llama.cpp/vLLM for the daily driver
- [ ] Benchmark & log results in `benchmarks/` (and upstream to colibri's issues: no Strix Halo
      data exists yet for DeepSeek V4 Flash / MiMo)
