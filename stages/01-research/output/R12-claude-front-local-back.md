# R12: Claude as front end, local models as back end
Researched: 2026-11-27 · Status: current · Provenance: direct (Anthropic API reference bundled with Claude Code, price table cached 2026-11-03) + colibri docs

## Current Claude models (first-party API, $ per million tokens)
| Model | ID | Input | Output | Cache read | Context |
|---|---|---:|---:|---:|---|
| Claude Opus 5.5 (default, most capable Opus) | `claude-opus-5-5` | 4.00 | 20.00 | 0.20 | 1M |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 2.00 | 10.00 | 0.10 | 1M |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 0.10 | 0.50 | — | 1M |
| Claude Fable 5.2 (most capable overall) | `claude-fable-5-2` | 8.00 | 40.00 | 0.20 | 1M |
Haiku 5.5 is $0.50/$2.50 beyond 100K-token prompts. Live prices: [platform.claude.com pricing](https://platform.claude.com/docs/en/about-claude/pricing).

## Harness options for "Claude talks, local hardware acts"
| Option | Runs where | Local tools | Note |
|---|---|---|---|
| **Claude Agent SDK** (`claude-agent-sdk`) | Your machine | Built-in file/bash tools + **MCP servers** (incl. local stdio) + subagents | Claude Code as a library; best fit for "Jarvis" |
| **Claude Code** itself | Your machine | MCP servers, hooks, skills | Already usable today |
| Messages API + Tool Runner | Your machine | Custom tools you write (e.g. an HTTP call to colibri) | Thin, full control |
| Messages API **MCP connector** | Anthropic's side | Remote **URL** MCP servers only | ⚠ It can't reach LAN-only servers. Use the local harnesses above for home-lab tools |

## Local endpoints Claude-side tools can call
- colibri `/v1/messages` (Anthropic-shaped) and `/v1/chat/completions`, with tool calling on Qwen3.6/3.8, GLM, DeepSeek V4, Kimi, MiMo (R07).
- InferSSD `/v1` (OpenAI-shaped), one request at a time (R08).
- colibri System One `/v1/systemone` for calibrated yes/no gates.

## Rough monthly cost of the front end (estimate, ignoring the cache-write premium)
Assume 200 interactions/day, each with ~20k input tokens (18k cached system/tools/history + 2k new) and ~1k output:

| Model | Per interaction | ~Per month |
|---|---:|---:|
| Sonnet 5.5 | 18k×$0.10 + 2k×$2 + 1k×$10 per M ≈ $0.016 | **~$95** |
| Opus 5.5 | 18k×$0.20 + 2k×$4 + 1k×$20 per M ≈ $0.032 | ~$190 |
| Haiku 5.5 | ≈ $0.0025 | ~$15 |
Every long or bulk action pushed to local models comes off this bill.

## ⚠ Policy note
If Claude's outputs are used as **training labels** for the local model (judge/critic role in M07), check Anthropic's usage policy and commercial terms on
using outputs to train models first. The purely local critic path (InferSSD/colibri) avoids the question.
