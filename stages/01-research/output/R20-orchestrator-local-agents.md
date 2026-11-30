# R20: Claude orchestrating local agents (SDK, MCP, job queue, registry)
Researched: 2026-11-28 · Status: current · Provenance: direct (Anthropic API reference) + second-hand (search summaries)

## Building blocks found
| Piece | What it gives | Source |
|---|---|---|
| **Claude Agent SDK subagents** | `AgentDefinition` (description, prompt, tools); invoked via the Agent tool; **per-subagent `mcpServers`** scope tools to each worker; several can run in parallel, each with isolated context, returning only a final message | [Anthropic docs: subagents](https://platform.claude.com/docs/en/agent-sdk/subagents) |
| **localagents** (community) | An MCP server giving Claude Code a `run_agent` tool: Claude writes the brief, **a local model (llama.cpp or vLLM) does the work**, Claude reviews; optional git-worktree isolation | [ccebelenski/localagents](https://github.com/ccebelenski/localagents) (small project; check maturity) |
| Local OpenAI/Anthropic endpoints | colibri `/v1/messages` + `/v1/chat/completions`, InferSSD `/v1`, vLLM OpenAI server | R07, R08, R19 |
| Home Assistant **MCP server** (official) | Agents control devices and read state; needs an admin user by default, OAuth 2.0 + PKCE; supports a subset of MCP | [home-assistant.io MCP server](https://www.home-assistant.io/integrations/mcp_server/) (R23) |
| Messages API MCP connector | Only reaches remote URL servers, **not the LAN** | R12 |

## Gap found
**No ready-made persistent job queue** for long or unattended agent jobs (retries, scheduling, results) was found in the Claude tooling. Build a thin layer: a queue (e.g. Redis/SQLite-backed)
feeding local worker processes, exposed to Claude as MCP tools (`submit_job`, `job_status`, `job_result`).

## Design pattern for REQ-01/REQ-04
- The **orchestrator** (Claude via the Agent SDK) runs on the always-on box, as a service, not on the laptop, so it's reachable 24/7 over the VPN.
- **Agent registry:** one folder per agent/tool (manifest + MCP server). New owner projects register by adding a manifest. This mirrors the ICM convention.
- **Governance hook (REQ-03):** every call that sends data to Claude passes through one local function/proxy (`gate(payload) → allow/redact/deny`). The owner implements it later.

## Hermes Agent and n8n with a local server (2026-11-30)
- **Hermes Agent (Nous Research):** uses any **local OpenAI-compatible endpoint**: vLLM (`http://localhost:8000/v1`, key blank), Ollama (`:11434/v1`), LM Studio, llama.cpp. Choose "Custom endpoint" (or `hermes --provider custom --model <id>`); the model list comes from `/v1/models`.
  - Playbooks exist from NVIDIA ([DGX Spark/Station](https://build.nvidia.com/playbooks/hermes-agent), vLLM 0.31, validated 2026-10-21) and **AMD ROCm** ([ATOM guide](https://rocm.docs.amd.com/projects/atom/en/main/hermes_agent_guide.html), [AMD Developer Cloud + vLLM](https://www.amd.com/en/developer/resources/technical-articles/2026/deploying-hermes-agent-for-free-on-amd-developer-cloud-with-open.html)).
  - [Ollama integration](https://docs.ollama.com/integrations/hermes.md).
- **n8n (self-hosted, Docker):**
  - Local models go through the **OpenAI Chat Model node with a custom base URL** (vLLM / Ollama `/v1`; from Docker use `host.docker.internal`).
  - The **Ollama Model node has no tool support**, so it can't drive the AI Agent node; use it only with Basic LLM Chain ([guide](https://massivegrid.com/blog/n8n-flowise-local-llm-instead-of-api/)).
  - Reported problems: AI Agent node + some OpenAI-compatible servers ([vLLM thread](https://community.n8n.io/t/ai-agent-node-doesnt-work-with-vllm-openai-api/139060), [llama-cpp-python 404s](https://community.n8n.io/t/feature-request-help-need-a-generic-http-chat-model-node-to-connect-llama-cpp-python-to-ai-agent-openai-node-throws-404/226146)). Tool calling needs the server's tool-call parser enabled.
  - The Anthropic Chat Model node is supported for Claude.
