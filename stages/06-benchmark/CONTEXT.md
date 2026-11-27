# Stage 06: Benchmark

**Job:** measure, on our own machines, the claims that decisions depend on. Results are the only "ours"-labeled numbers in the repo.

## Experiments
| ID | Question | Machine(s) | Decides |
|---|---|---|---|
| E1 | InferSSD vs colibri vs llama.cpp, same GGUF, 4k prompt: prefill + decode | desktop node (later: 128 GB box) | which engine plays which role |
| E2 | Critic latency: 4k-token draft → verdict, end to end | desktop node | whether the critic loop (M04) is practical; whether to upgrade the GPU |
| E3 | Gate quality: System One probability vs critic verdict on ~200 drafts | desktop + laptop | how often the critic must run |
| E4 | Drafter speed: Qwen3.6-35B (laptop) vs Qwen3.8-Flash-Next (desktop w/ RAM) | both | whether a 128 GB box is needed for the drafter |

## Record format (append to `output/results-log.md`)
`date · machine · engine@commit · model+quant · prompt tokens · prefill tok/s · decode tok/s · notes`

## Feedback
A result that contradicts an R-note or a vendor number becomes a new R-note, and decision is revisited.
