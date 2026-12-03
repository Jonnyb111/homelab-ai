# R34: What the spare Galaxy S21 can be flashed to (light server options)
Researched: 2026-12-03 · Status: current · Provenance: direct (postmarketOS wiki, LineageOS device list) + second-hand (Samsung community, Android Authority, SamMobile)

The owner wants the spare S21 as a light server (R30 phones section: watchdog/alert relay). The answer depends on **which S21** it is: check *Settings → About phone → Model number*.

| Model | Chip | Sold in | Bootloader |
|---|---|---|---|
| **SM-G991U / SM-G991U1** | Snapdragon 888 | US (carrier / unlocked) | **Locked, no OEM-unlock option** (Samsung forum and community reports; no public unlock method for current firmware) |
| SM-G991B | Exynos 2100 | Europe, Asia, elsewhere | Unlockable **only on firmware before One UI 8**: "Do not update to One UI 8 or later, Samsung has removed the option to unlock the bootloader" (postmarketOS wiki) |

## Custom OS status (checked 2026-12-03)
- **LineageOS:** **no official S21 build.** The device list has the S20 family and the S22 onward, but no S21 / S21 FE page (`wiki.lineageos.org/devices/o1s` and `/r9q` return 404).
- **postmarketOS (real Linux on the phone):** the [S21 5G page (samsung-o1s, G991B)](https://wiki.postmarketos.org/wiki/Samsung_Galaxy_S21_5G_(samsung-o1s)) says it **boots, but isn't packaged** and has **no prebuilt images**, and the feature table is untested. Pages also exist for the S21 Ultra (p3s) and S21 FE (r9q2). This is a hobby project, not a server base.
- **Android's built-in Linux Terminal** (a Debian/Ubuntu virtual machine via AVF, in One UI 8): reported only on **Exynos, MediaTek or Tensor** chips, **not Snapdragon** ([Android Authority](https://www.androidauthority.com/samsung-phones-linux-terminal-one-ui-8-5-3652503/), [Samsung community](https://us.community.samsung.com/t5/Galaxy-S25/S25-Ultra-Linux-Terminal-still-can-t-get-virtualization-access/m-p/3375328/highlight/true)). One UI 8.5 adds graphical apps and shared folders on Exynos ([SamMobile](https://www.sammobile.com/news/one-ui-8-5-brings-major-linux-terminal-upgrades-to-galaxy-devices/)). No source confirms it on any S21.

**Conclusion:** a US S21 (Snapdragon) **can't be reflashed**. An Exynos S21 could be, but only on old firmware, and with no maintained OS to put on it. Either way the practical path is the **stock OS plus a Linux userland**, without flashing.

## The practical "light server" (no flashing; works on either model)
- **Termux** (install from F-Droid or its GitHub releases, not the old Play Store build) gives a real Linux package manager on aarch64: `pkg install openssh python nodejs git`.
  - `sshd` listens on **port 8022**; log in with keys.
  - **Termux:Boot** add-on starts scripts at phone boot (watchdog, sshd).
  - `termux-wake-lock` keeps it running with the screen off.
  - `proot-distro install debian` gives a Debian userland (no root; slower; no systemd).
  - **Termux:API** for texting and notifications (alerts over cellular).
- **Hermes** has a Termux package for aarch64 (R31), so the S21 can run a small Hermes gateway or messaging relay. It stays a client of the brain box, never a second coordinator.
- **Tailscale** Android app: the S21 joins the tailnet, so the box and the laptop can reach it.
- **Keep Android from killing it:**
  - Battery → set Termux to **Unrestricted**.
  - Developer options → **disable child process restrictions** (Android 14+). Otherwise Android's "phantom process killer" stops background Termux processes.
- **24/7 on a charger:** Settings → Battery → **Protection → Maximum 80/85%**, so the battery doesn't swell. Keep it cool and out of a case.
- **Fit:** 8 GB RAM and a Snapdragon 888 handle the watchdog, a Signal/Telegram bridge, a tiny web dashboard, a ~1–3B model at a few tokens/s for offline alerts, or `ntfy`/Uptime-Kuma-style checks (Node in Termux). **Not** a place for the main model or anything the house depends on.

## Not verified (research queue)
- The owner's exact model number and current One UI version (decides Exynos options).
- Whether the US S21 ever gets One UI 8's Terminal app (unlikely on Snapdragon).
- Hermes-in-Termux stability with the phantom process killer disabled.

Sources: [postmarketOS S21 5G](https://wiki.postmarketos.org/wiki/Samsung_Galaxy_S21_5G_(samsung-o1s)) · [LineageOS devices](https://wiki.lineageos.org/devices/) · [Samsung dev forum: S21 unlock](https://forum.developer.samsung.com/t/need-to-unlock-the-bootloder-s21-5g/18220) · [Samsung community: OEM unlock missing](https://r2.community.samsung.com/t5/Galaxy-S/Missing-OEM-Unlock/td-p/14408993) · [Android Authority: Linux Terminal](https://www.androidauthority.com/samsung-phones-linux-terminal-one-ui-8-5-3652503/) · [SamMobile: One UI 8.5 Terminal](https://www.sammobile.com/news/one-ui-8-5-brings-major-linux-terminal-upgrades-to-galaxy-devices/)
