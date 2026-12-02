# B02: Buying and vetting the ACEMAGIC M1A PRO+ (phase-1 brain box)

> **Status: superseded (2026-11-30, D-025).** The MS-S1 MAX was bought instead; use [B04](B04-ms-s1-max-bring-up.md).

Source facts: R25 (policies, reviews, 2024 malware incident), R13 (price), E8/E10/E14 (week-one tests). Status: checklist.

## Before you order
- [ ] Buy **directly from acemagic.com**: the 2-year warranty covers official-store purchases only.
- [ ] Pick the right variant: **AMD Ryzen AI MAX+ 395 / 128 GB RAM / 0 GB SSD ($2,999)**. The listing also sells an Intel i9 version.
- [ ] Check the **ship date** shown for that variant (the 2 TB variant shows a Dec 10, 2026 preorder).
- [ ] Choose payment: if **PayPal Pay Monthly** appears, compare its APR (9.99–35.99%) with any 0% offer. A 0% promo beats a 30% APR by ~$700 over 24 months.
- [ ] Screenshot the refund and warranty pages on the order date. **The 30-day window counts from the order date.**
- [ ] Order the NVMe now (4 TB Gen4 TLC with DRAM; not QLC), so it arrives with the box.

## Day 1 (delivery)
- [ ] Keep **all packaging and accessories** (needed for a return).
- [ ] **Never boot the factory Windows image online.** Install the NVMe, then wipe and install Ubuntu LTS from your own USB stick (this addresses the 2024 preinstalled-malware incident).
- [ ] BIOS: update from ACEMAGIC's support page; set **power on after AC loss**; set the memory split / UMA per our engine notes.
- [ ] Note serial and BIOS versions in your own records (not in the repo; rule 6).

## Days 2–14 (inside the return window): keep or return
| Test | Pass means | Ref |
|---|---|---|
| **E14** 6–8 concurrent agents on vLLM (ROCm) | Usable per-agent speed, **outputs verified** (no corruption) | R19 |
| **E8** InferSSD expert streaming (ROCm vs Vulkan) | Giant model runs; hit-rate telemetry reasonable | R14, M09 |
| **E10** weight edit on a 30B MoE | Kernel + forward passes work in RAM | M10 |
| Noise/thermals under 1 h of full load | Acceptable where it'll live (~43 dBA measured by ServeTheHome) | R25 |
| Stability | No crashes over a 24 h soak | — |
If a must-pass test fails, start the return **before the window closes** (calendar reminder ~5 days before the deadline). The buyer pays return shipping for non-defect returns.
