# Hardware Profiles Reference

Extracted from Quick Agent Deployer v1.1 Playbook — Sections 3 and 8.
This file is loaded by qad-detect when profiling hardware and selecting models.

---

## Gemma Model Family

| Model | `ollama pull` | Size | Architecture | Quality |
|---|---|---|---|---|
| Gemma 3 1B | `gemma3:1b` | ~600 MB | Dense | ⭐⭐ Solid |
| Gemma 4 E2B | `gemma4:e2b` | ~900 MB | MoE (~800M active) | ⭐⭐+ Good |
| Gemma 4 E4B | `gemma4:e4b` | ~1.5 GB | MoE (~1.5B active) | ⭐⭐⭐ Strong |
| Gemma 3 12B | `gemma3:12b` | ~7 GB | Dense | ⭐⭐⭐⭐ High |
| Gemma 4 27B MoE | `gemma4:27b` | ~10 GB (Q4_K_M ~16 GB GGUF) | MoE (~4B active) | ⭐⭐⭐⭐+ Very High |
| Gemma 4 31B Dense | `gemma4:31b` | ~19 GB | Dense | ⭐⭐⭐⭐⭐ Frontier |

---

## Hardware → Model Decision Matrix

Every GPU profile from 6GB VRAM up gets three tiers: **Comfortable** (Ollama, fits fully), **Stretch** (llama-server optimized, partial offload), and **Reach** (llama-server with warnings, significant optimization).

| Hardware Profile | Comfortable (Ollama) | Stretch (llama-server) | Reach (llama-server + warnings) | Agent Level |
|---|---|---|---|---|
| **CPU-only, ≤4GB RAM** | `gemma3:1b` | — | — | L1 |
| **CPU-only, 8GB RAM** | `gemma3:1b` + `gemma4:e2b` | — | — | L1 |
| **CPU-only, 16GB+ RAM** | `gemma4:e4b` + `gemma3:1b` | — | — | L1 |
| **AMD APU, 16GB unified** | `gemma4:e4b` + `gemma4:e2b` | — | — | L1 |
| **AMD APU, 32GB+ unified** | `gemma3:12b` + `gemma4:e4b` | — | — | L1/L2 |
| **Apple M, 8GB** | `gemma4:e2b` + `gemma3:1b` | — | — | L1 |
| **Apple M, 16GB** | `gemma4:e4b` + `gemma3:1b` | `gemma3:12b` (~12 tok/s) | — | L1/L2 |
| **Apple M, 24GB** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE (~10 tok/s) | — | L1/L2 |
| **Apple M, 32GB+** | `gemma4:27b` MoE + `gemma3:12b` | `gemma4:31b` Dense | — | L2 |
| **Apple M, 48GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA 4-6GB VRAM** | `gemma4:e4b` + `gemma4:e2b` | — | — | L1 |
| **NVIDIA 6-8GB, 16GB RAM** | `gemma4:e4b` + `gemma4:e2b` | `gemma3:12b` (partial, ~8 tok/s) | — | L1 |
| **NVIDIA 6-8GB, 32GB+ RAM** | `gemma4:e4b` + `gemma4:e2b` | `gemma3:12b` (partial, ~10 tok/s) | `gemma4:27b` MoE `--cpu-moe` (~10-14 tok/s) | L1/L2 |
| **NVIDIA 8-12GB, 16GB RAM** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE (tight RAM) | — | L1/L2 |
| **NVIDIA 8-12GB, 32GB+ RAM** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE `--cpu-moe` (~12-15 tok/s) | `gemma4:31b` Dense (partial, slow) | L2 |
| **NVIDIA 12-16GB, 32GB+ RAM** | `gemma4:27b` MoE + `gemma3:12b` | `gemma4:31b` Dense (partial) | — | L2 |
| **NVIDIA 16-24GB** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA 24GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA Jetson 8GB** | `gemma4:e4b` + `gemma4:e2b` | — | — | L1 |
| **NVIDIA Jetson 16-32GB** | `gemma3:12b` + `gemma4:e4b` | — | — | L1/L2 |
| **NVIDIA Grace Hopper** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **AMD discrete 8GB+** | `gemma3:12b` + `gemma4:e4b` | Same as NVIDIA equiv. (ROCm check) | — | L1/L2 |
| **AMD discrete 16GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |

**"L1/L2" rows:** Hardware-capable of either. User profile signals break the tie (see qad-detect user profiling).

---

## Stretch/Reach Rules

- Stretch models are offered with performance estimates: "Your hardware can also run [model] with optimized VRAM/RAM splitting. Expected ~[N] tok/s. Want to set it up?"
- Reach models are offered with explicit warnings: "Your hardware can attempt [model] but expect reduced performance (~[N] tok/s) and the need for further optimizations. This is experimental."
- Neither is ever auto-deployed. The comfortable tier is always the default.

---

## Gemini 2.5 Flash — Free Tier Integration

Always the third model option when API key is provided. Free tier guardrails enforced client-side.

**⚠️ These limits are configurable defaults — verify current limits at ai.google.dev before deployment.**

| Constraint | Default Limit | Enforcement |
|---|---|---|
| Requests per minute | 10 RPM (configurable) | Rate limiter wrapper in agent script, reads from agent-config.json |
| Requests per day | 500 RPD (configurable) | Counter in agent-config.json, reset daily |
| Tokens per minute | 250K shared (configurable) | Monitored but rarely hit |

**Use for:** Manager/orchestration decisions (L2), complex reasoning overflow (L1), comparison testing.
**Never for:** High-frequency agent loops, bulk processing, latency-sensitive tasks.
**Graceful skip:** If no API key provided, zero friction — entirely optional.

---

## Unified Memory Systems

For Apple Silicon, AMD APU, and NVIDIA Jetson — there is no VRAM/RAM distinction. All system memory is available for inference. The state file schema uses `memory_unified: true` and `memory_total_gb` instead of separate gpu_vram fields.

| Platform | Detection | Memory Treatment |
|---|---|---|
| Apple Silicon (M1-M4) | `sysctl hw.memsize` + chip ID | All RAM available. Metal always supported. |
| AMD APU (Ryzen AI / 7000G / 8000G) | CPU model string, RDNA 3 iGPU | Treat total system RAM as shared pool. Recommend 50% for inference. |
| NVIDIA Jetson | `/proc/device-tree/model` or `tegrastats` | All system memory available to Ollama. |
| NVIDIA Grace Hopper | `nvidia-smi` + unified memory flag | 141GB unified; no constraints. |

---

## Multi-Model Configuration

- **Primary:** Default for all agent tasks
- **Secondary:** Lighter model for quick tool calls, fallback if primary chokes
- **Stretch:** Larger model via optimized llama-server (offered, never forced)
- **Reach:** Largest possible model with significant optimization and performance caveats (offered with honest warnings)
- **Gemini 2.5 Flash:** Cloud overflow when API key is available (always optional)

## Model Version Pinning

Tags like `gemma3:12b` are mutable — Ollama can update them at any time. After pulling, capture the exact model digest and record it in the state file's `model_digests` field. Users can pin to specific quantization versions (e.g., `gemma4:27b-q4_K_M`) for full reproducibility.
