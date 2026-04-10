# Hardware Profiles Reference — v2

This file is loaded by Phase 1 (DETECT) for model selection. It contains the model catalog and VRAM tier decision matrix.

---

## Model Catalog

### Gemma Family (Google)

| Model | `ollama pull` | Size | Architecture | Quality |
|---|---|---|---|---|
| Gemma 3 1B | `gemma3:1b` | ~600 MB | Dense | ⭐⭐ |
| Gemma 4 E2B | `gemma4:e2b` | ~900 MB | MoE (~800M active) | ⭐⭐+ |
| Gemma 4 E4B | `gemma4:e4b` | ~1.5 GB | MoE (~1.5B active) | ⭐⭐⭐ |
| Gemma 3 4B | `gemma3:4b` | ~2.5 GB | Dense | ⭐⭐⭐ |
| Gemma 3 12B | `gemma3:12b` | ~7 GB | Dense | ⭐⭐⭐⭐ |
| Gemma 4 12B | `gemma4:12b` | ~8 GB | Dense | ⭐⭐⭐⭐ |
| Gemma 4 27B MoE | `gemma4:27b` | ~10 GB Q4 / ~16 GB GGUF | MoE (~4B active) | ⭐⭐⭐⭐+ |
| Gemma 4 31B Dense | `gemma4:31b` | ~19 GB | Dense | ⭐⭐⭐⭐⭐ |

### Qwen Family (Alibaba)

| Model | `ollama pull` | Size | Architecture | Quality |
|---|---|---|---|---|
| Qwen3 0.6B | `qwen3:0.6b` | ~523 MB | Dense | ⭐⭐ |
| Qwen3 1.7B | `qwen3:1.7b` | ~1.4 GB | Dense | ⭐⭐+ |
| Qwen3 4B | `qwen3:4b` | ~2.6 GB | Dense | ⭐⭐⭐ |
| Qwen3 8B | `qwen3:8b` | ~5.2 GB | Dense | ⭐⭐⭐⭐ |
| Qwen3 14B | `qwen3:14b` | ~9 GB | Dense | ⭐⭐⭐⭐ |
| Qwen3 32B | `qwen3:32b` | ~20 GB | Dense | ⭐⭐⭐⭐⭐ |
| DeepSeek-R1 32B | `deepseek-r1:32b` | ~20 GB | Dense (reasoning) | ⭐⭐⭐⭐⭐ |
| DeepSeek-R1 70B | `deepseek-r1:70b` | ~42 GB | Dense (reasoning) | ⭐⭐⭐⭐⭐+ |

### Small / Specialist Models

| Model | `ollama pull` | Size | Best Use |
|---|---|---|---|
| Phi-4 Mini | `phi4-mini:3.8b` | ~2.5 GB | Instruction following, tool calling |
| SmolLM2 1.7B | `smollm2:1.7b` | ~1.1 GB | Extremely constrained hardware |
| Llama 3.2 3B | `llama3.2:3b` | ~2.0 GB | Fast general tasks |

---

## VRAM Tier → Model Decision Matrix

**Executor:** Fast, always loaded in Ollama. Selected for comfortable VRAM fit.
**Reasoner:** More capable, loaded on-demand via llama-swap with q8_0 KV cache (default).
Use q4_0 KV cache for ~4x context with modest quality tradeoff.

| Hardware Profile | Executor (Ollama) | Reasoner (llama-swap, q8_0 KV) | Agent Level |
|---|---|---|---|
| **CPU-only, ≤4GB RAM** | `smollm2:1.7b` or `qwen3:0.6b` | Cloud fallback recommended | L1 |
| **CPU-only, 8GB RAM** | `qwen3:1.7b` + `gemma4:e2b` | — (CPU too slow for on-demand load) | L1 |
| **CPU-only, 16GB+ RAM** | `qwen3:4b` + `phi4-mini:3.8b` | `qwen3:8b` (slow ~2-4 tok/s) | L1 |
| **AMD APU, 16GB unified** | `gemma4:e4b` + `qwen3:4b` | — | L1 |
| **AMD APU, 32GB+ unified** | `gemma3:12b` + `qwen3:8b` | `qwen3:14b` | L1/L2 |
| **Apple M, 8GB** | `qwen3:4b` + `gemma4:e4b` | — | L1 |
| **Apple M, 16GB** | `gemma3:4b` + `qwen3:4b` | `gemma3:12b` (~12 tok/s) | L1/L2 |
| **Apple M, 24GB** | `gemma3:12b` + `qwen3:8b` | `gemma4:27b` MoE (~10 tok/s) | L1/L2 |
| **Apple M, 32GB+** | `gemma4:27b` MoE + `gemma3:12b` | `qwen3:32b` | L2 |
| **Apple M, 48GB+** | `qwen3:32b` + `gemma3:12b` | `deepseek-r1:32b` | L2 |
| **NVIDIA 4-6GB VRAM** | `gemma3:4b` + `phi4-mini:3.8b` | — (tight) | L1 |
| **NVIDIA 6-8GB, 16GB RAM** | `qwen3:8b` Q4 + `gemma3:4b` | `gemma4:12b` (partial, ~8 tok/s) | L1 |
| **NVIDIA 6-8GB, 32GB+ RAM** | `qwen3:8b` Q4 + `gemma3:4b` | `gemma4:27b` MoE `--cpu-moe` (~10-14 tok/s) | L1/L2 |
| **NVIDIA 8-12GB, 16GB RAM** | `gemma3:12b` + `qwen3:8b` | `gemma4:27b` MoE (tight RAM) | L1/L2 |
| **NVIDIA 8-12GB, 32GB+ RAM** | `gemma3:12b` + `qwen3:8b` | `gemma4:27b` MoE `--cpu-moe` (~12-15 tok/s) | L2 |
| **NVIDIA 12-16GB, 32GB+ RAM** | `gemma4:27b` MoE + `gemma3:12b` | `qwen3:32b` (partial) | L2 |
| **NVIDIA 16-24GB** | `gemma4:31b` Dense + `gemma3:12b` | `qwen3:32b` or `deepseek-r1:32b` | L2 |
| **NVIDIA 24GB+** | `qwen3:32b` + `gemma4:12b` | `deepseek-r1:70b` (partial) | L2 |
| **NVIDIA Jetson 8GB** | `gemma4:e4b` + `qwen3:4b` | — | L1 |
| **NVIDIA Jetson 16-32GB** | `gemma3:12b` + `qwen3:8b` | `qwen3:14b` | L1/L2 |
| **NVIDIA Grace Hopper** | `qwen3:32b` + `gemma3:12b` | `deepseek-r1:70b` | L2 |
| **AMD discrete 8GB+** | `gemma3:12b` + `qwen3:8b` | Same as NVIDIA equiv. (ROCm check req.) | L1/L2 |
| **AMD discrete 16GB+** | `gemma4:31b` Dense + `gemma3:12b` | `deepseek-r1:32b` | L2 |

**"L1/L2" rows:** Hardware is capable of either. User profile signals break the tie (see Phase 1).

---

## Unified Memory Systems

For Apple Silicon, AMD APU, and NVIDIA Jetson — there is no VRAM/RAM distinction. All system memory is available for inference. Set `memory_unified: true` and use `memory_total_gb` instead of separate gpu_vram fields.

| Platform | Detection | Memory Treatment |
|---|---|---|
| Apple Silicon (M1-M4) | `sysctl hw.memsize` + chip ID | All RAM available. Metal always supported. |
| AMD APU (Ryzen AI / 7000G / 8000G) | CPU model string, RDNA 3 iGPU | Treat total RAM as shared pool. Recommend 50% for inference. |
| NVIDIA Jetson | `/proc/device-tree/model` or `tegrastats` | All system memory available to Ollama. |
| NVIDIA Grace Hopper | `nvidia-smi` + unified memory flag | 141GB unified; no constraints. |

---

## MoE Stretch/Reach Rules

- Stretch models offered with performance estimates: "Your hardware can also run {model} with optimized VRAM/RAM splitting. Expected ~{N} tok/s. Want to set it up?"
- Reach models offered with explicit warnings: "Your hardware can attempt {model} but expect reduced performance and need for further optimization."
- Neither is ever auto-deployed. The Executor tier is always the default.
- MoE models (Gemma 4 E2B, E4B, 27B) require `--cpu-moe` flag with llama-server for correct VRAM/RAM tensor splitting. See `references/optimization-playbook.md`.

---

## Cloud Fallback

Gemini 2.5 Flash is the default cloud fallback. Always optional. Free tier guardrails enforced client-side (configurable defaults — verify current limits at ai.google.dev).

| Constraint | Default | Enforcement |
|---|---|---|
| Requests per minute | 10 RPM | Rate limiter in agent script |
| Requests per day | 500 RPD | Counter in agent-config.json, reset daily |
| Tokens per minute | 250K | Monitored but rarely hit |

**Use for:** Complex reasoning overflow, manager/orchestration in Level 2, tasks requiring web knowledge.
**Never for:** High-frequency agent loops, bulk processing, latency-sensitive tasks.

---

## Model Version Pinning

Tags like `gemma3:12b` are mutable — Ollama can update them. After pulling, capture the exact model digest and store in state files `model_digests` field. Users can pin to specific quantization versions (e.g., `gemma4:27b-q4_K_M`) for full reproducibility.
