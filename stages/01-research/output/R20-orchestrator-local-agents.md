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
