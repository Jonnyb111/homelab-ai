# B01: RTX 3060 desktop as a LAN inference / critic node (draft)

Status: **draft**. Fill in the unknown specs first (questionnaire Q8). Commands come from the engines' READMEs (R01, R04).

## 0. Before you start
- [ ] Record specs: CPU, RAM (size + DDR4/DDR5), motherboard model, free M.2 slots + PCIe gen, PSU watts, 3060 VRAM (12 or 8 GB)
- [ ] Buy the NVMe: Gen4, 4 TB, TLC with DRAM cache (SN850X class). **Not QLC/DRAM-less** (R01: 0.10 vs 0.28 tok/s)

## 1. OS
- Ubuntu Server/Desktop LTS on the new NVMe (or keep Windows on the old drive and dual-boot).
- NVIDIA driver + CUDA toolkit (InferSSD's Linux installer builds from source and needs the CUDA toolkit; it also requires systemd with cgroup v2).

## 2. Engines
```bash
sudo apt install git python3 build-essential cmake ninja-build
```
```bash
curl -fsSL https://github.com/wici-ai/inferssd/releases/latest/download/install.sh | sh
```
```bash
git clone https://github.com/Jonnyb111/colibri ~/colibri
```
```bash
cd ~/colibri && ./start-here.sh --list
```

## 3. Models (put them on the new NVMe)
```bash
inferssd serve -hf unsloth/Qwen3.6-35B-A3B-GGUF --model-dir /mnt/nvme/models
```
Then the critic: DeepSeek-V4.1-Flash UD-IQ1_S (233 GB) first, since it's the smallest. See R04 for the file list.

## 4. Serve on the LAN, securely
- `inferssd serve ... --host 0.0.0.0` exposes port 8080 **with no authentication**.
- Install Tailscale on the desktop and laptop and bind to the tailnet only, or put Caddy/nginx with an API key in front.

## 5. Point the laptop at it
OpenAI base URL `http://<desktop>:8080/v1` in OpenCode / Claude Code-compatible tools / the agent.

## 6. Run E1–E4 and log the results in `../../06-benchmark/output/results-log.md`
