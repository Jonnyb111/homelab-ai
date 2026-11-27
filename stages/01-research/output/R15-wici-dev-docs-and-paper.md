# R15: WiCi developer docs + WiCi research paper: the two data paths
Researched: 2026-11-27 · Status: current · Provenance: direct. Developer portal https://developer.wici.ai ("Launch preview · July 2026", a single-page app;
text extracted from its embedded content) and the paper [arXiv 2608.24204](https://arxiv.org/abs/2608.24204) (Shen, Li, Xu, Meng; 25 Aug 2026; contact hello@wici.ai).
Both were read after this environment was allowed `developer.wici.ai`, `wici.ai` and `arxiv.org`.

## Three ways in, one GPU (developer portal: Architecture)
"Your application connects through the Inference API, WiCi SDK, or GPU Driver. WiCi Runtime schedules the resulting workloads and manages
compute and memory on WiCi One." The **GPU Driver is "API remoting, not vGPU partitioning."**

| Path | Status | What crosses the Wi-Fi link |
|---|---|---|
| **Inference API** (`http://wici.local:8787`; `/v1/responses`, `/v1/chat/completions`, `/v1/models`, `/v1/capabilities`, `/v1/realtime`; Bearer *Device Token*) | Available | Prompts, tokens, audio/frames. **Weights never leave the box** |
| **SDK** (TypeScript/Python `WiciClient`, Swift) | Available (beta) | Same as API. **SDK v0.5.0-beta.2 needs an authorized GitHub account; no public npm/PyPI yet** |
| **GPU Driver** (Remote CUDA proxy, Vulkan ICD, Windows CUDA/NVENC) | **Preview**, only validated workloads | CUDA driver calls + buffers (and model tensors on first load) |
| API compatibility gateway (`ai-gateway`) | Listed | OpenAI, **Anthropic**, Gemini protocols routed locally |
- Default model ID `wici-assistant` (the Q&A pipeline runs ASR → **Gemma** → TTS on the box). Product captures: WiCi One app 0.3.4 shows an **RTX 5090 with 22.8 / 31.8 GB VRAM resident**.
- **"Run coding agents against local models": public integration guide in development.** "The model-serving endpoint, authentication flow, supported agent
  clients, and runnable acceptance test are not documented yet."
- Pairing: `wici pair` discovers `_wici._tcp` and stores a scoped token (macOS Keychain). An unpaired box has a 15-minute first-pair window after each startup.

## API/SDK path: memory hierarchy on the box ("SSD: the new VRAM")
| Tier | Holds (WiCi's words) |
|---|---|
| VRAM, compute tier | "Active layers · Hot experts · KV cache · Immediate tensors" |
| RAM, warm tier | "Reusable state · Fast restore · Staging cache" |
| SSD, capacity tier | "Full model weights · Cold experts · Dormant workloads" |
- **SSD Llama** (the `ssd-llama` runtime; mechanics in R14): "Large sparse models can keep hot experts in a protected VRAM cache while colder experts remain available from SSD-backed storage."
- **Multitask Scheduler**: keeps managed CUDA service processes alive while **parking and restoring** whole model groups between VRAM, RAM and SSD.
  Example: "qna resident · spatial parked · no process restart". The endpoints stay stable while residency changes.
- WiCi's own caveat: "**Capacity and performance are separate claims.** SSD bandwidth, model access patterns, cache hit rate, and restore latency determine
  whether a specific model is interactive. WiCi validates model profiles rather than implying that every model runs at pure-VRAM speed."
- "Wi-Fi is not PCIe, and a compatibility layer cannot make every fine-grained GPU workload efficient automatically."

## Driver path: the research paper (arXiv 2608.24204)
- **Design:** WiCi intercepts the **CUDA driver API** in user space (the level all of runtime, cuDNN and CUTLASS go through) and forwards calls over **TCP** to a
  "GPU router". A fatbin parser recovers kernel names and arguments. One server thread per client gives a native CUDA context per app, so multi-client works naturally.
- **Problems they measured:** model tensors live on the client, so loading Falcon-40B took ~85 s locally vs **~1,380 s over Wi-Fi**. LLM inference makes
  hundreds to thousands of driver calls per second (~20,000 for one 180-token Qwen3-VL-8B answer), and each costs a millisecond-level Wi-Fi RTT.
  Median remote call was **483× slower** than local.
- **Fixes:** (1) **model caching**: an MD5 per tensor, and the server keeps popular models on its disk (the top-10 HF models ≈ 250 GB), so they're sent once.
  It cut model load time 23–36%. (2) **function batching**: −80.4% RTTs. (3) **trace replay**: a token's fixed call sequence is recorded and replayed with one RTT,
  a further −20.4% RTTs and **+52% token rate** on its own.
- **Testbed:** i7-14700K, 32 GB, **RTX 4090D 48 GB**, wired to the router. Clients are a Raspberry Pi 5 16 GB on **Wi-Fi 6** (AX200).
- **Results (fraction of running natively on the 4090D):**

| Workload | WiCi driver path vs native |
|---|---|
| Qwen-8B GGUF token rate | **0.33–0.36** (≈39× the Pi running it locally) |
| Falcon-40B GGUF token rate | **0.66–0.72** (bigger model, more GPU time per call, so less overhead) |
| Qwen3-VL-8B image understanding | 0.285 |
| CNN training sample | 0.796 |
| TTFT vs Pi-local | up to −90% |
| Signal −47 → −58 dBm | −9% (8B), −1.6% (40B) |
| Two clients | A: 65 → ~35 tok/s while B (40B) runs at ~11–15 tok/s; they share the link |
- **Limits stated:** models must fit in GPU memory on this path (40B in 48 GB); the paper has **no SSD expert streaming**. Rendering-type workloads need more work.
  GPU traffic **competes with normal Wi-Fi traffic** (they pick an idle 5 GHz channel).
