# R37: Docker's new VM features: Docker VMM and Docker Sandboxes (`sbx`)
Researched: 2026-12-06 · Status: current · Provenance: direct (Docker blog + docs + sbx-releases on GitHub) + second-hand (Sulat, WindowsForum) where marked

## Docker VMM: Docker Desktop only
- "A new first-party virtualization layer underneath Docker Desktop" ([beta, 2026-08-12](https://www.docker.com/blog/docker-vmm-public-beta/)); **GA 2026-12-01 in Docker Desktop v4.101** for macOS, Windows (x86) and Linux ([GA post](https://www.docker.com/blog/announcing-docker-vmm-ga/)). The Linux part is Docker **Desktop** on Linux, not Docker Engine.
- Not relevant to a headless server running Ubuntu's `docker.io` Engine. It shares its virtualization tech with Sandboxes.

## Docker Sandboxes (`sbx`): agents in microVMs
- Each agent runs in its **own microVM** with a private Docker daemon; microVM isolation launched 2026-01-30 on macOS/Windows ([blog](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/)); Linux supported now ([install](https://docs.docker.com/ai/sandboxes/install/)).
- **Linux requirements:** "Ubuntu 24.04 or later", x86-64 or Arm, **KVM on, and your user in the `kvm` group**. "You don't need Docker Desktop or Docker Engine to use `sbx`." No docker-group or root requirement documented.
- **Install:** `.deb` per release, incl. `DockerSandboxes-linux-amd64-ubuntu2604.deb` (latest stable **v0.55.0, 2026-11-30**, [releases](https://github.com/docker/sbx-releases/releases)); or Docker's apt repo (`get.docker.com` with `REPO_ONLY=1`, then `apt install docker-sbx`). Conflict with Ubuntu's `docker.io` packages is undocumented.
- **Sign-in:** `sbx login` (Docker account, browser OAuth; a personal-access-token route exists for headless use, not read).
- **Price:** local sandboxes + CLI **free, incl. commercial use**; cloud compute pay-as-you-go; org policy management paid ([docs](https://docs.docker.com/ai/sandboxes/)).
- **Commands:** `sbx run --name x claude`, `sbx ls / stop / rm`, `sbx policy init balanced`, `sbx policy allow network <host[:port]>`, `sbx secret set <name>`, `sbx port publish x 8080:3000` (v0.54).
- **Agents:** built-in `claude`, `codex` (v0.55 notes also Cursor, Droid, OpenCode). Custom agents = **Kits** (OCI images, schema v3, `kind: workload`, non-root `agent` user UID 1000, `com.docker.sandbox/sbx@1` capability) ([author docs](https://docs.docker.com/ai/sandboxes/customize/author/build-an-agent/)). **No documented Hermes kit** for local use (Hermes appears only as a cloud Kit, second-hand).
- **Network:** deny-by-default outbound proxy; presets Balanced / Locked Down; ICMP blocked, UDP blocked by default; the default allowlist has broad wildcards (e.g. `*.googleapis.com`) ([security](https://docs.docker.com/ai/sandboxes/security/)).
- **Host services:** reachable as `host.docker.internal` after allowing `localhost:<port>` (e.g. `sbx policy allow network localhost:8000` → `http://host.docker.internal:8000/v1`) ([development workflow](https://docs.docker.com/ai/sandboxes/workflows/development/)). Untested with a server bound to 127.0.0.1.
- **Files:** current directory mounted read-write by default; `--clone` gives a read-only mount + private clone; mountless sandboxes from v0.42.
- **Credentials:** the proxy injects auth headers; "credential values never enter the VM".
- **GPU:** experimental VFIO passthrough, **x86-64 Linux + NVIDIA only**, needs a GPU nothing else uses ([GPU](https://docs.docker.com/ai/sandboxes/configuration/gpu-passthrough/)). **No AMD/ROCm**; passing the 8060S through would take it from the host anyway.

## Cloud Sandboxes (2026-09-24, second-hand: [WindowsForum](https://windowsforum.com/news/docker-cloud-sandboxes-launch-hosted-microvms-for-ai-coding-agents.445887/))
- `sbx move <name> --to cloud` rebuilds the sandbox filesystem on Docker's compute, so **project files leave the machine**. $0.07–1.12/h by size, per second, 24 h cap; $250 launch credit. Retention terms not found.

## Brand context
- Docker's 2026-11-19 rebrand ("not just about containers anymore") centres on Sandboxes + AI Governance ([Sulat](https://news.sulat.com/2026/11/20/docker-rebrand/), second-hand). No independent test of the microVM boundary published.
