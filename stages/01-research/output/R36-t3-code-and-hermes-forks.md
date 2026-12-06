# R36: T3 Code as a laptop interface, and the forks that add Hermes
Researched: 2026-12-06 · Status: current · Provenance: direct (GitHub READMEs, FORK.md, remote-access docs) + second-hand (Better Stack, Flavio Copes)

## What T3 Code is
- An open-source desktop/web **front end for coding agents** (Claude Code, Codex, and "any ACP agent"), not a model ([pingdotgg/t3code](https://github.com/pingdotgg/t3code), [Better Stack](https://betterstack.com/community/guides/ai/t3-code/), [Flavio Copes](https://flaviocopes.com/t3-code)). Upstream: 90.3k stars (2026-12-06).
- **Server + client split:** `npx t3@latest` starts a server and opens the web app. Remote use is documented: `t3 serve --lan`, `t3 pair`, `t3 serve --tailscale-serve`, or the desktop app's "Add environment → SSH", which installs the server under `~/.t3/runtime` on the remote host. **The agent runs where the server runs**, so a Windows laptop can drive agents on a Linux box.
- Windows install: `winget install T3Tools.T3Code`, `scoop install extras/t3code`, or the PowerShell installer.
- Upstream README lists generic ACP support (`docs/user/providers-acp.md`, not read); Hermes isn't named.

## Hermes forks (2026-12-06)
| Fork | Hermes wiring | Remote (server on Linux, UI on Windows) | Install | Activity | Notes |
|---|---|---|---|---|---|
| [NateWeav/t3code-hermes](https://github.com/NateWeav/t3code-hermes) | Native ACP provider; server spawns `hermes acp` | **Yes**: `npx t3-hermes@nightly service install` + `pair --tailscale`; listens on 127.0.0.1:4773 | Nightly installers incl. Windows (unsigned); separate `~/.t3-hermes` | 10 stars; auto-merges upstream nightlies | Verified against Hermes **v0.20.x** (we run v0.23.6: untested). "Remote code execution by design": bind private, no Funnel |
| [jarmen423/t3code](https://github.com/jarmen423/t3code) | ACP provider (Hermes, Devin, Muse Code), full model catalog | Yes (upstream remote docs) | Unsigned releases | 1 star | Low adoption |
| [aaditagrawal/t3code](https://github.com/aaditagrawal/t3code) | `hermes-acp` | — | Source only | **Archived 2026-10-10** | Says upstream now covers it |
| [BadTechBandit/t-hermes](https://github.com/BadTechBandit/t-hermes) | Local ACP; remote over SSH | GUI can't add remote projects (REMOTE.md) | Source; macOS-focused | 15 stars | No Windows path |
| jerematix-homelab/t3code-hermes | "server-side Hermes ACP" | ? | ? | — | HTTP 404 on 2026-12-06 |

## Fit for our setup (Hermes v0.23.6 as `tachikoma` on section9, Windows laptop)
- With **Claude Code** on the laptop: plain upstream works today.
- With **Hermes (local model)**: run the T3 server **on section9 as the agent account**, bound to Tailscale, and connect from the laptop app or browser.
  1. First choice: **upstream + generic ACP** pointing at `hermes acp` (avoids an unsigned fork). Unverified until `providers-acp.md` is read and tested.
  2. Fallback: **NateWeav/t3code-hermes** (only fork with a Windows installer, a systemd service and Tailscale pairing). Test its ACP handshake with v0.23.6 first.
- Security: a pairing = full control of that account. Use `t3 pair --tailscale` (not the T3 Connect cloud relay), `--scope` pairings, no `terminal:operate` unless needed, never Funnel. Running it as the agent account keeps the agent's limits (no sudo/docker).
