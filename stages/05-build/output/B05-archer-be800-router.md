# B05: TP-Link Archer BE800, reset → staged setup → swap day
Router: TP-Link Archer BE800 (Wi-Fi 7; 2 × 10G + 4 × 2.5G), per **D-026**. Facts: **R30**. Plan: M13.
**Never write the admin password, Wi-Fi password or any MAC/serial into this repo** (CLAUDE.md rule 6).

**Why two stages:**
- **Stage A** (now) gets the BE800 fully configured while the house keeps using the Google Fiber router. Nothing in the house changes.
- **Stage B** (swap day) only moves cables. Do it on a day with **no** box changes (not during B04 P2–P9), so a problem is easy to place.

## Port plan (decide once)
| BE800 port | Goes to |
|---|---|
| **10 Gbps RJ45 WAN/LAN** | **WAN** → Fiber Jack (or the GFiber router in bridge mode) |
| **10 Gbps SFP+/RJ45 combo** | **Brain box** (MS-S1 MAX 10GbE port 1), via the Cat 8 cable |
| 2.5 Gbps LAN 1–4 | laptop when docked · NAS later (until a 10G switch) · Raspberry Pi · spare |
| Wi-Fi 7 | laptop, phones (S23+, S21), and Even G2 through the phone |

## Stage A: reset and configure (house untouched)
1. [ ] **Power** the BE800 and wait ~2 min.
2. [ ] **Factory reset:** with a pin, hold the recessed **Reset** button for **more than 10 seconds** until the LEDs change, then wait ~2 min for the reboot ([TP-Link reset FAQ](https://www.tp-link.com/support/faq/497)).
3. [ ] **Uplink for staging (optional, for the firmware download):** cable **BE800 10G WAN port → a free LAN port on the current Google router**.
   - The BE800 then has internet behind the Google router. That's a temporary double NAT and harmless.
   - The house Wi-Fi is not affected.
4. [ ] **Connect the laptop** by Ethernet to a BE800 **2.5G LAN** port, or join the BE800's default Wi-Fi (name and password on the bottom label).
5. [ ] Open **http://tplinkwifi.net** (or `http://192.168.0.1`).
   - **Create the admin password** and save it in the password manager.
   - If the page won't load, the TP-Link **Tether** app can run the same Quick Setup.
6. [ ] **Quick Setup:**
   - Time zone: America/New_York.
   - Internet connection type: **Dynamic IP** (what Google Fiber needs).
   - TP-Link ID / cloud: **skip**.
   - Wi-Fi: see step 7.
7. [ ] **Wi-Fi names during staging:** use a **temporary** name (e.g. `lab-staging`) with a strong password. Two routers broadcasting the same name at once confuse devices. On swap day you rename it (Stage B).
   - Smart Connect (one name for all bands): **on**.
   - Security: **WPA2/WPA3 mixed** on 2.4/5 GHz; **WPA3** on 6 GHz (required there).
8. [ ] **Firmware:** Advanced → System → Firmware Update → **check online**, install, wait for the reboot.
9. [ ] **Lock it down:**
   - **WPS off**, **UPnP off**.
   - **Remote management off**, cloud remote access off.
   - **No port forwards** (all remote access is Tailscale, REQ-08).
   - Change the default **admin** login if offered.
10. [ ] **LAN/DHCP:**
    - Keep the LAN at **192.168.0.1/24**. It's the TP-Link default, and it differs from the Google router's subnet, so staging behind it doesn't clash.
    - DHCP pool e.g. **.100–.199**, leaving room for reservations.
11. [ ] **Guest network** (optional, later): for visitors and IoT gadgets, isolated from the LAN.
12. [ ] **Back up the config:** Advanced → System → Backup & Restore → **Backup**. Save the file on the laptop (not in the repo).

**Gate A:**
- The laptop on `lab-staging` reaches the internet.
- Firmware is current; WPS, UPnP and remote management are off.
- The config backup is saved.
- The house Wi-Fi works exactly as before.

## Stage B: swap day (house moves to the BE800)
Prerequisite: **questionnaire Q6** (Google Fiber plan tier, and what's plugged into the Fiber Jack now).
1. [ ] Pick a quiet hour; tell the house the internet blips for ~10 min.
2. [ ] **Rename the BE800 Wi-Fi** to the house's **current name and password**, so phones, TVs and smart devices reconnect by themselves. Or keep the new name and reconnect each device.
3. [ ] Re-cable:
   - **1 Gig plan:** Fiber Jack → **BE800 10G WAN** (the Google Network Box is unplugged and kept for rollback).
   - **2 Gig / multi-gig:** set the GFiber router to **bridge mode**, then GFiber router LAN → BE800 WAN ([bridge mode](https://support.google.com/fiber/answer/12091742)).
   - **Brain box** cable → BE800 **SFP+/RJ45 combo** port.
4. [ ] Power-cycle: Fiber Jack (if any) → BE800 → wait for the internet LED.
5. [ ] **Brain box:**
   - Add a **DHCP reservation** for it (Advanced → Network → DHCP Server → Address Reservation; names vary).
   - On the box, check `ip -br addr` and that `cat /sys/class/net/<port>/speed` = **10000**.
   - `ssh you@brain` and `tailscale status` still work.
   - The ufw rule `192.168.0.0/16` already covers the new subnet.
6. [ ] Speed test: wired laptop, then Wi-Fi 6E/7. Write the numbers in `results-log.md`.
7. [ ] Back up the config again.

**Gate B:** every house device is back online; the box has a 10 Gbps link and its reserved IP; SSH over LAN and Tailscale both work; the speed test is near the plan speed.
*Rollback:* plug the Fiber Jack back into the Google box and move the brain box cable back. The BE800 keeps its config for the next try.
