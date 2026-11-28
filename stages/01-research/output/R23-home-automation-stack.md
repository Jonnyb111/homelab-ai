# R23: Home automation from scratch, agent-controllable and local
Researched: 2026-11-28 · Status: current · Provenance: direct (Home Assistant docs via search) + second-hand guides

## Recommended stack (to verify at build time)
| Layer | Choice | Notes | Source |
|---|---|---|---|
| Hub | **Home Assistant** (HA OS) | Run it on a small dedicated always-on box for reliability, or as a VM on the brain box (cheaper, but a single point of failure) | [Wikipedia](https://en.wikipedia.org/wiki/Home_Assistant) |
| Agent control | **Official HA Model Context Protocol Server** integration | Agents (Claude, local) control devices and read state. Admin user by default (restrict via Configure). OAuth 2.0 + PKCE. Subset of MCP | [HA MCP server docs](https://www.home-assistant.io/integrations/mcp_server/) |
| HA as MCP client | HA "Model Context Protocol Client" integration | Lets HA's own assistant call our MCP tools | [HA MCP client](https://home-assistant.io/integrations/mcp) |
| Local voice | **Wyoming** protocol: Whisper (faster-whisper) STT → Assist → local LLM conversation agent (e.g. our vLLM/colibri endpoint) → Piper TTS; openWakeWord | Each service can run on another machine; GPU answers in ~2–4 s per guides | [joekarlsson](https://www.joekarlsson.com/blog/local-voice-ai-home-assistant-gpu/) · [insiderllm](https://insiderllm.com/guides/home-assistant-local-llm-guide/) |
| Permissions | "Acts as user" on the voice pipeline | The assistant can only do what that HA user can | [botmonster](https://botmonster.com/smart-home/build-private-local-ai-voice-assistant-2026/) |
| Radios | Zigbee / Thread / Matter USB coordinator | Pick devices by protocol; Matter-over-Thread for new gear | (prices to research at build time) |
Community MCP alternatives: [ha-mcp](https://github.com/homeassistant-ai/ha-mcp), hass-mcp.
