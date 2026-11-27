# Glossary

- **MoE (mixture of experts)**: a model with many "expert" sub-networks, of which only a few run per token.
  This is why a 763B model can run from an SSD: only a few GB are needed per token.
- **Active parameters (e.g. A3B)**: parameters actually used per token (3B), versus total parameters.
- **Expert streaming / SSD offload**: keep the experts on NVMe and load them on demand (colibri, InferSSD).
- **Prefill**: reading the prompt (tokens/s in). This matters most for critics, RAG and long documents.
- **Decode**: generating output (tokens/s out). This matters most for chat and long answers.
- **Quantization (Q4, IQ2_XS, int4…)**: fewer bits per weight, giving a smaller, faster model at slightly lower quality.
- **GGUF**: the llama.cpp model file format. InferSSD and colibri both read it.
- **Unified memory**: CPU and GPU share one RAM pool (Strix Halo, DGX Spark, Mac).
- **Drafter / critic**: a small fast model writes the draft; a big model checks it (see M04).
- **LoRA / DPO**: cheap fine-tuning methods. DPO learns from (bad, corrected) pairs.
- **ICM**: Interpretable Context Methodology: this repo's folder layout.
