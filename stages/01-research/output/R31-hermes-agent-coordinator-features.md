# R31: Hermes Agent as a local coordinator (features that matter for our setup)
Researched: 2026-12-02 · Status: current (Hermes moves fast; re-check before P10) · Provenance: direct (official docs, [llms.txt](https://hermes-agent.nousresearch.com/docs/llms.txt) and llms-full.txt)

Complements R20 (Hermes on a local OpenAI-compatible endpoint) and R29 (install, ≥ 64K context).

## Where it runs and how you reach it
- One **gateway** process owns the sessions. `hermes` in a terminal **attaches** to the gateway. Closing the terminal or dropping SSH detaches without cancelling the work, and background subagents keep running ([CLI docs](https://hermes-agent.nousresearch.com/docs/user-guide/cli)).
- **Clients:**
  - the terminal CLI/TUI;
  - **Hermes Desktop**, a native app for macOS, **Windows** and Linux, which can register **several Hermes instances** and reach a remote gateway in SSH mode ([Desktop](https://hermes-agent.nousresearch.com/docs/user-guide/desktop), [multi-connection](https://hermes-agent.nousresearch.com/docs/user-guide/multi-connection-desktop));
  - a web dashboard;
  - messaging apps.
- Install targets: Linux, macOS, WSL2, and **native Windows** ([Windows guide](https://hermes-agent.nousresearch.com/docs/user-guide/windows-native)).
- **Messaging gateway:** 19 platforms built in, plus plugins ([Messaging](https://hermes-agent.nousresearch.com/docs/user-guide/messaging)).
  - Built-in examples: Telegram, Discord, Slack, WhatsApp, **Signal** (a bot through the signal-cli daemon, which needs its own phone number), SMS, Email, Matrix, **Home Assistant**, and Webhooks.
  - Setup: `hermes gateway setup` / `hermes gateway install`.
  - Allowlists per platform (`TELEGRAM_ALLOWED_USERS`, …) or for the whole gateway (`GATEWAY_ALLOWED_USERS`).
- **API server:** the gateway can also serve an OpenAI-compatible API (`/v1/chat/completions`, `/v1/runs`) on port 8642.
  - It's off unless `API_SERVER_ENABLED=true`. Binding beyond 127.0.0.1 requires `API_SERVER_KEY` ([API server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server)).
  - Other tools (Claude Code, n8n, Open WebUI) can send work to Hermes through it.
- **Voice:** CLI, Telegram and Discord ([voice mode](https://hermes-agent.nousresearch.com/docs/user-guide/features/voice-mode)).

## Models and providers
- Providers: Nous Portal, OpenRouter, OpenAI, **Anthropic**, Google, or any **OpenAI-compatible endpoint** (our vLLM).
- **Fallback providers:** automatic failover when the primary model is down ([fallback](https://hermes-agent.nousresearch.com/docs/user-guide/features/fallback-providers)).
- **Delegation** (`delegate_task`) spawns isolated child agents ([delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation)).
  - `delegation.max_concurrent_children` defaults to **10**; `max_spawn_depth` defaults to 1 (no grandchildren).
  - **Children can use a different model than the parent:** `delegation.provider`/`delegation.model`, or `delegation.base_url` + `delegation.api_key` + `delegation.model` for any OpenAI-compatible endpoint.
  - Strategy plugins: `model_map` (a named model per task) and `profile_routes` (a Hermes profile per task).
  - A pinned child with no fallback **fails loudly** instead of borrowing the parent's route.

## Running commands on other machines
- **Terminal backends:** local, **Docker**, **SSH**, Daytona, Modal, Vercel Sandbox.
- The SSH backend needs `TERMINAL_SSH_HOST` and `TERMINAL_SSH_USER`, with an optional `TERMINAL_SSH_KEY` ([configuration, SSH backend](https://hermes-agent.nousresearch.com/docs/user-guide/configuration)).
- A Hermes **profile** with an SSH backend lets the coordinator work on another machine, such as the RTX 3060 desktop, through a dedicated account there.

## Safety controls
- **Dangerous-command approval** (`approvals.mode`) ([security](https://hermes-agent.nousresearch.com/docs/user-guide/security)):
  - `smart` (default): a cheap auxiliary model auto-approves low-risk commands, denies risky ones, and asks you when unsure;
  - `manual`: you approve every flagged command;
  - `off`: no checks (YOLO).
- Unattended contexts (`cron_mode`, `single_query_mode`, `unattended_mode` for webhooks and the API server) **deny by default**.
- `approvals.deny` takes glob patterns that are blocked **always**, even in YOLO mode.
- `skills.write_approval` gates edits to agent-written skills.
- Egress controls:
  - an egress proxy (iron-proxy) that injects credentials;
  - **Docker network egress isolation**, so the sandbox reaches only allowlisted hosts ([egress](https://hermes-agent.nousresearch.com/docs/user-guide/egress)).
- Chat replies have secrets and phone numbers redacted by default.
- **Not found in the docs:** a built-in switch that pauses for your approval before a prompt is sent to a *cloud model provider*. An "ask before anything goes to Claude" rule has to be built from these parts:
  - don't give Hermes an Anthropic key;
  - send Claude calls through one gated tool;
  - use egress isolation.
