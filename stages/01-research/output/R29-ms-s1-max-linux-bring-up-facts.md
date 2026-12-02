# R29: Bring-up facts for the Minisforum MS-S1 MAX (Strix Halo) on Linux
Researched: 2026-11-30 · Status: current (re-check versions before each step; stale after ~2027-01) · Provenance: direct (AMD ROCm docs, project READMEs) + second-hand (community guides; marked *community*)

## OS, kernel and ROCm (AMD official)
- **Kernel minimum for gfx1151:** two KFD fixes are required.
  - Ubuntu 24.04 HWE ≥ 6.17.0-19.19~24.04.2, or 24.04 OEM ≥ 6.14.0-1018.
  - Any other distribution: **Linux ≥ 6.18.4**.
  - Without them, "GPU compute workloads might fail to initialize or exhibit unpredictable behavior" ([AMD RDNA3.5 system optimization](https://rocm.docs.amd.com/en/latest/how-to/system-optimization/strixhalo.html)).
- **Support table** (AMD pre-built binaries): ROCm **10.0/10.1, 7.14.x, 7.2.1–7.2.4** are ✅ on Ubuntu 24.04 HWE/OEM (versions above) **and Ubuntu 26.04 generic**. ROCm 7.1.x and 6.4.x are ❌ there. Kernels below 6.18.4 on other distributions are ⚠️.
  - Ubuntu 26.04, Fedora 43 and Arch 2026.02.01 carry the fixes in their native packaging (same page).
- **Installer image (checked 2026-12-02):** current point release **26.04.1**: `ubuntu-26.04.1-live-server-amd64.iso`, SHA-256 `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` ([releases.ubuntu.com/26.04](https://releases.ubuntu.com/26.04/), [SHA256SUMS](https://releases.ubuntu.com/26.04/SHA256SUMS)).
  - USB with [Rufus](https://rufus.ie): partition scheme **GPT**, target **UEFI (non CSM)**, then **DD Image mode** when asked.
- **Ubuntu 26.04's own `rocm` package** (universe) was ROCm 7.1 when one guide was written: too old, so use AMD's packages or containers (*community*, [nabe2030](https://github.com/nabe2030/faster-whisper-rocm-strix-halo)).
- **Memory model** (AMD): keep the **BIOS VRAM reservation small (~0.5 GB)** and raise the shared **TTM/GTT** limit.
  - The default GTT is ~50% of RAM.
  - Tool: `pipx install amd-debug-tools`, then `amd-ttm` (query), `amd-ttm --set <GB>` (writes `/etc/modprobe.d/ttm.conf`; reboot), and `amd-ttm --clear` (revert).
  - Live value: `/sys/module/ttm/parameters/pages_limit` (in 4 KiB pages).
- Community values for 128 GB:
  - 120 GiB = `ttm.pages_limit=31457280` ([hogeheer guide](https://github.com/hogeheer499-commits/strix-halo-guide/blob/main/STRIX_HALO_LOCAL_LLM_SETUP.md)).
  - 124 GiB = `32505856` ([strix-halo-toolboxes.com](https://strix-halo-toolboxes.com/)).
  - `amdgpu.gttsize` is deprecated in favor of `ttm.pages_limit`.
- **`amd_iommu=off`:** a reported **5–12% speedup** (kyuz0 issue #66), but it removes DMA protection against malicious USB4/Thunderbolt devices. The central guide itself links "DMA attack" ([strix-halo-toolboxes.com](https://strix-halo-toolboxes.com/)). Optional.
- A tested working baseline (*community*, EVO-X3, 3 Aug 2026; [Soot/Silicon](https://www.soothill.io/blog/2026/08/03/rocm-on-strix-halo-without-folklore/)):
  - Software: Ubuntu 24.04.4, kernel 6.17.0-40, ROCm 7.14.
  - Memory view: **1 GiB VRAM + 120 GiB GTT**; 124 GiB visible to Linux.
  - Workload: Qwen3-Coder-30B-A3B Q4 on llama.cpp.
  - Lessons: record provenance (kernel, ROCm, binary backend, model SHA-256); an experimental vLLM fused-MoE path **reset the GPU** under sustained load; a stray `llama-server` can keep holding memory; and a reboot-surviving service unit is needed.
- **linux-firmware-20251125** was reported bad for ROCm on Strix Halo (*community*, [strixhaloguide.com](https://strixhaloguide.com/troubleshooting/)). Rule: note firmware and kernel versions and re-test after upgrades.

## MS-S1 MAX specifics (*community* unless noted)
- **Ships with Windows 11 Pro, Secure Boot and Fast Boot on.** One owner couldn't enter setup (DEL/F2/ESC/F7 ignored) until the ~90-minute Windows first-run finished, then reached it via restart ([Scottibyte](https://discussion.scottibyte.com/t/minisforum-ms-s1-max-as-an-ubuntu-server/713)).
  - Other guides list **DEL** (primary) and **F2**, pressed repeatedly at the logo ([msai-setup](https://mortenoh.github.io/msai-setup/getting-started/bios-setup/)).
- **UEFI-only** (no legacy boot).
- **AC power loss → Power On** setting: Advanced > Power ([msai-setup](https://mortenoh.github.io/msai-setup/getting-started/bios-setup/)). Confirm on the unit.
- **BIOS update:** copy the unzipped files (shellx64.efi, AfuEfix64.efi, EfiFlash.nsh, SHWSA.BIN) to the **root of a USB stick**. On reboot it offers the update (non-bootable stick is fine). One owner went to `SHWSA_1.06_260104B` (Jan 2026).
  - **The update re-enabled Secure Boot and renamed the NICs**, which silently broke an unsigned DKMS NIC driver ([Scottibyte](https://discussion.scottibyte.com/t/minisforum-ms-s1-max-as-an-ubuntu-server/713); [Petronella](https://petronellatech.com/blog/technology/minisforum-ms-s1-max-bios-update-linux/)).
- **Dual 10GbE = Realtek RTL8127.**
  - Not in Ubuntu 24.04's 6.8 kernel (needed an out-of-tree DKMS driver).
  - The in-kernel r8169 supports the RJ45 RTL8127 from **Linux 6.16**, with 6.18 recommended to avoid a shutdown hang ([computingforgeeks](https://computingforgeeks.com/rtl8127-10gbe-linux-proxmox/)).
  - A missing `rtl_nic/rtl8127a-1.fw` → update linux-firmware.
- **Ubuntu 26.04 live-server auto-installs the HWE/OEM kernel** on matching hardware; no manual `linux-oem-*` on the MS-S1 MAX ([msai-setup](https://mortenoh.github.io/msai-setup/ubuntu/installation/)).
- Wi-Fi = MediaTek MT7925. Minisforum's own Linux networking guide was verified on 24.04 ([Minisforum UK](https://www.minisforum.uk/blogs/blog/ms-s1-max-linux-networking-guide)).

## Inference software
- **llama.cpp containers** ([kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes)): `docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv` and `:rocm-10.0`.
  - **Always use `-fa 1` and `--load-mode none`** on Strix Halo.
  - Vulkan RADV is usually stronger on generation and ROCm on prompt processing; it varies by model (*community*).
- **vLLM container** ([kyuz0/amd-strix-halo-vllm-toolboxes](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes)): `docker.io/kyuz0/vllm-therock-gfx1151:latest` (last verified; `:dev` = may regress). Ubuntu 24.04 base, ROCm 10.0.
  - Run with `--device /dev/kfd --device /dev/dri`, video/render groups and `seccomp=unconfined`.
  - **Keep `VLLM_ROCM_USE_AITER` off.**
  - Qwen3.6-35B-A3B has a gfx1151-verified attention profile. The `start-vllm` wizard sets the flags.
  - "Performance benchmarks have not yet been run for this Ubuntu image."
  - AMD's own image tag also exists: `rocm/vllm:rocm7.12.0_gfx1151_ubuntu24.04_py3.12_pytorch_2.9.1_vllm_0.16.0` ([AMD docs](https://rocm.docs.amd.com/en/7.12.0-preview/rocm-for-ai/vllm.html)).
  - Tool calling: `--enable-auto-tool-choice --tool-call-parser <parser for the model>`, **not verified on gfx1151 by a source, so test it**.
- Host prep for containers on Ubuntu: `usermod -aG video,render $USER`, plus a udev rule for `/dev/kfd` and `renderD*` ([strix-halo-toolboxes.com](https://strix-halo-toolboxes.com/)).

## Agents and automation
- **Hermes Agent:**
  - Install: `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`. It brings pinned uv/Python 3.14 and needs git, curl and tar.
  - Commands: `hermes model` → **custom endpoint** (base URL, key, model, context); `hermes doctor` to verify.
  - **Requires a model with ≥ 64,000 tokens of context** ([install docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/getting-started/installation.md); [quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart)).
- **n8n:** see R20 (OpenAI Chat Model node + custom base URL; the Ollama node has no tools).

## Store terms (Micro Center)
- Desktop/notebook computers: **15-day return window**.
- **+14 days with a Micro Center account** (29 days).
- No restocking fees ([Micro Center return policy](https://www.microcenter.com/site/customer-support/return-policy.aspx); [policy overview](https://community.microcenter.com/kb/articles/28-what-is-the-return-policy)).
- A third-party guide claims a 2026 holiday extension (Nov 1 – Dec 25 purchases → returns until Jan 15, 2027), **unverified** ([holiday FAQ](https://microcenter.zendesk.com/hc/en-us/articles/360059340013-Holiday-Extended-Return-Policy)).
