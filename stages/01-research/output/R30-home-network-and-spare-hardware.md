# R30: Home network and spare hardware on hand (router, ISP, Raspberry Pi)
Researched: 2026-12-02 · Status: current · Provenance: direct (vendor and ISP support pages) + owner inventory (2026-12-02)

## TP-Link Archer BE800 (owned, not in use)
- Wi-Fi 7 tri-band (BE19000): 6 GHz 11,520 Mbps, 5 GHz 5,760 Mbps, 2.4 GHz 1,376 Mbps ([TP-Link](https://www.tp-link.com/en/products/details/Archer-BE800.html), [B&H](https://www.bhphotovideo.com/c/product/1788070-REG/tp_link_archer_be800_be19000_tri_band.html)).
- Wired ports:
  - **1 × 10 Gbps RJ45 WAN/LAN**;
  - **1 × 10 Gbps SFP+/RJ45 combo WAN/LAN**;
  - **4 × 2.5 Gbps LAN** (two can be aggregated to 5 Gbps);
  - 1 × USB 3.0.
- The two 10G ports **can't both be WAN at once** ([TP-Link SG](https://tp-link.com/sg/products/details/archer-be800.html)). So: one 10G port = WAN, the other 10G port = a **10 Gbps LAN port**. The MS-S1 MAX's 10GbE (RTL8127, R29) can link at full speed there.
- Admin: web UI (`tplinkwifi.net` or the LAN gateway IP) or the TP-Link Tether/Deco app. A cloud account is optional.

## Google Fiber with your own router
- You may use your own router on **1 Gig and 2 Gig** residential plans. The router's WAN connects by Ethernet to the **Fiber Jack** (or the top port of an apartment wall plate) and gets its WAN address by **DHCP** ([Google Fiber: use your own router](https://support.google.com/fiber/answer/2446100?hl=en), [gfiber.com](https://gfiber.com/support/en/answer/1816/)).
  - An older help page says residential customers must use the provided Network Box. The newer page above is taken as current.
- **2 Gig / multi-gig** plans ship a GFiber router. Your own router goes behind it with the GFiber router in **bridge mode** ([About bridge mode](https://support.google.com/fiber/answer/12091742)).
- With your own router, Google supports the line only up to the Fiber Jack. Securing the network is the owner's job (same page).
- The owner's plan tier and what currently serves the house (Fiber Jack alone vs a GFiber router) are **unknown**: check the Google Fiber account or the device label.

## Raspberry Pi (owned, unconfigured)
- Owner's description: 2014; HDMI, micro-USB power, AV jack, Ethernet, 4 × USB.
  - That form factor matches the **Raspberry Pi 1 Model B+ (2014)**: ARMv6, 512 MB RAM, 100 Mbit Ethernet.
  - It also matches the **Raspberry Pi 2 Model B (2015)**: ARMv7, 1 GB, 100 Mbit Ethernet.
  - The model name is printed on the board. *Identification not verified.*
- **Home Assistant:** neither model can run current Home Assistant.
  - HA deprecated 32-bit i386/armhf/armv7 in May 2025 ([HA blog](https://home-assistant.io/blog/2025/05/22/deprecating-core-and-supervised-installation-methods-and-32-bit-systems/)).
  - HA OS 17.0 removed the Pi 2 target ([release notes](https://github.com/home-assistant/operating-system/releases/tag/17.0)). The Pi 1 (ARMv6) was dropped earlier still.
  - So REQ-09 (Home Assistant) needs a 64-bit box (R23, M12 phase 2).
- **What it can still do:** light 32-bit Linux jobs on Raspberry Pi OS (Legacy/Lite) with no GPU or AI work. Examples: a LAN watchdog that pings the brain box and alerts, a Wake-on-LAN sender, or a DNS filter.
- **Missing parts to run it:** a microSD card (≥ 8 GB) and a 5 V micro-USB supply (≥ 2 A).

## Other owner items (2026-12-02)
- **Cat 8 Ethernet cable:** rated beyond 10GBASE-T, so it's fine for 10GbE over short runs. Cat 8 is overkill; Cat 6/6A also does 10G at home lengths.
- **Desktop (RTX 3060):** still down. Its **monitor, keyboard and mouse** can serve the brain box for BIOS and install, because the MS-S1 MAX has no screen and the laptop can't act as a monitor.

## Phones (owner, 2026-12-02)
- **Samsung Galaxy S23+**: the owner's daily phone; **don't reflash it or turn it into a server**. Role: client only (Tailscale, an SSH app, the Hermes chat app, approvals).
- **Samsung Galaxy S21 (spare)**: arm64 (aarch64) Android. Usable as a small always-on helper:
  - **Hermes runs on aarch64 Android through its Termux APT package** ([Hermes install docs](https://hermes-agent.nousresearch.com/docs/getting-started/installation); Termux from F-Droid/GitHub, not the old Play Store build).
  - It has a **built-in battery (a free UPS)**, Wi-Fi, and **cellular if a SIM is fitted**. So it can still alert you when the home internet or power fails. The Pi can't.
  - With a cheap prepaid SIM it can provide the **separate phone number a Signal bot needs** (R31: signal-cli). Registering that number needs a one-time SMS/voice code.
  - Caveats:
    - It is past or near the end of Samsung's security updates (*unverified for this exact unit*), so don't store keys on it beyond what its job needs.
    - Keep it plugged in with Samsung's **battery protection (charge limit ~85%)** on, to avoid battery swelling.
    - Android may kill background apps. Exempt Termux from battery optimization and use `termux-wake-lock`.
