# R24: 24/7 operation and private remote access
Researched: 2026-11-28 · Status: current · Provenance: second-hand (2026 comparison articles; plan limits conflict, so verify on vendor pages)

## Private VPN options (REQ-08)
| Option | What it is | Cost / limits (reported) | Trade-off |
|---|---|---|---|
| **Tailscale** | Managed WireGuard mesh | Free Personal plan: most sources say **up to 6 users, unlimited devices** (pricing restructured Apr 2026; one source says 3 users/100 devices) | Easiest; coordination server is Tailscale's |
| **Headscale** | Self-hosted Tailscale control server | Free; you run it (needs a reachable host) | Full control; more upkeep |
| NetBird | Mesh VPN, cloud or self-hosted | Cloud free: 5 users / 100 machines | Similar to Tailscale |
| Raw WireGuard | Point-to-point tunnels | Free | Most setup; one port forwarded |
Sources: [bitdoze: NetBird vs Headscale vs Tailscale](https://www.bitdoze.com/netbird-vs-headscale-vs-tailscale/) · [selfhosting.sh](https://dev.to/selfhostingsh/headscale-vs-tailscale-self-hosted-control-plane-1h1f) · [kunalganglani](https://www.kunalganglani.com/blog/tailscale-vs-wireguard) · [Hackaday 2026-08](https://hackaday.com/2026/08/10/linux-fu-heads-or-tails-for-vpn/)
**Choice for REQ-08:** Tailscale (or Headscale later). **No ports open to the internet.** Keep the colibri/InferSSD/vLLM/HA endpoints bound to the tailnet and LAN only.

## 24/7 basics (REQ-07), estimates to verify at build time
- **UPS** for the brain box + NAS + router: line-interactive, sized for ~300–400 W with 5–10 min runtime plus clean shutdown (NUT). Price TBD (research at phase 2).
- **Power cost:** Strix Halo ~100 W average + NAS ~30–40 W (4 HDDs) + small HA box ~10 W ≈ ~150 W → ~108 kWh/month → **~$18/month at $0.17/kWh** (plug in your rate).
- **Recovery:** BIOS "power on after AC loss", services as systemd units with restart, health checks and alerts (e.g. uptime monitor to your phone over the tailnet).
- **Updates:** scheduled maintenance window; snapshot before upgrades (ties to R22 snapshots).
