# B04: Minisforum MS-S1 MAX 128 GB, from pickup to working agent platform

Box: Minisforum MS-S1 MAX, Ryzen AI Max+ 395, 128 GB, 2 TB (Micro Center product 702314, SKU 937524), per **D-025**.
Facts and sources: **R29** (bring-up facts), **R30** (home network, spare hardware), R19 (serving), R20 (Hermes/n8n), R24 (VPN), M11 (target architecture), E-tests in `../../06-benchmark/CONTEXT.md`.
Status: runbook, not yet executed. Write results in `../../06-benchmark/output/results-log.md`. **Never write serials, keys, passwords or API keys into this repo** (CLAUDE.md rule 6).

**Goal of this runbook (primary goal, phase 1):**
- Claude orchestrates.
- Local agents run on this box: Hermes Agent and n8n.
- They are served by a local model through an OpenAI-compatible API (vLLM).
- The box runs 24/7 and is reachable only over the VPN (Tailscale).

Giant-model streaming (E8) and nightly weight edits (E10) come after, in week 2.

**How to use it:** every phase ends with a **Gate**. Don't start the next phase until the gate passes. Each gate says what to do if it fails. Tick the boxes as you go.

## Timeline (fits a 15-day return window; 29 days with a Micro Center account)
| Day | Phases | Time needed |
|---|---|---|
| before pickup | **P-1 prep on the laptop + home network** | ~2–3 h |
| 0 | P0 store pickup | trip |
| 1 | P1 physical check → P2 firmware → P3 Ubuntu → P4 base OS | ~3–4 h (more if Windows first-run blocks setup) |
| 2 | P5 GPU memory → P6 GPU containers → P7 first model | ~3 h + downloads |
| 3 | P8 vLLM server → P9 services | ~3 h |
| 4 | P10 Hermes → P11 n8n → P12 Claude round trip | ~3 h |
| 5–10 | P13 24/7 and soak tests, E14 load test | mostly waiting |
| **≤ day 12** | **P14 keep/return decision** (return by day 15, or day 29 with an account) | 30 min |

---

## P-1: Prep before pickup (laptop + home; do it today)
Everything here happens on the **Windows laptop** or the home network. None of it needs the box. Doing it now saves ~2 h on day 1 and keeps the home-network change **separate** from the box bring-up (one variable at a time; D-026).

### A. Things to have on the table (physical)
- [x] **Monitor + USB keyboard (+ mouse)**: the owner has spares (2026-12-02). The box has HDMI (and USB4 Alt-DP); the laptop **can't** be used as a monitor.
- [ ] **Two USB sticks, ≥ 8 GB each:** one for the BIOS update (FAT32), one for the Ubuntu installer. One stick works if you redo it between P2 and P3. Everything on them gets erased.
- [ ] **Cat 8 cable:** box ↔ router. Fine for 10G (R30).
- [ ] A power strip near the router. Later, a UPS (M12 phase 2).

### B. Laptop downloads and tools (PowerShell is enough)
1. [ ] **Ubuntu Server 26.04.1 LTS ISO:** `https://releases.ubuntu.com/26.04/ubuntu-26.04.1-live-server-amd64.iso` (expected SHA-256 in R29; or use the `SHA256SUMS` file in the same folder). Verify:
   ```powershell
   Get-FileHash .\ubuntu-26.04*-live-server-amd64.iso -Algorithm SHA256
   ```
   The hash must equal the ISO's line in `SHA256SUMS`.
2. [ ] **Write the ISO** to stick 1 with **Rufus**:
   - partition scheme **GPT** (Rufus may default to MBR, so change it), target **UEFI (non CSM)**;
   - leave the file system, cluster size and label as they are; persistent partition off;
   - Start → **DD Image mode** → OK.

   Any stick ≥ 8 GB works; it gets wiped.
3. [ ] **BIOS:** from Minisforum's support/download page for the **MS-S1 MAX**, download the latest BIOS zip. Unzip it so the files (e.g. `EfiFlash.nsh`, `SHWSA*.BIN`) sit at the **root** of stick 2, formatted **FAT32** (R29). Note the version for P2.
4. [ ] **SSH key** (Windows has OpenSSH built in):
   ```powershell
   ssh-keygen -t ed25519 -C "laptop"
   ```
   Use a passphrase. Add the **public** key (`~\.ssh\id_ed25519.pub`) to your GitHub account (Settings → SSH keys), so the Ubuntu installer can import it in P3. Never share the private key.
5. [ ] **Tailscale:** create the account (tailnet). Install it on the **laptop and phone** now; the box joins in P4.
6. [ ] **Password manager entries** (not this repo): box admin user, router admin, Wi-Fi password, the Affirm and Micro Center logins.
7. [ ] **Anthropic API key** for n8n and Claude in P11–P12: create it in the Anthropic Console and set a monthly spend limit (REQ-10). It goes into n8n's credential store later, **never into the repo**. The Claude subscription and the API are billed separately (R12).
8. [ ] Optional: VS Code with the **Remote-SSH** extension, for editing files on the box from the laptop.
9. [ ] Read P0–P4 once, start to finish.

### C. Home network: put the Archer BE800 in charge (D-026; R30)
> **Superseded by the dedicated runbook [B05](B05-archer-be800-router.md)** (2026-12-02): Stage A = reset + configure with the house untouched; Stage B = swap day. Install the box on the **current** router; it moves to the BE800 in B05 Stage B.

**First find out** what's connected now. Check the Google Fiber account (plan tier) and look at the Fiber Jack: does it go to a Google router/Network Box, or nothing?

| What you have | Do this |
|---|---|
| **1 Gig plan** (Fiber Jack → Google Network Box or router) | Replace it: **Fiber Jack → BE800 10G RJ45 WAN port.** Keep the Google box, in case you need to roll back. |
| **2 Gig or multi-gig** (GFiber router) | Keep the GFiber router and put it in **bridge mode** (GFiber app/site), then **GFiber router LAN → BE800 WAN**. |
| You'd rather not touch the Google router | BE800 in **Access Point mode**, cabled to the Google router. You get Wi-Fi 7 and the 10G port, but DHCP reservations then live on the Google router. |

Then set up the BE800 (web UI at `tplinkwifi.net` from a device wired to it):
- [ ] Internet type = **Dynamic IP (DHCP)** (Google Fiber requires this).
- [ ] **Update the firmware** first, then set a **strong admin password**.
- [ ] Wi-Fi: WPA3 (WPA2/WPA3 mixed if old devices need it). If you reuse the old Wi-Fi name and password, the house's devices reconnect by themselves.
- [ ] Security: **WPS off, UPnP off, remote management off, no port forwards.** The box is reached only through Tailscale (REQ-08).
- [ ] Note the **LAN subnet** (TP-Link default is `192.168.0.0/24`). P4's firewall rule `192.168.0.0/16` already covers it.
- [ ] Ports:
  - The **SFP+/RJ45 combo 10G port** = the **brain box** (10 Gbps).
  - **2.5G ports** = laptop when docked, later the NAS (until a 10G switch), and the Pi.
- [ ] Speed test from the laptop: wired, then Wi-Fi 7/6E. Write the numbers down.

**Gate P-1:** ISO hash verified; BIOS files on a FAT32 root; SSH key on GitHub; Tailscale on laptop + phone; monitor/keyboard ready; the house has internet through the chosen router setup and you can open its admin page. *Fail:* the router swap breaks internet → plug the Fiber Jack back into the Google box (rollback) and run the box on the Google router; redo the swap after P14.

### D. Optional: the 2014 Raspberry Pi
Not on the critical path, and it **can't run Home Assistant** (32-bit; R30).
- Later, with a microSD card and a 5 V 2 A micro-USB supply, it can run Raspberry Pi OS Lite (32-bit) as a **LAN watchdog**. It would ping the brain box and the router every minute and alert your phone when either stops answering.
- Wire it to a 2.5G port. Skip it until P13.

---

## P0: At the store (physical)
- [ ] **Before checkout, create or sign in to a free Micro Center account.** It adds +14 days, turning the 15-day desktop return window into 29 days (R29). Ask whether the holiday extended returns apply.
- [ ] Box label: **MS-S1 MAX, 128GB, 2TB, SKU 937524**. Not the 64 GB (product 711753, $2,999.99).
- [ ] Price **$3,599.99** (honored from your reservation).
- [ ] Pay with **Affirm**: confirm **0% APR**, the number of months and that the total equals the price. Screenshot the Affirm terms.
- [ ] Factory seal intact. Ask what accessories are included; the power cord is all that's required (internal PSU).
- [ ] Keep the receipt; write the return deadline in your calendar, 3 days early.
- [ ] Optional purchases:
  - USB sticks (2 × ≥ 8 GB), if P-1 found you have none.
  - A second **TLC** NVMe (4 TB, not QLC) for model files. It can wait.
  - A microSD card (≥ 8 GB) + 5 V 2 A micro-USB supply only if you want the Pi watchdog (P-1 D). Not needed for the build.

**Gate P0:** right SKU in hand, Affirm 0% confirmed, return deadline in the calendar. *Fail:* wrong SKU → swap before leaving; Affirm not 0% → decide before signing (see R13 payment table).

## P1: Unbox and first look (physical)
- [ ] Open carefully; keep **all packaging** (needed for a return).
- [ ] Inspect: no dents or rattles; all ports clean.
  - Front: 2 × USB4 40 Gbps.
  - Rear: 2 × USB4 v2 80 Gbps, 2 × 10GbE RJ45, HDMI, USB-A.
- [ ] Photograph the bottom label and serial for **your own records** (not the repo).
- [ ] Placement: on a hard surface, ≥ 10 cm of free air at the vents, not in a closed cabinet.
- [ ] Connect the spare monitor (HDMI), USB keyboard, **Ethernet** (rear 10GbE port 1 → **BE800 10G LAN port** via the Cat 8 cable) and power.

**Gate P1:** it powers on, fans spin, the Minisforum logo appears. *Fail:* no power or no picture → try the other display output (USB4 Alt-DP) and another outlet. Still dead → return as defective (DOA).

## P2: Firmware setup (BIOS/UEFI): optional now, deferred
**Update 2026-12-03 (owner):** the menu names below don't match the firmware Minisforum ships on this unit, so **P2 is skipped for now; go straight to P3.** Nothing in P3 depends on it: Ubuntu 26.04 boots with Secure Boot on, the box's default settings install fine, and the BIOS update was "recommended, not required" (D-028).
Come back to the firmware later, matching the settings below by meaning rather than by exact label:
- **Before P9 (24/7):** set the box to power on by itself after a power cut. The setting may be called AC Power Loss, Restore on AC Power Loss or State after G3.
- **If `free -g` at Gate P3 shows well under ~120 GB:** the firmware is reserving a large block of memory for graphics. Lower the graphics memory setting (UMA / frame buffer / VRAM) to its smallest value.
- **BIOS version** without entering setup: `sudo dmidecode -s bios-version` on Ubuntu. Update only if Minisforum's release notes fix something we hit.

The original checklist follows, kept for reference:
1. [ ] Power on and **tap DEL repeatedly** as soon as the logo shows (F2 as an alternative).
   - **If the keys are ignored** (Fast Boot; reported by owners): let Windows first-run finish **offline**, then click Restart while holding **Shift** → *Troubleshoot* → *Advanced options* → **UEFI Firmware Settings**. Windows first-run took ~90 min for one owner.
2. [ ] Note the **BIOS version** (your records).
3. [ ] **Update the BIOS first** (on the laptop):
   - Download the latest MS-S1 MAX BIOS from Minisforum's support page.
   - Unzip it to the **root** of a FAT32 USB stick.
   - Plug it in and reboot. The box offers the update; accept, and **don't power off during the flash**.
4. [ ] After the update, re-enter setup. **The update can reset settings, re-enable Secure Boot and rename network ports** (R29), so set everything below after the update:
   - [ ] **UMA / iGPU frame buffer / dedicated VRAM → smallest value (0.5 GB / 512 MB).** AMD's advice is a small VRAM reservation plus a large shared GTT. Linux will still use ~120 GB for the GPU (P5).
   - [ ] **AC Power Loss → Power On** (Advanced > Power). Needed for 24/7 recovery.
   - [ ] **Power / performance mode → Balanced** to start. Try Performance in P13 if thermals and noise are fine.
   - [ ] **Fast Boot → Off** (so DEL works next time).
   - [ ] **Secure Boot → leave On for now.** Ubuntu 26.04 boots with Secure Boot, and this guide needs no out-of-tree drivers. Turn it off only if the USB installer won't boot.
   - [ ] Boot order: USB first (for P3).
5. [ ] Save and exit.

**Gate P2:** BIOS at the latest version; VRAM = 512 MB; AC Power Loss = Power On; Fast Boot off. *Fail:* the BIOS update doesn't start → check the files are at the stick's root (not in a folder) and that the stick is FAT32. The flash fails or bricks → stop; that's a warranty/return case.

## P3: Install Ubuntu 26.04 LTS (software)
Why 26.04 (R29):
- AMD lists **Ubuntu 26.04 generic** as fully supported for ROCm 10.x on gfx1151 and says it carries the required kernel fixes.
- Its kernel includes the RTL8127 10GbE driver, so no DKMS and Secure Boot can stay on.
- The installer auto-picks the right kernel on this box.

1. [ ] The USB stick from P-1 B1–B2: **Ubuntu Server 26.04.1 LTS**, hash verified, written by Rufus with GPT/UEFI/DD. **Server, not Desktop:** the box runs headless and you use it over SSH. **Ubuntu only: no dual boot, no WSL** (D-028).
2. [ ] **Order:** P2 is deferred (see above), so start here. Before booting the installer, **plug Ethernet in** (rear 10GbE port → your **current** working router; it moves to the BE800 on swap day, B05). The installer needs the network to import your GitHub SSH key and fetch updates. Windows is about to be erased, so being online is fine now.
3. [ ] Boot from the USB: tap the boot-menu key at power-on (often **F7** on Minisforum; the logo screen may name it) and pick the USB stick (the "UEFI:" entry, if two are listed). At the GRUB menu choose **Try or Install Ubuntu Server**.
   - It doesn't boot (Secure Boot error) → BIOS → Secure Boot **Off**, install, then turn it back on and confirm it still boots.
4. [ ] **Installer screens, in order** (labels can differ slightly between point releases):

   | Screen | Answer |
   |---|---|
   | Language | **English** |
   | Installer update available | **Update to the new installer** if offered (online); "Continue without updating" is fine too |
   | Keyboard | **English (US)** / English (US), or your layout |
   | Choose type of install | **Ubuntu Server** (not "minimized"). **Search for third-party drivers: leave unchecked** (nothing needed; the GPU and 10GbE drivers are in the kernel) |
   | Network | The plugged-in 10GbE port shows an address from DHCP (e.g. `enp…` `192.168.x.x`). Leave **DHCP**; the second port and Wi-Fi stay unconfigured. **Done** |
   | Proxy | leave **blank** |
   | Ubuntu archive mirror | default; wait for "This mirror location passed tests" → **Done** |
   | Guided storage | **Use an entire disk** → pick the **~2 TB NVMe** (check the size, **not** the USB stick). **Set up this disk as an LVM group: ✔**. **Encrypt the LVM group with LUKS: ✘** (it would block unattended reboots, REQ-07) |
   | Storage summary | Under USED DEVICES, look at `ubuntu-lv`. **If it's much smaller than the disk** (often ~100 GB), select `ubuntu-lv` → **Edit** → set **Size** to the maximum shown → **Save**. Then **Done** → **Continue** on the "destructive action" warning (this erases Windows) |
   | Profile | Your name; **server name `brain`**; username = your admin name (not `agent`); a strong password (password manager) |
   | Upgrade to Ubuntu Pro | **Skip for now** |
   | SSH | **Install OpenSSH server: ✔**. **Import SSH identity: from GitHub**, then your GitHub username, and confirm the key it shows matches your laptop key. **Allow password authentication over SSH: leave ✔ for now** (P4 turns it off once key login works) |
   | Featured server snaps | **select none** → Done |
   | Installing / "Install complete!" | wait (security updates download if online) → **Reboot Now** → remove the USB when asked → Enter |

   If you skipped the `ubuntu-lv` edit, fix it after the first login:
   ```bash
   sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
   ```
5. [ ] First login at the console with your username and password.

**Gate P3.** Log in at the console and run:
```bash
uname -r
```
```bash
lsb_release -ds
```
```bash
lspci -k | grep -A3 -i ethernet
```
```bash
ip -br addr
```
```bash
free -g
```
```bash
df -h /
```
- [ ] Kernel **≥ 6.18.4**: required for the GPU (AMD).
- [ ] Ubuntu 26.04.x.
- [ ] Both RTL8127 ports show `Kernel driver in use: r8169`, and one has an IP address.
- [ ] `free -g` shows ~**120+ GB** total.
- [ ] `df -h /` shows ~**1.8 TB** for `/` (the whole disk, not ~100 GB).

*Fail:*
- Kernel < 6.18.4 → `sudo apt update && sudo apt full-upgrade`, reboot, re-check.
- No 10GbE driver or IP → check `sudo dmesg | grep -i r8169` for a missing `rtl8127a-1.fw`, update `linux-firmware`, and use Wi-Fi or a USB Ethernet dongle meanwhile.
- RAM shows ~60–64 GB → BIOS VRAM is set large; go back to P2 step 4.

## P4: Base OS, remote access and safety net (software)
1. [ ] Update:
   ```bash
   sudo apt update && sudo apt full-upgrade -y && sudo reboot
   ```
2. [ ] Basics:
   ```bash
   sudo apt install -y curl git jq htop nvtop lm-sensors pipx unattended-upgrades
   ```
   ```bash
   sudo dpkg-reconfigure -plow unattended-upgrades
   ```
   This enables security updates only. Don't auto-upgrade kernels blindly; see "Updates policy" below.
3. [ ] On the router (BE800: usually Advanced → Network → DHCP Server → Address Reservation; menu names vary by firmware), give the box a **fixed DHCP reservation** (stable IP). Check the link speed: `cat /sys/class/net/<10G-port>/speed` should say `10000`.
   - **While the box is still on the Google Fiber router (before B05 swap day):** make the reservation in the **Google Home app** (Wi-Fi → Network settings → Advanced networking → DHCP IP reservations). Expect `1000` for the link speed, since that router's ports are 1 Gbps; 10000 comes on swap day. Its LAN (often 192.168.86.x) is covered by the ufw rule below.
4. [ ] SSH from the laptop: `ssh you@brain` works. Then harden SSH by setting `PasswordAuthentication no` in `/etc/ssh/sshd_config.d/10-local.conf` and running `sudo systemctl reload ssh`, but **only after key login works**.
5. [ ] Firewall: allow SSH from the LAN only, deny other incoming.
   ```bash
   sudo ufw default deny incoming
   ```
   ```bash
   sudo ufw allow from 192.168.0.0/16 to any port 22 proto tcp
   ```
   ```bash
   sudo ufw enable
   ```
   Adjust the subnet to your LAN.
6. [ ] **Tailscale** (private VPN, REQ-08; R24):
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   ```
   ```bash
   sudo tailscale up --ssh
   ```
   Log in with the link it prints. Install Tailscale on your phone and laptop.
   ```bash
   sudo ufw allow in on tailscale0
   ```
7. [ ] Record the provenance for later results (in `results-log.md`, no serials):
   ```bash
   uname -r; lsb_release -ds; dpkg -l | grep -E "linux-firmware|linux-image" | awk '{print $2,$3}'
   ```

**Hostname note:** the owner named the box something other than `brain` in the installer. Wherever this runbook says `brain`, use the box's real hostname (`hostname` prints it); Tailscale's machine name follows it.

**Gate P4:**
- [ ] SSH from the laptop works over the LAN **and** over Tailscale (`ssh you@brain` via the tailnet name). Test with phone data: Wi-Fi off, Tailscale on.
- [ ] `sudo ufw status` shows deny-incoming plus the two allows.

*Fail:* Tailscale doesn't connect → check `tailscale status` and confirm the device is approved in the admin console.

**Updates policy (from here on):**
- Before upgrading the **kernel, linux-firmware or Mesa**, note the versions.
- After upgrading, re-run Gates P5–P7.
- linux-firmware-20251125 was reported bad for ROCm on this chip (R29). If a GPU gate fails after an update, roll back the package.

## P5: Give the GPU ~120 GB (software)
**Pre-check (P2 was deferred):** run `free -g` and the VRAM loop from Gate P5 first. If `free -g` total is about 120 or more and VRAM is small, continue. If VRAM is large (e.g. 16–96 GB), fix the BIOS graphics memory setting before going on.
1. [ ] GPU device permissions:
   ```bash
   sudo usermod -aG video,render $USER
   ```
   ```bash
   echo -e 'SUBSYSTEM=="kfd", KERNEL=="kfd", MODE="0666"\nSUBSYSTEM=="drm", KERNEL=="renderD*", MODE="0666"' | sudo tee /etc/udev/rules.d/70-kfd.rules
   ```
2. [ ] AMD's memory tool:
   ```bash
   pipx ensurepath && pipx install amd-debug-tools
   ```
   Open a new shell, then:
   ```bash
   amd-ttm
   ```
   ```bash
   amd-ttm --set 120
   ```
   It may ask for your sudo password, since it writes `/etc/modprobe.d/ttm.conf`. Reboot when it asks. Why 120 GB, not 124: this box also runs agents, databases and n8n, so leave the OS ~8 GB.
3. [ ] Optional, skip for now: `amd_iommu=off` gives +5–12% but removes protection against malicious USB4 devices (R29). Revisit after P14.

**Gate P5.** After the reboot:
```bash
amd-ttm
```
```bash
cat /sys/module/ttm/parameters/pages_limit
```
```bash
for c in /sys/class/drm/card*/device; do [ -f $c/mem_info_gtt_total ] && echo "$c GTT=$(( $(cat $c/mem_info_gtt_total)/1024**3 ))GiB VRAM=$(( $(cat $c/mem_info_vram_total)/1024**2 ))MiB"; done
```
```bash
ls -l /dev/kfd /dev/dri/renderD*
```
```bash
groups
```
- [ ] TTM limit ≈ **120 GB** (`pages_limit` ≈ 31457280).
- [ ] GTT ≈ **120 GiB**; VRAM ≈ **512 MiB**. P2 was deferred, so VRAM shows whatever the firmware ships with. If it's several GB or more, lower the graphics memory setting in the BIOS (P2) and re-run the gate.
- [ ] `/dev/kfd` exists; `groups` includes `video` and `render`.

*Fail:*
- GTT is still ~62 GiB → `/etc/modprobe.d/ttm.conf` is missing; re-run `amd-ttm --set 120` and reboot.
- No `/dev/kfd` → kernel too old; back to Gate P3.

## P6: GPU containers and the GPU sanity check (software)
Inference runs in **containers**, which bundle the right ROCm userland. The host keeps only the kernel, firmware and Docker, which keeps upgrades safe.
1. [ ] Docker:
   ```bash
   sudo apt install -y docker.io docker-compose-v2
   ```
   ```bash
   sudo usermod -aG docker $USER
   ```
   Log out and back in.
2. [ ] Pull the images:
   ```bash
   docker pull docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv
   ```
   ```bash
   docker pull docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-10.0
   ```
   ```bash
   docker pull docker.io/kyuz0/vllm-therock-gfx1151:latest
   ```
   - Tags checked on Docker Hub 2026-12-03: the toolbox tags (`rocm-10.0`, `vulkan-radv`) are **rebuilt nightly**. The vLLM image's `latest` = `rocm10.0.0-torch2.11.0-vllm0.33.0` (2026-11-02). For results you want to compare later, note the digest: `docker images --digests | grep kyuz0`.
3. [ ] Make a shell alias for GPU containers (add it to `~/.bashrc`):
   ```bash
   alias gpu-run='docker run --rm -it --device /dev/kfd --device /dev/dri --group-add video --group-add render --security-opt seccomp=unconfined --ipc=host -v $HOME/models:/models -v $HOME/.cache/huggingface:/root/.cache/huggingface'
   ```
   ```bash
   mkdir -p ~/models
   ```

**Gate P6:**
```bash
gpu-run docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-10.0 rocminfo | grep -m1 -A2 gfx1151
```
```bash
gpu-run docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-10.0 rocm-smi
```
```bash
gpu-run docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv llama-cli --list-devices
```
- [ ] `rocminfo` shows a **gfx1151** agent.
- [ ] `rocm-smi` names the Radeon 8060S.
- [ ] The Vulkan image lists the GPU.

*Fail:*
- "Failed to load a library" or no device → re-check Gate P5 (groups, udev, `/dev/kfd`).
- `rocminfo` hangs → check `journalctl -k | grep -i amdgpu` for errors and the kernel version (≥ 6.18.4).

## P7: First model, speed and correctness (software)
Model: **Qwen3.6-35B-A3B** (M05, ~70 tok/s class; MoE, so fast on this box). Use a **Q4_K_M GGUF** from Hugging Face, e.g. an Unsloth or bartowski upload.
   - Checked on Hugging Face 2026-12-03: [`unsloth/Qwen3.6-35B-A3B-GGUF`](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF) → `Qwen3.6-35B-A3B-UD-Q4_K_M.gguf` (22.1 GB); alternative [`bartowski/Qwen_Qwen3.6-35B-A3B-GGUF`](https://huggingface.co/bartowski/Qwen_Qwen3.6-35B-A3B-GGUF) → `Qwen_Qwen3.6-35B-A3B-Q4_K_M.gguf` (22.3 GB). Resumable download: `curl -L -C - -o ~/models/Qwen3.6-35B-A3B-UD-Q4_K_M.gguf https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/resolve/main/Qwen3.6-35B-A3B-UD-Q4_K_M.gguf`
   - **Owner's pick (2026-12-03):** [`llmfan46/Qwen3.6-35B-A3B-uncensored-heretic-Native-MTP-Preserved-GGUF`](https://huggingface.co/llmfan46/Qwen3.6-35B-A3B-uncensored-heretic-Native-MTP-Preserved-GGUF) → `…-Q4_K_M.gguf` (21.78 GB; Hugging Face lists SHA-256 `fc89d92377b27fe0f80eb683a5105d0921234c24f7c1d70ecc2356ddf994d781`).
     - What it is: Qwen3.6-35B-A3B with refusals removed by Heretic/MPOA abliteration (community upload, Apache-2.0; the card claims KL 0.0015 vs the original, *uploader's claim*). The **MTP head (block 40) is kept**, so llama.cpp can use it for speculative decoding: `--spec-type draft-mtp`.
     - Caveat: removing refusals removes one safety layer for a tool-using agent. Our guards don't rely on refusals (`agent` user without sudo/docker, manual approvals, root-only Claude key: M13), so keep them as they are.
     - For P8 (vLLM), a safetensors copy is needed; the base repo `llmfan46/Qwen3.6-35B-A3B-uncensored-heretic-Native-MTP-Preserved` exists.
1. [ ] Download it into `~/models/` and record its **SHA-256** (`sha256sum`) in results-log. A model name alone isn't reproducible.
2. [ ] Speed test (both backends; always `-fa 1`):
   ```bash
   gpu-run docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv llama-bench -m /models/<file>.gguf -ngl 999 -fa 1 -p 512 -n 128
   ```
   ```bash
   gpu-run docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-10.0 llama-bench -m /models/<file>.gguf -ngl 999 -fa 1 -p 512 -n 128
   ```
   Run each twice: the first ROCm run can be slow (warm-up).
3. [ ] Watch memory while it runs (second SSH window):
   ```bash
   watch -n1 'cat /sys/class/drm/card*/device/mem_info_gtt_used 2>/dev/null | numfmt --to=iec'
   ```
4. [ ] **Correctness check.** Start a server on the faster backend:
   ```bash
   gpu-run -p 127.0.0.1:8080:8080 docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv llama-server -m /models/<file>.gguf -ngl 999 -fa 1 --load-mode none -c 16384 --host 0.0.0.0 --port 8080
   ```
   Then ask 10 questions with known answers, at temperature 0:
   - arithmetic, e.g. 37×43 = 1591;
   - capitals;
   - "write a Python function that reverses a string", then run the code;
   - the same question twice, which must give the identical answer.
   ```bash
   curl -s localhost:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{"messages":[{"role":"user","content":"What is 37*43? Answer with the number only."}],"temperature":0}' | jq -r '.choices[0].message.content'
   ```

**Gate P7 (E1/E4-style; log every number):**
- [ ] The log shows **all layers offloaded** to the GPU; GTT-used rises by about the model size.
- [ ] Decode speed is in the expected range: **~50–80 tok/s** for a 3B-active MoE at Q4 (R03/M05). Record prompt and decode tok/s for **both** backends; pick the faster one for llama.cpp jobs.
- [ ] **10/10 known answers right.** Repeated prompts are identical. No garbage, repeated tokens or random languages.

*Fail:*
- Garbage output → try the other backend. If both are garbled, check firmware/kernel versions (R29) before blaming the box.
- Speed < 50% of expected → check the BIOS power mode, `-fa 1`, and that `-ngl 999` took effect.
- Crash on load → check `journalctl -k` for amdgpu errors.
- Then stop the test server (Ctrl-C).

## P8: vLLM, the concurrent model server for agents (software; E14)
llama.cpp is great for one user. For **6+ agents at once** we use vLLM (D-018; R19 warns llama.cpp's ROCm/HIP multi-slot mode can corrupt output).
**Model for vLLM (checked 2026-12-03):** vLLM can't use the P7 GGUF well. Options for the owner's heretic pick:
- `llmfan46/Qwen3.6-35B-A3B-uncensored-heretic-Native-MTP-Preserved` (BF16 safetensors, **71.9 GB**, MTP kept). Fits in 120 GB but leaves ~40 GB for KV cache across all agents.
- `llmfan46/Qwen3.6-35B-A3B-uncensored-heretic-GPTQ-Int4` (same uploader) or `protoLabsAI/…-uncensored-heretic-FP8` (third party): smaller, more room for agents, but gfx1151 support for those quant kernels in this vLLM build is **unverified**.
- Order: pass Gate P8 first with the wizard's verified stock Qwen3.6-35B-A3B profile, then swap in the heretic BF16 and re-run test (c).
**Direct launch, no wizard (used 2026-12-03).** The flags below are the image's own verified profile for `Qwen/Qwen3.6-35B-A3B` ([`scripts/models.py`](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes/blob/main/scripts/models.py): attention `ROCM_AITER_UNIFIED_ATTN` with the AITER env toggles **off**, tool parser **`qwen3_coder`**, reasoning parser `qwen3`, GPU memory utilization ≤ 0.90). The heretic model has the same architecture, so the same profile applies. Run detached with auto-restart, which also covers P9 step 1:
```bash
docker run -d --name vllm --restart unless-stopped --device /dev/kfd --device /dev/dri --group-add video --group-add render --security-opt seccomp=unconfined --ipc=host -p 127.0.0.1:8000:8000 -v $HOME/.cache/huggingface:/root/.cache/huggingface -e VLLM_ROCM_USE_AITER=0 -e VLLM_ROCM_USE_AITER_LINEAR=0 docker.io/kyuz0/vllm-therock-gfx1151:latest vllm serve llmfan46/Qwen3.6-35B-A3B-uncensored-heretic-Native-MTP-Preserved --served-model-name qwen3.6-local --host 0.0.0.0 --port 8000 --max-num-seqs 16 --max-model-len 65536 --gpu-memory-utilization 0.90 --dtype auto --trust-remote-code --attention-backend ROCM_AITER_UNIFIED_ATTN --enable-auto-tool-choice --tool-call-parser qwen3_coder --reasoning-parser qwen3
```
- `--served-model-name qwen3.6-local` gives Hermes and n8n a fixed name, so swapping the model later needs no client changes.
- Memory: 0.90 × ~120 GB ≈ 108 GB for vLLM; 71.9 GB weights leave ~36 GB of KV cache for all agents; `--max-num-seqs 16` keeps that sane.
- Fallback if it fails to load: replace the model with `Qwen/Qwen3.6-35B-A3B` (the image's verified model).
- Then skip steps 1–3 below and go to Gate P8.

1. [ ] Start the image interactively and use its **`start-vllm` wizard** to launch **Qwen3.6-35B-A3B**. It has a gfx1151-verified profile and sets the right attention backend.
   ```bash
   gpu-run -p 127.0.0.1:8000:8000 docker.io/kyuz0/vllm-therock-gfx1151:latest bash
   ```
   Inside, run `start-vllm` and pick the model. **Context ≥ 65,536** (Hermes Agent needs ≥ 64K, R29).
   - **Never set `VLLM_ROCM_USE_AITER=1`**: it crashes on this chip (R29).
2. [ ] In a second shell, **capture the exact command** the wizard launched, and save it for P9:
   ```bash
   docker exec $(docker ps -q --filter ancestor=docker.io/kyuz0/vllm-therock-gfx1151:latest) ps -eo args | grep "vllm serve"
   ```
3. [ ] Make sure tool calling is on. The serve command must include `--enable-auto-tool-choice --tool-call-parser <parser>`. The image's verified Qwen3.6 profile uses `qwen3_coder` (checked 2026-12-03); for other models use the parser named on the model's card. If it's missing, relaunch with it added.

**Gate P8.** Run each test from the host.

(a) The API is up:
```bash
curl -s localhost:8000/v1/models | jq -r '.data[].id'
```

(b) Tool calling works, i.e. the reply contains `tool_calls` with `get_weather` and `{"city":"Paris"}`:
```bash
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' -d '{
 "model":"'"$(curl -s localhost:8000/v1/models | jq -r '.data[0].id')"'",
 "messages":[{"role":"user","content":"What is the weather in Paris?"}],
 "tools":[{"type":"function","function":{"name":"get_weather","parameters":{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}}}],
 "temperature":0}' | jq '.choices[0].message.tool_calls'
```

(c) Concurrency without corruption (E14): 8 identical requests at once must all equal a single request's answer.
```bash
M=$(curl -s localhost:8000/v1/models | jq -r '.data[0].id')
ask(){ curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' -d "{\"model\":\"$M\",\"messages\":[{\"role\":\"user\",\"content\":\"List the first 15 prime numbers, comma-separated, nothing else.\"}],\"temperature\":0,\"max_tokens\":2000}" | jq -r '.choices[0].message.content'; }
ask > single.txt
for i in $(seq 1 8); do ask > par_$i.txt & done; wait
for i in $(seq 1 8); do diff -q single.txt par_$i.txt >/dev/null && echo "stream $i OK" || echo "stream $i DIFFERENT"; done; cat single.txt
```

- [ ] (a) lists the model.
- [ ] (b) returns a proper `tool_calls` entry.
- [ ] (c) all 8 streams **OK** and the answer is correct (2, 3, 5, …, 47). Tiny wording differences in long answers can happen with batching. Garbage or wrong numbers are a **fail**.
- [ ] Throughput: send 8 long requests (e.g. "write 400 words about X") at once and record aggregate and per-stream tok/s and time-to-first-token in results-log. Target (REQ-05): **per-agent ≥ ~10–15 tok/s with 6–8 streams.**
- [ ] `journalctl -k --since -30min | grep -iE 'amdgpu.*(reset|fault|timeout)'` prints **nothing**.

*Fail:*
- GPU reset during load (reported for an experimental fused-MoE vLLM path, R29) → retry with `:latest` (not `:dev`) and AITER off. If it still resets, fall back to **llama.cpp Vulkan `llama-server --parallel 4`**, re-run test (c) on it, and record which engine passed. That's still a keep if outputs are clean.
- Tool calls come back as plain text → wrong or missing `--tool-call-parser`.

## P9: Make it a 24/7 service (software)
1. [ ] Run vLLM detached with auto-restart, using **your captured command** from P8 step 2:
   ```bash
   docker run -d --name vllm --restart unless-stopped \
     --device /dev/kfd --device /dev/dri --group-add video --group-add render \
     --security-opt seccomp=unconfined --ipc=host \
     -p 127.0.0.1:8000:8000 -v $HOME/.cache/huggingface:/root/.cache/huggingface \
     docker.io/kyuz0/vllm-therock-gfx1151:latest  <paste the captured "vllm serve ..." command here>
   ```
   **Bind to 127.0.0.1 only.** Agents on the box use localhost. Remote devices go through Tailscale (P11), never an open port. (Docker's published ports bypass ufw, which is another reason to bind 127.0.0.1.)
   If the container exits right away, run `docker logs vllm`. If the image's entrypoint rejects the pasted command, add `--entrypoint ""` before the image name, or wrap the command as `bash -lc '<command>'`.
2. [ ] Pin the image you validated: `docker image inspect docker.io/kyuz0/vllm-therock-gfx1151:latest --format '{{.Id}}'`, and record the ID in results-log. Don't pull `:latest` again without re-running Gate P8.

**Gate P9:**
```bash
sudo reboot
```
Then, after it comes back:
```bash
docker ps
```
```bash
until curl -sf localhost:8000/v1/models >/dev/null; do sleep 10; done; echo READY
```
- [ ] After a reboot, vLLM comes back by itself and answers; note how many minutes that takes.
- [ ] Gate P8 (c) passes again.

## P9b: Swap the main model to Qwen4-35B-A3B on llama.cpp (owner choice 2026-12-06; D-030)
Why llama.cpp: Qwen4's BF16 (113.6 GB) doesn't fit, and our vLLM image isn't known to support it; llama.cpp has day-0 support from build **b12969** (R35). The vLLM container is **stopped, not deleted**, so rollback is two commands.
From now on clients call the **role name `local-main`** (M14), not a model name.
1. [ ] Newest Vulkan toolbox, then check the build is ≥ b12969:
   ```bash
   docker pull docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv && docker run --rm docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv llama-server --version
   ```
2. [ ] Park vLLM: `docker update --restart=no vllm && docker stop vllm`
3. [ ] Start Qwen4 (official ggml-org GGUF, **Q8_0 ≈ 59 GB**; the repo has only Q4_K_M and Q8_0 (+ mmproj, mtp files), no Q6_K; downloads on first start into `~/models/llama-cache`):
   ```bash
   docker run -d --name llama-main --restart unless-stopped --device /dev/dri --group-add video --group-add render --security-opt seccomp=unconfined -p 127.0.0.1:8000:8000 -v $HOME/models:/models -e LLAMA_CACHE=/models/llama-cache docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv llama-server -hf ggml-org/Qwen4-35B-A3B-GGUF:Q8_0 --alias local-main --host 0.0.0.0 --port 8000 -ngl 999 -fa on -c 262144 --parallel 4 --jinja
   ```
   `docker logs -f llama-main` until "server is listening". 4 slots × 64K context each. (Don't add `--no-mmap`: this build removed it in favour of `--load-mode`, default `auto`; the container crash-loops on it.)
4. [ ] Repoint Hermes (as admin): `sudo -iu tachikoma hermes model` → Custom endpoint, `http://127.0.0.1:8000/v1`, model `local-main`; then restart `hermes-serve` and `hermes-gateway` (P10 step 6b commands).
5. [ ] Optional after the gate: MTP (`--spec-type draft-mtp --spec-draft-n-max 3`, ~1.2–1.3× per R35); re-run the gate with it.

**Gate P9b:** P8 (a) lists `local-main`; P8 (b) returns `tool_calls`; P8 (c) with 4 streams all OK; single-stream and 4-stream tok/s logged in results-log (E16); no `amdgpu` resets.
*Rollback:* `docker update --restart=no llama-main && docker stop llama-main && docker update --restart unless-stopped vllm && docker start vllm`, then point Hermes back to `qwen3.6-local`.

## P10: Hermes Agent on the local model: the coordinator (software)
Hermes is the **single local coordinator** (M13, R31). Claude is on call only through the gated `ask-claude` tool (P12). For now, **don't give Hermes an Anthropic key.**

Run agents as a **separate, non-admin user**, so an agent mistake can't touch your admin account or system files.
1. [ ] `sudo adduser agent`, then `sudo loginctl enable-linger agent`, then `sudo -iu agent`.
   - **Linger is required** (Hermes docs: "Enable linger, or the service stops at logout"). Without it the gateway's systemd *user* service stops when the agent has no login session, and cron jobs lose their restart-safe scope.
   - Inside `sudo -iu agent`, run `export XDG_RUNTIME_DIR=/run/user/$(id -u)` before any `hermes gateway …` command, otherwise `systemctl --user` can't find the user bus.
2. [ ] Install:
   ```bash
   curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
   ```
   This is the official script. Read it first if you like (`curl ... -o install.sh; less install.sh`).
3. [ ] Point it at vLLM: `hermes model`, then choose **Custom endpoint**:
   - base URL `http://127.0.0.1:8000/v1`;
   - API key blank (or `none`);
   - model = the ID from `/v1/models`;
   - context **65536**.
4. [ ] `hermes doctor`.
5. [ ] Coordinator settings (as `agent`; names from R31, so check `hermes config` if one was renamed):
   ```bash
   hermes config set approvals.mode manual
   ```
   ```bash
   hermes config set terminal.backend local
   ```
   ```bash
   hermes config set delegation.max_concurrent_children 6
   ```
   Children inherit the local vLLM route (no `delegation.provider` set), so all 6 run on the box (E14).
   - The sandbox **is** the unprivileged `agent` account.
   - **Don't add `agent` to the `docker` group.** It's root-equivalent and would defeat the Claude gate (P12).
   - A Docker sandbox with egress isolation (R31) comes later, with rootless Docker.
6. [ ] Gateway as a service, so it survives reboots and you can attach from anywhere: `hermes gateway install`. Then on the **laptop**, install **Hermes Desktop** (Windows) and add the box as an SSH connection over Tailscale, or just `ssh agent@brain` and run `hermes`.
6b. [ ] **Backend for Hermes Desktop** (checked against the Hermes docs, "Connecting to a remote backend", 2026-12-03). Desktop's **Remote gateway** mode talks to a **`hermes serve`** process on the box (port 9119), not to the messaging gateway. Run it as `agent`, bound to the box's **Tailscale IP only** (never `0.0.0.0`, which would also expose it on the LAN), with username/password auth (the docs say username/password is for "trusted network" only, i.e. behind Tailscale):
   ```bash
   printf 'HERMES_DASHBOARD_BASIC_AUTH_USERNAME=owner\nHERMES_DASHBOARD_BASIC_AUTH_PASSWORD=%s\nHERMES_DASHBOARD_BASIC_AUTH_SECRET=%s\n' "$(openssl rand -base64 18)" "$(openssl rand -base64 32)" >> ~/.hermes/.env && chmod 600 ~/.hermes/.env && grep BASIC_AUTH_PASSWORD= ~/.hermes/.env
   ```
   Save the printed password in your password manager. Then a user service, so it survives reboots (linger is already on):
   ```bash
   mkdir -p ~/.config/systemd/user && printf '[Unit]\nDescription=Hermes backend for Desktop\nAfter=network-online.target\n[Service]\nEnvironmentFile=%%h/.hermes/.env\nExecStart=%s serve --host %s --port 9119\nRestart=on-failure\nRestartSec=10\n[Install]\nWantedBy=default.target\n' "$(command -v hermes)" "$(tailscale ip -4)" > ~/.config/systemd/user/hermes-serve.service && systemctl --user daemon-reload && systemctl --user enable --now hermes-serve && curl -s http://$(tailscale ip -4):9119/api/status | jq '.auth_required, .auth_providers'
   ```
   Pass: `true` and a list containing `"basic"`. ufw already allows `tailscale0` (P4), so only your tailnet can reach it.
   - **On the laptop (Hermes Desktop):** Settings → Gateways → **Remote gateway** → URL `http://<box-tailscale-ip>:9119` → Sign in → Save and reconnect. Name the connection e.g. "Homelab".
   - **Skip the provider screen** in Desktop's first-run setup and don't enter any API keys there; otherwise a second agent runs on the laptop with its own cloud key, outside the Claude gate (R32 #6).
   - Desktop stores the connection's credentials in plain-text owner-only files in the laptop's Hermes home (`gateway-connections.json`, `gateway-connection-tokens.json`). Keep the laptop's disk encrypted (BitLocker).
   - Don't use Desktop's **SSH** connection kind with your admin account: that would run the agent with your admin rights.
7. [ ] Optional, after the gate: the phone chat app with `hermes gateway setup` (Signal or Telegram; set the allowlist to **your** user ID only; questionnaire Q8).

**Account name note (2026-12-04):** the owner named the agent account something other than `agent`. Wherever P10–P12 say `agent` (user, group, `sudo -iu agent`, `chown $USER:agent`, `id agent`), use that account's real name.

**Gate P10:**
- [ ] `hermes doctor` passes.
- [ ] `id agent` shows **no** `sudo` or `docker` group.
- [ ] Give Hermes a task that needs tools, e.g. *"Create a folder ~/hermes-test, write a Python script there that prints the first 10 Fibonacci numbers, run it, and show the output."*
- [ ] The folder, script and correct output exist (0 1 1 2 3 5 8 13 21 34).
- [ ] `docker logs --tail 50 vllm` shows the requests arriving, which proves it used the **local** model, not a cloud one.
- [ ] **Delegation check (E11 part 1):** *"Use 3 subagents in parallel: one writes `fib.py`, one writes `primes.py` (first 10 primes), one writes tests for both; then run the tests."* All 3 children show up, the tests pass, and vLLM's log shows concurrent requests.
- [ ] Detach test: close the laptop terminal mid-task, re-attach with `hermes`, and the task has finished.

*Fail:*
- Poor or empty replies → wrong base URL, model name or context (R29).
- Context errors → raise vLLM `--max-model-len` to ≥ 65536 (P8).

### P10b: Daily-use habits (from R32; do these after Gate P10)
- [ ] **Coordinator quality check:** the video's presenter says Hermes "feels dramatically better on a flagship model" (R32 #16).
  - Give the local model 5 real tasks of yours: planning, coding, research.
  - Score each one: done right / needed fixes / failed.
  - If ≥ 2 fail, try the bigger local model or higher reasoning effort first. If that doesn't help, route **planning only** through `ask-claude` (P12). Record the scores in `results-log.md` (E11).
- [ ] **Desktop app (laptop):** Hermes Desktop → Settings → Gateways → **Remote gateway** (or SSH mode, R31) to the box over **Tailscale only**. **Skip the provider screen**, or it creates a second agent on the laptop (R32 #6). Never publish the dashboard or gateway on a public port.
- [ ] **Chat app:** `/sethome` in your chat, so cron results land there. Allowlist only **your** ID. On Telegram, no passwords or banking details (not end-to-end encrypted).
- [ ] **Habits:**
  - `/new` for every new topic: our local model has 64K context, so long threads crowd it out.
  - `/handoff` to move a thread between devices.
- [ ] **Accounts:** if Hermes needs Google, email or GitHub, create **separate agent accounts** and share only chosen folders or repos into them. Hand over in this order: read → draft → send (R32 #8).
- [ ] **Scheduled jobs:** create them **paused**, read them, then resume. Give each job an "already done" marker (a label or a file). **Pin each job's model** (R32 #13–14).
- [ ] **Skills:** read any Skills Hub skill before installing it. Keep `memory.md`/`user.md` short and point them to an index file (R32 #10–11).
- [ ] **Backups:** take a dashboard backup (or `tar` of `~agent/.hermes`) before every big change. Later, copy it to the NAS nightly. Update the box's Hermes and the laptop app **separately** (R32 #19).
- [ ] **If it goes quiet:** 1) vLLM up (`curl 127.0.0.1:8000/v1/models`), 2) gateway status/restart, 3) logs filtered to errors (R32 #5).
- [ ] Later (after P13): the **Kanban plugin** with researcher/writer/reviewer profiles on the local model. The reviewer may call `ask-claude`. Add a scheduled job that checks blocked cards (R32 #17–18).

## P11: n8n on the local model and Claude (software)
1. [ ] As your admin user, create `~/n8n/docker-compose.yml`:
   ```yaml
   services:
     n8n:
       image: docker.n8n.io/n8nio/n8n:latest
       restart: unless-stopped
       network_mode: host            # so n8n can reach vLLM on 127.0.0.1:8000
       environment:
         - N8N_LISTEN_ADDRESS=127.0.0.1   # n8n listens on the box only; remote access via Tailscale (step 2)
         - GENERIC_TIMEZONE=America/New_York
         - N8N_SECURE_COOKIE=false
       volumes: ["./data:/home/node/.n8n"]
   ```
   Set your own time zone. Then start it:
   ```bash
   cd ~/n8n && mkdir -p data && sudo chown 1000:1000 data && docker compose up -d
   ```
2. [ ] Reach it privately from your laptop or phone over Tailscale:
   ```bash
   sudo tailscale serve --bg 5678
   ```
   This makes it available at `https://brain.<your-tailnet>.ts.net` to **your devices only**. Create the n8n owner account in the browser.
3. [ ] Credentials, entered in the n8n UI and **never stored in the repo**:
   - **OpenAI** credential with base URL **`http://127.0.0.1:8000/v1`** (works because n8n uses the host network) and any placeholder key.
   - **Anthropic** credential with your Claude API key.
4. [ ] Build a test workflow:
   - **Chat Trigger** → **AI Agent** node.
   - Chat model: **OpenAI Chat Model** node (your vLLM model). **Not the Ollama node**, which has no tool support (R20).
   - Add one tool, e.g. **Calculator**.

**Gate P11:**
- [ ] Ask in the chat: *"Use the calculator: what is 1234 × 5678?"* The agent calls the Calculator tool (shown in the execution log) and answers **7,006,652**.
- [ ] `docker logs --tail 20 vllm` shows the request.
- [ ] Swap the chat model to **Anthropic Chat Model** and run it again: it works (proves the Claude path).

*Fail:* "Error in sub-node OpenAI Chat Model" → check the base URL ends in `/v1`, check that `curl 127.0.0.1:8000/v1/models` works on the box, and check that vLLM has tool calling on (P8 step 3).

## P12: Claude on call: the approval gate, plus "through Claude" (software; E11)
Two routes to Claude, both under your control (M13):
- **A. Hermes asks Claude.** Requests queue up, and nothing leaves until **you** approve each one.
- **B. You talk to Claude**, from Claude Code on the laptop, and Claude hands work to the box.

### A. The `ask-claude` gate (REQ-03 stub; your governance supervisor replaces it later)
1. [ ] As **admin**, create the folders and the key file (`agent` can write requests and read replies, but **can't read the key**):
   ```bash
   sudo mkdir -p /srv/claude-gate/outbox /srv/claude-gate/inbox /srv/claude-gate/done /etc/claude-gate
   ```
   ```bash
   sudo chown $USER:agent /srv/claude-gate/outbox /srv/claude-gate/inbox && sudo chmod 2770 /srv/claude-gate/outbox && sudo chmod 2750 /srv/claude-gate/inbox
   ```
   ```bash
   sudo chown $USER:$USER /srv/claude-gate/done && sudo chmod 700 /srv/claude-gate/done
   ```
   ```bash
   sudo install -m 600 -o root -g root /dev/null /etc/claude-gate/key && sudo nano /etc/claude-gate/key
   ```
   Paste the Anthropic API key (P-1 B7), save. It never goes into the repo or into Hermes.
2. [ ] `/usr/local/bin/ask-claude` (run by Hermes as `agent`; it queues a request and waits up to 30 min for your decision):
   ```bash
   #!/usr/bin/env bash
   # usage: ask-claude "question"   or   echo "question" | ask-claude
   set -euo pipefail
   q="${1:-$(cat)}"
   id="$(date +%s)-$$"
   jq -n --arg q "$q" '{q:$q}' > "/srv/claude-gate/outbox/$id.json"
   echo "Queued $id for owner approval; waiting..." >&2
   for _ in $(seq 1 360); do
     if [ -f "/srv/claude-gate/inbox/$id.txt" ]; then cat "/srv/claude-gate/inbox/$id.txt"; exit 0; fi
     sleep 5
   done
   echo "No decision within 30 min; continue without Claude." >&2
   exit 2
   ```
3. [ ] `/usr/local/bin/claude-gate` (run by **you**; shows each pending request, sends only on `y`, logs everything):
   ```bash
   #!/usr/bin/env bash
   set -euo pipefail
   G=/srv/claude-gate
   MODEL="${CLAUDE_MODEL:-claude-sonnet-5-5}"
   KEY="$(sudo cat /etc/claude-gate/key)"
   shopt -s nullglob
   pending=("$G"/outbox/*.json)
   [ ${#pending[@]} -gt 0 ] || { echo "Nothing pending."; exit 0; }
   for f in "${pending[@]}"; do
     id="$(basename "$f" .json)"
     echo "=== request $id ($(wc -c < "$f") bytes) ==="
     jq -r .q "$f"
     echo
     read -rp "Send this to Claude? [y/N] " a
     if [ "$a" = "y" ]; then
       jq --arg m "$MODEL" '{model:$m, max_tokens:4000, messages:[{role:"user", content:.q}]}' "$f" \
         | curl -sS https://api.anthropic.com/v1/messages \
             -H "x-api-key: $KEY" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" -d @- \
         | jq -r '.content[0].text // ("ERROR: " + .error.message)' > "$G/inbox/$id.txt"
       echo "$(date -Is) SENT $id $(wc -c < "$f")B model=$MODEL" | sudo tee -a /var/log/claude-gate.log > /dev/null
     else
       echo "DENIED by owner; continue without Claude." > "$G/inbox/$id.txt"
       echo "$(date -Is) DENIED $id" | sudo tee -a /var/log/claude-gate.log > /dev/null
     fi
     mv "$f" "$G/done/"
   done
   ```
   ```bash
   sudo chmod 755 /usr/local/bin/ask-claude /usr/local/bin/claude-gate
   ```
4. [ ] Tell Hermes about it. As `agent`, in a Hermes chat: *"Remember: you have no direct access to Claude. When a task needs stronger reasoning or a review, run `ask-claude` with a short, self-contained question that contains no personal data unless it's needed, then continue with the answer. If it exits 2, continue without it."* Hermes saves this to memory. Making it a skill is better (`skill_manage`; `skills.write_approval` asks you first).
5. [ ] Optional: phone alert. In `ask-claude`, after queuing, add `hermes send "<your chat>" "Claude request $id waiting"` (R31 "pipe script output"). Approve from the phone with Tailscale + an SSH app, by running `claude-gate`.

**Gate P12-A:**
- [ ] As `agent`, `cat /etc/claude-gate/key` → *Permission denied*.
- [ ] Ask Hermes: *"Ask Claude for a one-line review of ~/hermes-test/fib.py."* It runs `ask-claude` and waits.
- [ ] You run `claude-gate`, see the exact text, and answer `y`. Hermes continues with Claude's reply.
- [ ] Repeat and answer `n`. Hermes continues without Claude, and the log shows `DENIED`.
- [ ] `/var/log/claude-gate.log` has both lines.

### B. Through Claude (you → Claude → the box)
1. [ ] In n8n, make a workflow:
   - **Webhook** (POST, path `local-agent`);
   - **AI Agent** (vLLM model, tools as needed);
   - **Respond to Webhook** with the agent's output.
   - Activate it. The production URL is `http://127.0.0.1:5678/webhook/local-agent` on the box.
2. [ ] Install Claude Code on the box (follow Anthropic's current install instructions) and sign in as **your admin user, not `agent`**, so the agent account never holds Claude credentials. From the laptop: `ssh you@brain`, run `claude`, then ask:
   *"Send a POST with JSON {"task":"Summarize the files in /home/agent/hermes-test"} to http://127.0.0.1:5678/webhook/local-agent, then check the reply against the actual files and tell me if it is correct."*
   (Give your admin user read access to that folder, or copy the files.)

**Gate P12-B:**
- [ ] Claude calls the webhook.
- [ ] The local model does the work (the vLLM log shows the request).
- [ ] Claude reviews the answer against the files and reports it correct.

Here **you** chose to involve Claude, so no gate is needed: you see everything Claude sees. Later, Claude can also reach Hermes's own API server (R31, `API_SERVER_ENABLED`, bound to 127.0.0.1 with a key) to hand whole tasks to the coordinator.

## P13: 24/7, recovery and soak (physical + software; E15)
- [ ] **Power-cut test:** while idle, **pull the power cord** for 30 s, then plug it back in.
  - Pass: the box powers on by itself (BIOS AC Power Loss = On), and vLLM, n8n and Tailscale come back without you touching it.
  - Check from your phone over Tailscale.
- [ ] **No open ports from outside:** on your phone, **Tailscale off, mobile data on**, check that nothing on your home IP answers (e.g. an online port-check site for 22, 5678, 8000). Pass: all closed. Inside the tailnet, n8n works.
- [ ] **Thermals and noise:** 1 hour of the P8 8-stream load in a loop.
  - Watch `sensors` and `nvtop`; CPU/GPU temperature should stay below ~95 °C, with no throttling crashes.
  - Is the noise acceptable where the box lives? If yes, try **Performance** mode in the BIOS and compare tok/s.
- [ ] **24-hour soak:** leave a light agent workload running overnight (e.g. an n8n schedule that calls the agent every 5 minutes).
  - Pass: no crashes, no GPU resets (`journalctl -k | grep -iE 'amdgpu.*(reset|fault)'` is empty), and memory doesn't creep up (`free -g`).
- [ ] Optional now, required for phase 2: a **UPS** (R24).

## P14: Keep or return (decide by day 12; earlier is better)
| Must pass | Gate | Result |
|---|---|---|
| Right box, 0% Affirm | P0 | ☐ |
| Hardware and ~120 GB GPU memory working | P1, P3, P5 | ☐ |
| Correct model output, expected speed | P7 | ☐ |
| **6–8 concurrent streams, clean outputs, tool calls** (REQ-05) | P8 | ☐ |
| Survives reboot and power cut; services auto-start | P9, P13 | ☐ |
| Hermes + n8n + Claude round trip | P10–P12 | ☐ |
| No GPU resets over 24 h; acceptable noise/heat | P13 | ☐ |

- **All pass → keep.** Then update D-025 to *Accepted*, log the results in results-log, and move to week-2 work:
  - E8: giant model with colibri/InferSSD and the SSD-wear counters;
  - E9/E10: nightly weight edits;
  - the memory store (E12);
  - Home Assistant (E13).
- **Any must-pass fails and one retry doesn't fix it → return it before the deadline.** There's no restocking fee at Micro Center (R29). Note exactly which gate failed, so the next choice (AMD Halo or another 128 GB box, D-024/R13) avoids it.
