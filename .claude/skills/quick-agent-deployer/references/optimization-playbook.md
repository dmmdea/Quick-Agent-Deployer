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
