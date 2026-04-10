# QAD v2 — Optimization Playbook

## Purpose

Reference for llama-server flags, KV cache quantization tiers, context sizing, and performance edge cases. Loaded by phase-install.md (tq3_0 quality gate) and phase-verify.md (benchmark thresholds).

---

## 1. KV Cache Quantization Tiers

KV cache quantization shrinks the memory footprint of the attention cache, enabling larger context windows on the same hardware.

| Tier | Type | Memory Multiplier | Context Gain | Status | When to Use |
|---|---|---|---|---|---|
| Baseline | f16 | 1× | — | Always available | Debugging only; never ship |
| Default | q8_0 | ~0.5× | ~2× context | ✅ Recommended | All deployments |
| Standard | q4_0 | ~0.25× | ~4× context | ⚠️ Sanity check required | User requests larger context |
| Experimental | tq3_0 | ~0.20× | ~4.9× context | 🧪 Quality gate required | Power users only |

### q8_0 (Default — Always Use)

```
--cache-type-k q8_0 --cache-type-v q8_0
```

No quality degradation. No gate required. Use for all standard deployments.

### q4_0 (Standard Option — Sanity Check Required)

Before enabling q4_0, run the sanity check procedure defined in phase-install.md § q4_0 Sanity Check. Abort and fall back to q8_0 if the check fails.

Flags:
```
--cache-type-k q4_0 --cache-type-v q4_0
```

Common failure modes: factual drift on long conversations, repetition loops after ~8K tokens.

### tq3_0 (Experimental — Mandatory Quality Gate)

TurboQuant 3-bit. Highest compression. Non-trivial quality risk on some models.

Flags:
```
--cache-type-k tq3_0 --cache-type-v tq3_0
```

The full 5-test quality gate is defined in phase-install.md § tq3_0 Quality Gate. Gate includes:
1. Multi-hop reasoning (3-hop chain)
2. Long-context retrieval (needle-in-haystack, 50% depth)
3. Code generation (function + unit test, syntax + logic check)
4. Instruction following (6-constraint task)
5. Consistency (same question ×3 paraphrases, variance check)

**Auto-revert triggers:** Any test scoring below threshold causes automatic revert to q8_0.

Do not offer tq3_0 as a default option. Present only when the user explicitly requests maximum context.

---

## 2. llama-server Critical Flags

### Complete Flag Reference

| Flag | Value | Purpose | Required When |
|---|---|---|---|
| `--model` | path/to/model.gguf | Model file path | Always |
| `--n-gpu-layers` | 999 | Offload all layers to GPU | Always (Ollama handles this automatically) |
| `--cpu-moe` | (flag, no value) | Route MoE expert FFNs to CPU RAM | MoE models (Mixtral, Qwen MoE, DeepSeek MoE) |
| `--ctx-size` | see table below | Context window size | Always |
| `-np` | 1 | Parallel slots (1 = no multi-session overhead) | Always for <16GB VRAM |
| `--cache-type-k` | q8_0 | Key cache quantization | Always |
| `--cache-type-v` | q8_0 | Value cache quantization | Always |
| `--flash-attn` | (flag) | Flash Attention 2 (reduces VRAM ~30%) | Always when supported |
| `--threads` | N_physical_cores | CPU threads for non-GPU layers | Always |
| `--jinja` | (flag) | Enable Jinja2 chat templates | Always for instruct models |
| `--host` | 0.0.0.0 | Bind address | Multi-container access |
| `--port` | 8080 | API port | Always |

### Environment Variables

| Variable | Value | Purpose |
|---|---|---|
| `GGML_CUDA_DISABLE_GRAPHS` | 1 | Required for split-device (GPU+CPU) setups |
| `CUDA_VISIBLE_DEVICES` | 0 | Explicit GPU selection (multi-GPU: pick strongest by VRAM) |

### MoE Tensor Splitting (`--cpu-moe`)

Mixture-of-Experts models (Mixtral, Qwen MoE, DeepSeek-R1 671B, Qwen3-235B-A22B) have two tensor types:
- **Attention tensors** — small, high-bandwidth, must stay on VRAM
- **Expert FFN tensors** — large, lower-bandwidth, can live in CPU RAM

Without `--cpu-moe`, Ollama's VRAM estimator silently overflows expert tensors into CUDA Host RAM. This causes stalls (data crosses PCIe on every forward pass) and often crashes on smaller GPUs.

With `--cpu-moe`, llama-server explicitly routes FFN expert tensors to RAM while keeping attention on VRAM. Result: stable inference at near-full GPU utilization.

**Always use `--cpu-moe` for MoE models.** Never use Ollama's built-in serving for MoE models when the VRAM budget is tight.

Example launch (DeepSeek-R1-32B, 24GB GPU):
```bash
GGML_CUDA_DISABLE_GRAPHS=1 \
llama-server \
  --model ~/models/deepseek-r1-32b-q4_k_m.gguf \
  --n-gpu-layers 999 \
  --cpu-moe \
  --ctx-size 32768 \
  -np 1 \
  --cache-type-k q8_0 \
  --cache-type-v q8_0 \
  --flash-attn \
  --threads 8 \
  --jinja \
  --host 0.0.0.0 \
  --port 8080
```

---

## 3. Context Size Recommendations

Context size is computed per model, not per GPU. Primary constraint: `VRAM_budget = Total_VRAM - Model_VRAM - Overhead`.

### Formula

```
KV_cache_bytes = ctx_size × n_layers × n_heads × head_dim × 2 × dtype_bytes
```

Where:
- `2` = key + value
- `dtype_bytes` = 2 (f16) / 1 (q8_0) / 0.5 (q4_0) / ~0.41 (tq3_0)

### Safe Context Targets by Tier

| Model Size | VRAM Budget | q8_0 Ctx | q4_0 Ctx | Notes |
|---|---|---|---|---|
| 3B–4B | 4GB | 16K | 32K | Phi-4 Mini, Qwen3-4B |
| 7B–8B | 8GB | 16K | 32K | Qwen3-8B, Llama 3.1 8B |
| 12B–14B | 12GB | 16K | 32K | Qwen3-14B |
| 27B–32B | 20–24GB | 16K–32K | 32K–64K | Gemma4-27B, DeepSeek-R1-32B |
| 70B+ | 48GB+ | 16K | 32K | Offload remainder with --cpu-moe |

### Unified Memory Systems (Apple Silicon, AMD APU, Jetson)

Treat all system RAM as VRAM budget. Use full 50% of RAM for Ollama inference (set `OLLAMA_MAX_LOADED_MODELS=1` to prevent model thrashing).

```
Apple M3 Pro 36GB → VRAM_budget = 18GB → 27B model fits; q8_0 ctx 32K
AMD Ryzen AI 32GB → VRAM_budget = 16GB → 12B–14B model; q8_0 ctx 16K
```

---

## 4. OpenWebUI Performance Notes

### Disable Auto-Title Generation

Auto-title generation runs a second inference call per conversation. On CPU-offloaded models this adds 2–5 seconds per session start.

Turn off in OpenWebUI: Settings → Interface → Title Auto-Generation → Off

### Single Parallel Slot (`-np 1`)

With `-np 1`, llama-server serves one request at a time. This maximizes throughput for single-user deployments and prevents VRAM fragmentation from parallel KV caches.

Multi-user deployments (shared server): increase `-np` to 2–4, but budget additional VRAM per slot: `extra_VRAM = ctx_size × kv_bytes_per_token × np`.

### Temperature and Sampling

For tool-call agents, use low temperature (0.1–0.3) and disable top-p sampling. Stochastic tool calls cause non-deterministic JSON output that breaks agent parsing.

In `agent-config.json`:
```json
"temperature": 0.1,
"top_p": 1.0,
"top_k": 1
```

---

## 5. Benchmark Thresholds

Used by phase-verify.md to classify model performance:

| Generation Speed | Classification | Action |
|---|---|---|
| ≥ 15 tok/s | ✅ Fast | No action |
| 8–14 tok/s | ✅ Acceptable | Note in verify report |
| 3–7 tok/s | ⚠️ Slow | Suggest lighter Executor model |
| < 3 tok/s | ❌ Too slow | Block agent start; recommend model downgrade |

Stretch model (llama-server) thresholds:
| Generation Speed | Classification | Action |
|---|---|---|
| ≥ 10 tok/s | ✅ Acceptable | — |
| 5–9 tok/s | ⚠️ Check flags | Re-read § 2; verify `--cpu-moe`, `--flash-attn`, `GGML_CUDA_DISABLE_GRAPHS=1` |
| < 5 tok/s | ❌ Flag problem | Re-run with `-v` logging; check VRAM split |

Benchmark warm-up: always discard first generation (cold start / model load). Measure tokens 2–5 and average.

---

## 6. Edge Cases

| Scenario | Symptom | Fix |
|---|---|---|
| Laptop on battery | Generation 30–50% slower than plugged | Notify user; no fix available. Record in verify report. |
| WSL2 with IPv6 enabled | DNS failures, model pull hangs | `echo -e "[network]\ngenerateResolvConf = false" >> /etc/wsl.conf` then `wsl --shutdown` |
| Old NVIDIA GPU (compute < 7.5) | Flash Attention crashes | Remove `--flash-attn` flag; accept ~30% higher VRAM |
| AMD GPU (ROCm < 5.7) | Ollama install fails | Ollama requires ROCm 5.7+. Use CPU-only mode. |
| Docker Desktop not running | OpenWebUI container fails to start | Start Docker Desktop before `docker run` |
| Port 11434 in use (not by Ollama) | `ollama serve` fails to bind | `lsof -i :11434` (Linux) / `netstat -ano | findstr 11434` (Windows) to find conflict |
| MoE model OOM without `--cpu-moe` | CUDA out of memory after load | Add `--cpu-moe`; reload model |
| Path with spaces (Windows) | Script execution fails silently | Use script-file pattern: write path to temp .txt, read in script |
| tq3_0 not supported by llama.cpp version | Flag rejected at startup | Update llama-server to ≥ b3800; or fall back to q4_0 |
| Multi-GPU system | Only one GPU used | Set `CUDA_VISIBLE_DEVICES=0,1` and verify `--n-gpu-layers` distributes across both |
| Apple Silicon MPS fallback | `--n-gpu-layers` ignored by Ollama | Ollama uses Metal natively; `--n-gpu-layers` not needed. llama-server uses `--n-gpu-layers 999` with Metal. |
| Jetson CUDA ldconfig missing | `libcuda.so` not found | `echo "/usr/local/cuda/lib64" | sudo tee /etc/ld.so.conf.d/cuda.conf && sudo ldconfig` |

---

## 7. llama-swap Configuration (Reasoner On-Demand)

llama-swap intercepts Ollama API calls and routes by model name. Config file at `~/.config/llama-swap/config.yaml`.

```yaml
# Additive in Guest mode — never overwrite, append new model entry only
models:
  - name: "reasoner"
    cmd: >
      llama-server
        --model ~/models/reasoner.gguf
        --n-gpu-layers 999
        --cpu-moe
        --ctx-size 32768
        -np 1
        --cache-type-k q8_0
        --cache-type-v q8_0
        --flash-attn
        --threads 8
        --jinja
        --port 8081
    port: 8081
    ttl: 300   # unload after 5 min idle
```

**Guest mode rule:** In Guest mode, QAD only appends the new Reasoner model entry. It never modifies existing entries or changes the `listen` port. If the file does not exist, create it fresh. If it exists, read current contents, append new model block, write back.

Port for llama-swap proxy: 8082 (reserved). Do not remap.

---

## References

- phase-install.md — q4_0 sanity check and tq3_0 quality gate procedures
- phase-verify.md — benchmark execution and threshold enforcement
- hardware-profiles.md — VRAM tier → model selection matrix
- standalone-ops.md — KV cache swap procedure (hot-swap without full reinstall)
