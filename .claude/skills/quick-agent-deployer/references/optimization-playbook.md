# Optimization Playbook (Zora Learnings)

Extracted from Quick Agent Deployer v1.1 Playbook — Section 9.
This file is loaded by qad-scaffold and qad-verify for stretch/reach deployments.

---

## The Core Problem

When a model doesn't fully fit in GPU VRAM, the inference engine must split tensors across GPU memory and system RAM. Ollama handles this automatically but **incorrectly for MoE architectures** — its VRAM estimator miscalculates MoE layer sizes, silently overflows to CUDA_Host, and delivers worse-than-CPU performance while falsely reporting GPU offload.

The solution: bypass Ollama entirely for these models. Use `llama-server` with precise tensor-level control.

---

## MoE Tensor Splitting (`--cpu-moe`)

MoE models (Gemma 4 E2B, E4B, 27B) have two categories of tensors:

| Category | What | VRAM behavior | Placement |
|---|---|---|---|
| **Always-active** | Attention layers (Q/K/V), embeddings, shared expert, layer norms | Accessed every token, needs fast memory | → **GPU VRAM** |
| **Conditionally-active** | 128 routed expert FFNs | Only 8/128 active per token (~6.25%), but all must be in memory | → **System RAM** |

The `--cpu-moe` flag automates this split. It's equivalent to `--override-tensor "\.ffn_(up|down|gate)_exps=CPU"` but without the regex error risk.

Combined with `--n-gpu-layers 999`, the command pushes everything to GPU first, then `--cpu-moe` rips the expert FFNs back to CPU. Result: attention on fast VRAM, experts on ample system RAM.

---

## VRAM Budget Calculator

The skill calculates the exact VRAM budget for any hardware profile:

```
VRAM Budget = [Total VRAM] - [Currently Used VRAM]

Allocation:
  Dense layers (Q4_K_M):     ~[calculated] GB  → GPU
  SWA buffer (single slot):  ~0.3 GB           → GPU
  KV cache (ctx × q8_0):     ~[calculated] GB  → GPU
  CUDA runtime overhead:     ~0.8 GB           → GPU
  ─────────────────────────────────────
  Total GPU allocation:      ~[sum] GB
  Remaining margin:          ~[margin] GB

  MoE experts (128 routed):  ~[calculated] GB  → System RAM
  System RAM required:       [expert size] + 4GB OS overhead
```

If total GPU allocation exceeds available VRAM: reduce context size or drop to a lighter model. The skill never generates a configuration that will OOM.

---

## Critical Optimization Flags

Every stretch/reach launch script includes these flags. Each has a specific, documented reason.

| Flag | Value | Why |
|---|---|---|
| `--n-gpu-layers 999` | Always | Push all layers toward GPU queue |
| `--cpu-moe` | Always (MoE models) | Rip expert FFNs back to system RAM after ngl pushes them to GPU |
| `--ctx-size [N]` | Calculated from VRAM budget | Hard cap prevents KV cache overflow. Default 8192 for ≤8GB VRAM. |
| `-np 1` | Always on <16GB VRAM | **Mission critical.** Prevents SWA buffer from multiplying across parallel slots (900MB → 300MB). |
| `--cache-type-k q8_0` | Always | 50% KV cache compression with <5% speed loss |
| `--cache-type-v q8_0` | Always | Same. **q4_0 is permanently blacklisted** — 92% prefill degradation, worse precision than the compression saves |
| `--flash-attn` | Always (GPU deployments) | Optimizes attention computation on GPU-resident dense layers |
| `--threads [N]` | Physical cores only | Map to real cores, not hyperthreads, for CPU-bound expert evaluation |
| `--jinja` | Always (Gemma 4 models) | Required for Gemma 4's non-standard chat template and tool-calling format |
| `GGML_CUDA_DISABLE_GRAPHS=1` | Always (split-device) | Prevents CUDA graph capture crash on split-device MoE inference |

---

## Quantization Rules

| Quant | Use case | Status |
|---|---|---|
| Q5_K_M | Best quality, larger file | Preferred when VRAM/RAM allows |
| Q4_K_M | Standard, good quality/size balance | Default for most deployments |
| IQ3_XXS and below | Extreme compression | **Not recommended.** MoE models are acutely sensitive to quantization noise — routing decisions degrade, expert specialization collapses. The math doesn't work: even IQ2_XXS (9.66GB) still overflows 8GB VRAM after KV cache + CUDA overhead. |

---

## Context Size Recommendations

| Available VRAM (after model load) | Max safe context (q8_0 KV cache) | Status |
|---|---|---|
| ~2.5 GB free | 8,192 tokens | ✅ Safe / Optimal |
| ~3.5 GB free | 12,288 tokens | ✅ Comfortable |
| ~5.0 GB free | 16,384 tokens | ⚠️ Marginal — monitor |
| <2.0 GB free | 4,096 tokens | ⚠️ Tight — reduce if unstable |

---

## OpenWebUI Performance Notes

For stretch/reach deployments on tight VRAM:
- **Disable auto-title generation** in OpenWebUI settings — it triggers background inference requests that cause KV cache fragmentation and race conditions during the prompt-decode handoff.
- **Single-session usage** — the `-np 1` flag limits to one concurrent request. Opening multiple chat tabs will queue, not parallelize.

---

## Edge Cases

| Situation | Detection | Handling |
|---|---|---|
| Laptop on battery + dGPU | Power source check (Windows/Mac) | Warn: "Plug in for sustained inference. Battery mode may throttle GPU." |
| WSL2 on Windows | `/proc/version` contains "microsoft" | Docker networking: use `--network host` not port mapping. GPU passthrough: do NOT install NVIDIA drivers in WSL2, host driver handles it. |
| Old NVIDIA GPU (Pascal/Turing) | CUDA compute capability < 7.0 | Route to CPU inference or compatible quantization |
| VRAM in use by other processes | `nvidia-smi` current vs. total | Use *available* VRAM not total. Warn if <2GB free. |
| No Docker | `docker --version` fails | Skip OpenWebUI. Use SmolAgents terminal mode + optional Gradio fallback. |
| No Python | `python --version` fails | Generate install instructions first (winget/brew/apt). Pause until confirmed. |
| Corporate proxy | Probe Ollama download + Docker Hub | Offline model transfer instructions. Pre-built Docker image export/import. |
| Port conflicts | Probe all required ports | Auto-remap to next available (checking ALL reserved ports: 3000, 3001, 8080, 8888, 11434). Never remap to another reserved port. |
| AMD GPU without ROCm | `rocm-smi` fails on AMD | Fall back to CPU inference. Note ROCm install for future speedup. |
| Multiple GPUs | `nvidia-smi` lists >1 | Pick strongest by VRAM. Note count. Ollama/llama-server handle multi-GPU automatically. |
| Existing Ollama + models | `ollama list` | Skip re-download. Reuse existing. Only pull what's missing. |
| Existing OpenWebUI | Port 3000 responds | Offer to reuse. Only deploy new if user confirms. |
| KV cache fragmentation (long sessions) | Performance degrades over time | Restart llama-server to clear. Note in cheat sheet. |
| Pre-AVX2 CPU (pre-2013) | CPU flags lack `avx2` | Ollama/llama.cpp falls back to scalar code. ~3-5x slower. Warn user and recommend smallest possible model. |
| Very low RAM (≤4GB) | Total RAM ≤ 4GB | Potato tier. Set aggressive Ollama env vars. See Low-Spec section below. |

---

## Low-Spec Optimizations (Potato + Low Tier)

This section covers optimizations for systems with ≤8GB RAM, no GPU, or very weak GPUs. These are loaded by qad-scaffold and qad-verify for potato/low tier deployments.

### Ollama Environment Variables

Set these BEFORE starting Ollama. On Windows: System Environment Variables. On Linux/Mac: export in shell profile or systemd unit.

| Variable | Potato (≤4GB) | Low (8GB) | Default | Why |
|---|---|---|---|---|
| `OLLAMA_KEEP_ALIVE` | `0` | `60` (seconds) | `5m` | Controls how long models stay in RAM after last request. `0` = unload immediately, freeing RAM for the OS. Critical on ≤4GB. |
| `OLLAMA_NUM_PARALLEL` | `1` | `1` | `1` | Max concurrent requests per model. Each parallel slot multiplies context memory. Never increase on low-spec. |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | `1` | `3` | Only keep one model in memory. Prevents multi-model RAM fights. |
| `OLLAMA_KV_CACHE_TYPE` | `q8_0` | `q8_0` | `f16` | Quantized KV cache. 50% memory savings with minimal quality loss. |

**How Ollama loads models:** Ollama uses mmap by default — the model file is memory-mapped, so the OS can page parts in/out as needed. On systems with swap enabled, this means models larger than physical RAM can technically load, but performance degrades severely as pages swap to disk. **Recommendation for potato tier:** Disable swap during inference if the model fits in RAM; enable swap only as a safety net if it doesn't.

### Context Window Tuning for Low-Spec

Context window size directly impacts RAM usage through the KV cache. Reducing context is the single most impactful optimization on low-spec hardware.

| Tier | Max Context | KV Cache Size (q8_0) | Why |
|---|---|---|---|
| Potato (≤4GB) | 2048 tokens | ~50-100 MB | Minimum viable for basic agent tool calls |
| Low (8GB) | 4096 tokens | ~100-200 MB | Sufficient for most agent patterns including multi-step tool use |
| Standard (16GB+) | 8192 tokens | ~200-400 MB | Comfortable for complex conversations |

**Minimum for agents:** Agent tool-call patterns (system prompt + tool definitions + user query + tool call + tool result + response) typically need 1500-3000 tokens. 2048 is tight but workable if tool definitions are concise. 4096 provides comfortable headroom.

**How to set context in Ollama:** Use `num_ctx` parameter in the API request or create a Modelfile with `PARAMETER num_ctx 2048`. In agent-config.json, the scaffold step sets this per-model.

### Quantization for Dense Small Models

Dense models ≤3B are significantly more tolerant of aggressive quantization than MoE models. The MoE quantization blacklist (IQ3_XXS and below) does NOT apply to dense models.

| Quant | Size Reduction | Quality Impact (≤3B Dense) | When to Use |
|---|---|---|---|
| Q4_K_M | ~60% of FP16 | Minimal (~1-3% benchmark drop) | Default for all tiers |
| Q3_K_M | ~50% of FP16 | Moderate (~5-10% drop) | Potato tier when Q4_K_M doesn't fit |
| Q2_K | ~40% of FP16 | Noticeable (~15-20% drop) | Emergency only — 2GB RAM systems |
| IQ2_XXS | ~30% of FP16 | Heavy (~25-30% drop) | Last resort before switching to smaller model |

**Decision logic:** Always try the next smaller model at Q4_K_M before dropping quantization on the current model. Example: `qwen3:1.7b` at Q4_K_M is almost always better than `llama3.2:3b` at Q2_K.

### Speculative Decoding (llama-server only)

Speculative decoding uses a tiny "draft" model to predict tokens, which the larger "target" model then verifies in batch. This can yield 1.5-2x speedup on CPU because verification is cheaper than generation.

**Status:** Available in llama-server via `--model-draft` flag. Ollama has an open PR (#8134) but not yet merged as of v1.2.

**Setup:**
```bash
llama-server \
  -m /path/to/target-model.gguf \
  --model-draft /path/to/draft-model.gguf \
  --draft-max 8 \
  --threads [physical-cores] \
  --ctx-size 2048 \
  --port 8080
```

**Recommended draft/target pairs:**

| Draft Model | Target Model | Expected Speedup | Notes |
|---|---|---|---|
| `smollm2:135m` | `qwen3:1.7b` | ~1.5-1.8x | Best for potato tier |
| `gemma3:270m` | `llama3.2:3b` | ~1.5-1.7x | Good general pair |
| `gemma3:270m` | `phi4-mini` | ~1.4-1.6x | Different architectures, lower acceptance |

**Requirements:** Both models must be GGUF format. Draft model should be same architecture family as target for best acceptance rates, but cross-architecture works with reduced speedup.

### Agent Architecture Adaptations for Weak Hardware

**Shorter system prompts:** On sub-1B models, every token of system prompt costs real speed. The scaffold step generates minimal system prompts for potato tier — identity + core instructions only, no verbose backstories.

**Lazy tool loading:** Instead of importing all 10 tools at agent startup, potato tier agents declare tools as strings and only import the module when a tool is actually called. Reduces startup memory and initial prompt size.

**Reduced max_steps:** Potato tier agents default to `max_steps=8` (vs 15 for standard). Prevents runaway loops that exhaust quota/time on slow hardware.

**Simpler tool-call format:** Sub-1B models struggle with complex JSON tool-call schemas. For potato tier, the scaffold step uses a simplified `TOOL: tool_name(arg)` format that tiny models handle more reliably than full OpenAI function-calling JSON.

**Cloud-first complex tasks:** On potato tier, the agent script includes a complexity estimator. If the user's request appears to require multi-step reasoning or long output, it routes directly to cloud overflow (if configured) rather than attempting locally. Simple tasks (file reads, lookups, short answers) stay local.
