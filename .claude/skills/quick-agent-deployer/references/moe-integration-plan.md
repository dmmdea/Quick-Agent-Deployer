# MoE Integration Plan — DeepSeek-V2-Lite & Qwen3 30B-A3B

Quick Agent Deployer v1.2 — Future Model Additions

---

## Executive Summary

Two MoE models have been identified as strong candidates for the QAD hardware profiles. Both use sparse activation to deliver outsized quality relative to their memory footprint, making them ideal for stretch/reach tiers on mid-range hardware.

---

## Candidate 1: DeepSeek-V2-Lite (15.7B total, ~2.4B active)

### Why It Fits

- **15.7B total parameters** with only ~2.4B active per token (MoE with 64 experts, 6 active)
- Entire model in Q4_K_M: ~9 GB disk, ~10-11 GB RAM loaded
- Active parameter count (~2.4B) is comparable to Gemma 4 E4B but with a much larger expert pool for domain diversity
- Excellent at coding, math, and reasoning — areas where smaller dense models struggle

### Hardware Profile Placement

| Profile | Role | Why |
|---|---|---|
| **NVIDIA 6-8GB, 16GB RAM** | Stretch | Dense layers fit VRAM, experts on RAM via `--cpu-moe` |
| **NVIDIA 8-12GB, 16GB RAM** | Comfortable | Fits fully in VRAM at Q4_K_M |
| **Apple M, 16GB** | Stretch | Unified memory handles full model, ~8-10 tok/s est. |
| **CPU-only, 16GB+ RAM** | Stretch | All CPU, ~2-4 tok/s, but quality justifies it |

### Ollama Support Status

- **Not yet available via `ollama pull`** — requires manual GGUF download from HuggingFace
- HuggingFace GGUF: available from community quantizations (bartowski, TheBloke successors)
- Requires llama-server for optimal MoE tensor splitting — Ollama's estimator will miscalculate (same issue as Gemma 4 27B)

### Integration Steps

1. Add to Model Catalog in hardware-profiles.md under a new "MoE Medium (15B-20B)" section
2. Add hardware profile rows for stretch placements listed above
3. Add llama-server launch flags to optimization-playbook.md:
   - `--cpu-moe` (64 experts, 6 active — different ratio than Gemma 4)
   - VRAM budget: dense layers ~3.5 GB, KV cache ~0.5 GB, remainder for experts if VRAM allows
4. Update step-detect.md model selection to include DeepSeek-V2-Lite as stretch option
5. Update agent-scaffolds.md `build_model()` to handle DeepSeek model prefix (`deepseek/` via LiteLLM)

### Risks

- Community GGUF quantizations — quality varies by quantizer. Need to pin a specific trusted source.
- MoE routing in DeepSeek-V2 is different from Gemma 4 (shared experts + routed experts). Verify `--cpu-moe` flag handles both architectures correctly in current llama.cpp.
- License: DeepSeek-V2-Lite uses a permissive license but verify before including in recommendations.

---

## Candidate 2: Qwen3 30B-A3B (30.5B total, ~3B active)

### Why It Fits

- **30.5B total parameters** with only ~3B active per token (MoE with 128 experts, 8 active)
- Same expert architecture ratio as Gemma 4 27B (128/8) but larger total — broader expert pool
- Q4_K_M: ~17 GB disk, ~19-20 GB RAM loaded
- 40K context window (vs Gemma 4 27B's 16K) — significant advantage for agent memory and document processing
- Strong multilingual support (100+ languages) via Qwen3 training
- Supports both "thinking" mode (chain-of-thought) and "non-thinking" mode (fast response)

### Hardware Profile Placement

| Profile | Role | Why |
|---|---|---|
| **NVIDIA 8-12GB, 32GB+ RAM** | Stretch | Dense on GPU, experts on RAM, ~8-12 tok/s with `--cpu-moe` |
| **NVIDIA 12-16GB, 32GB+ RAM** | Comfortable | Fits with partial offload, fast enough for primary use |
| **Apple M, 32GB+** | Stretch | Unified memory, ~8-10 tok/s, excellent quality |
| **Apple M, 48GB+** | Comfortable | Fits fully, fast inference |
| **NVIDIA 24GB+** | Comfortable | Fits fully in VRAM |

### Ollama Support Status

- **Available via `ollama pull qwen3:30b-a3b`** — first-class Ollama support
- This is a significant advantage over DeepSeek-V2-Lite — no manual GGUF setup needed
- However, Ollama's MoE estimator issue still applies for stretch placements. Use llama-server when partial offload is needed.

### Integration Steps

1. Add to Model Catalog in hardware-profiles.md under "MoE Large (27B-35B)" section alongside Gemma 4 27B
2. Add hardware profile rows for comfortable and stretch placements
3. Optimization playbook: same `--cpu-moe` pattern as Gemma 4 27B (128 experts, 8 active)
4. Update step-detect model selection:
   - On **NVIDIA 8-12GB, 32GB+ RAM**: offer Qwen3 30B-A3B as alternative to Gemma 4 27B stretch (larger context wins for document-heavy use cases)
   - On **Apple M, 32GB+**: offer as alternative stretch to Gemma 4 31B Dense (MoE speed advantage)
5. Add thinking/non-thinking mode toggle to agent-config.json: `"qwen3_thinking_mode": true` — enables chain-of-thought for complex tasks, disables for speed on simple tasks

### Risks

- At 30.5B total, the model is 3.5B larger than Gemma 4 27B. On tight hardware (8-12GB VRAM), this means fewer dense layers fit on GPU → slightly slower than Gemma 4 27B.
- Thinking mode generates significantly more tokens. On potato/low tier, this could exhaust context and slow inference. Default to non-thinking mode on those tiers.
- Qwen3 is newer (April 2025) — less battle-tested in production agent loops than Gemma 4.

---

## Implementation Priority

1. **Qwen3 30B-A3B first** — Ollama support makes integration frictionless. Slot it in as an alternative to Gemma 4 27B for users who need longer context or multilingual support.
2. **DeepSeek-V2-Lite second** — requires manual GGUF setup, so it's a "technical user" option. Add to the catalog but don't auto-recommend until Ollama support arrives.

## Hardware Profiles Update Scope

When integrating these models, the following files need updates:
- `hardware-profiles.md` — new model catalog entries + hardware profile rows
- `optimization-playbook.md` — DeepSeek-V2-Lite specific flags (if MoE architecture differs)
- `step-detect.md` — model selection logic for new options
- `agent-scaffolds.md` — `build_model()` for DeepSeek prefix handling
- `step-scaffold.md` — agent-config.json gains `qwen3_thinking_mode` field
- `SKILL.md` — version bump to 1.3.0 when these are added
