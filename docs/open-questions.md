# Open questions (need your input)

1. **"Model correction": which do you mean?**
   (a) fine-tuning the model on your data, (b) a critic/verifier model checking and correcting outputs,
   or (c) both, via logged corrections → periodic DPO training. This is the main deciding factor
   between Strix Halo (cheaper, inference-first) and DGX Spark (CUDA, training-first).
2. **Hard budget ceiling?** ~$3,500 / ~$4,500 / ~$7,500?
3. **Hard requirement for 100% local** (no cloud fine-tuning, no frontier API escalation)?
   If yes, the DGX Spark gets more attractive.
4. **What will the "company" do?** (e-commerce, services, content, software...) This decides tool-calling
   vs coding vs long-context vs vision needs, and therefore the daily-driver model.
5. **Noise/placement**: will the box sit in an office/living room (mini PC fan noise matters) or a closet/rack?
6. **Existing network**: do you have 10GbE/2.5GbE switches? (This decides whether the GTR9 Pro's dual 10GbE is worth paying for.)
7. **OS preference**: Ubuntu server headless (recommended), or desktop Linux/Windows?
8. **What PC do you have today?** (GPU model + VRAM, RAM, motherboard DDR4/DDR5). If it has a ≥12 GB GPU,
   a ~$930 RAM upgrade may be the cheapest first step (see video-notes.md).
9. **WiCi**: is the wireless part important to you (using the GPU from a laptop/phone around the house), or was
   the interest mainly InferSSD's SSD-streaming engine? (This decides whether the WiCi One hardware is worth considering at all.)
10. **"INTEL #1"** next to the Beelink in your notes: did you mean the Intel 10GbE NIC on it, or something else?
