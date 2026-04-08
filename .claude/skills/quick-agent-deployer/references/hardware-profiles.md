# Hardware Profiles Reference

Extracted from Quick Agent Deployer v1.2 Playbook — Sections 3 and 8.
This file is loaded by qad-detect when profiling hardware and selecting models.

---

## Model Catalog — All Providers

### Ultra-Small Models (Sub-1B) — Potato Tier

| Model | `ollama pull` | Size | Context | Architecture | Best For |
|---|---|---|---|---|---|
| SmolLM2 135M | `smollm2:135m` | 271 MB | 8K | Dense | Absolute minimum viable model |
| Gemma 3 270M | `gemma3:270m` | 292 MB | 32K | Dense | Ultra-compact general chat |
| FunctionGemma 270M | `functiongemma:270m` | 301 MB | 32K | Dense (function-tuned) | **Tool-call routing specialist** — ideal secondary for agents |
| Qwen 2.5 0.5B | `qwen2.5:0.5b` | ~400 MB | 32K | Dense | Multilingual, structured output |
| Qwen3 0.6B | `qwen3:0.6b` | 523 MB | 40K | Dense | Newest generation, best reasoning at sub-1B |
| SmolLM2 360M | `smollm2:360m` | 726 MB | 8K | Dense | Better general quality than 135M/270M |

### Small Models (1B–2B) — Low Tier

| Model | `ollama pull` | Size | Context | Architecture | Best For |
|---|---|---|---|---|---|
| Gemma 3 1B | `gemma3:1b` | ~600 MB | 32K | Dense | Solid general, good instruction following |
| Llama 3.2 1B | `llama3.2:1b` | ~700 MB | 128K | Dense | Balanced general, long context |
| Gemma 4 E2B | `gemma4:e2b` | ~900 MB | 16K | MoE (~800M active) | Efficient MoE, punches above weight |
| Qwen 2.5 Coder 1.5B | `qwen2.5-coder:1.5b` | 986 MB | 32K | Dense | **Code specialist** — best tiny code model |
| Qwen 2.5 1.5B | `qwen2.5:1.5b` | ~1 GB | 32K | Dense | Strong multilingual, structured output |
| DeepSeek R1 1.5B | `deepseek-r1:1.5b` | 1.1 GB | 128K | Dense (Qwen distill) | **Chain-of-thought reasoning** at 1.5B |
| Qwen3 1.7B | `qwen3:1.7b` | 1.4 GB | 40K | Dense | Newest gen, best quality at ~1.7B |
| SmolLM2 1.7B | `smollm2:1.7b` | 1.8 GB | 8K | Dense | Solid general |
| Granite 3.1 Dense 2B | `granite3.1-dense:2b` | ~1.5 GB | 8K | Dense | **Tool use + RAG specialist** — IBM enterprise |

### Medium-Small Models (3B–4B) — Low-Mid Tier

| Model | `ollama pull` | Size | Context | Architecture | Best For |
|---|---|---|---|---|---|
| Gemma 4 E4B | `gemma4:e4b` | ~1.5 GB | 16K | MoE (~1.5B active) | Efficient MoE, strong quality |
| Llama 3.2 3B | `llama3.2:3b` | ~2 GB | 128K | Dense | Balanced general, long context |
| Qwen 2.5 3B | `qwen2.5:3b` | ~2 GB | 32K | Dense | Strong multilingual reasoning |
| Phi-4 Mini | `phi4-mini` | ~2.5 GB | 128K | Dense (3.8B) | **Best instruction following** at this tier |
| Gemma 3 4B | `gemma3:4b` | ~3 GB | 128K | Dense | Good general, multimodal |

### Standard Models (12B+) — Mid/High Tier (unchanged from v1.1)

| Model | `ollama pull` | Size | Architecture | Quality |
|---|---|---|---|---|
| Gemma 3 12B | `gemma3:12b` | ~7 GB | Dense | ⭐⭐⭐⭐ High |
| Gemma 4 27B MoE | `gemma4:27b` | ~10 GB (Q4_K_M ~16 GB GGUF) | MoE (~4B active) | ⭐⭐⭐⭐+ Very High |
| Gemma 4 31B Dense | `gemma4:31b` | ~19 GB | Dense | ⭐⭐⭐⭐⭐ Frontier |

---

## Task-Specific Secondary Model Selection

When the detect step identifies a user's primary use case, it should select the best secondary model for that task pattern. This is especially important on low-spec hardware where every token counts.

| User Intent | Best Secondary (sub-1B) | Best Secondary (1B–2B) | Why |
|---|---|---|---|
| General / unknown | `gemma3:270m` | `gemma3:1b` | Safe defaults, good instruction following |
| Agent tool calling | `functiongemma:270m` | `granite3.1-dense:2b` | Purpose-built for function calls / tool use |
| Coding | `qwen3:0.6b` | `qwen2.5-coder:1.5b` | Best code quality at each size tier |
| Reasoning / analysis | `qwen3:0.6b` | `deepseek-r1:1.5b` | Chain-of-thought reasoning |
| Multilingual | `qwen2.5:0.5b` | `qwen2.5:1.5b` | 100+ language support |
| Speed-critical routing | `smollm2:135m` | `gemma4:e2b` | Fastest inference at each tier |

---

## Hardware → Model Decision Matrix

### Potato Tier (≤4GB RAM, CPU-only)

These profiles use aggressive memory management. See Optimization Playbook for required Ollama env vars.

| Hardware Profile | Primary | Secondary | Cloud Overflow | Agent Level |
|---|---|---|---|---|
| **CPU-only, ≤2GB RAM** | `gemma3:270m` | `smollm2:135m` | Strongly recommended | L1 |
| **CPU-only, 2–4GB RAM** | `qwen3:0.6b` | `functiongemma:270m` | Strongly recommended | L1 |
| **CPU-only, 4GB RAM** | `qwen3:1.7b` | `functiongemma:270m` | Recommended | L1 |

**Potato tier rules:**
- `OLLAMA_KEEP_ALIVE=0` (unload model immediately after response)
- `OLLAMA_NUM_PARALLEL=1` (default, never increase)
- `OLLAMA_MAX_LOADED_MODELS=1` (only one model in memory at a time)
- Context: 2048 tokens max (reduces KV cache memory by 75% vs 8192)
- Cloud overflow is **strongly recommended** — local models at this tier handle simple tasks; complex reasoning should route to cloud
- Consider llamafile as alternative runtime if Ollama install is problematic

### Low Tier (8GB RAM, CPU-only or weak GPU)

| Hardware Profile | Comfortable (Ollama) | Stretch (llama-server) | Cloud Overflow | Agent Level |
|---|---|---|---|---|
| **CPU-only, 8GB RAM** | `qwen3:1.7b` + `functiongemma:270m` | `llama3.2:3b` (~3-5 tok/s) | Recommended | L1 |
| **CPU-only, 8GB RAM (code focus)** | `qwen2.5-coder:1.5b` + `functiongemma:270m` | `phi4-mini` (~2-3 tok/s) | Recommended | L1 |
| **NVIDIA 4-6GB VRAM, 8GB RAM** | `gemma4:e4b` + `functiongemma:270m` | `llama3.2:3b` (partial) | Optional | L1 |

**Low tier rules:**
- `OLLAMA_KEEP_ALIVE=60` (1 minute — frees RAM faster than default 5m)
- `OLLAMA_NUM_PARALLEL=1`
- `OLLAMA_MAX_LOADED_MODELS=1`
- Context: 4096 tokens (sufficient for most agent tool-call patterns)

### Standard Tier (16GB+ RAM) — Updated with multi-provider secondaries

| Hardware Profile | Comfortable (Ollama) | Stretch (llama-server) | Reach (llama-server + warnings) | Agent Level |
|---|---|---|---|---|
| **CPU-only, 16GB+ RAM** | `phi4-mini` + `qwen3:1.7b` | `gemma3:12b` (~3-5 tok/s) | — | L1 |
| **AMD APU, 16GB unified** | `gemma4:e4b` + `qwen3:1.7b` | `gemma3:12b` (~5-8 tok/s) | — | L1 |
| **AMD APU, 32GB+ unified** | `gemma3:12b` + `gemma4:e4b` | — | — | L1/L2 |
| **Apple M, 8GB** | `qwen3:1.7b` + `functiongemma:270m` | `gemma4:e4b` (~8-12 tok/s) | — | L1 |
| **Apple M, 16GB** | `gemma4:e4b` + `qwen3:1.7b` | `gemma3:12b` (~12 tok/s) | — | L1/L2 |
| **Apple M, 24GB** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE (~10 tok/s) | — | L1/L2 |
| **Apple M, 32GB+** | `gemma4:27b` MoE + `gemma3:12b` | `gemma4:31b` Dense | — | L2 |
| **Apple M, 48GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA 4-6GB VRAM** | `gemma4:e4b` + `functiongemma:270m` | — | — | L1 |
| **NVIDIA 6-8GB, 16GB RAM** | `gemma4:e4b` + `qwen3:1.7b` | `gemma3:12b` (partial, ~8 tok/s) | — | L1 |
| **NVIDIA 6-8GB, 32GB+ RAM** | `gemma4:e4b` + `qwen3:1.7b` | `gemma3:12b` (partial, ~10 tok/s) | `gemma4:27b` MoE `--cpu-moe` (~10-14 tok/s) | L1/L2 |
| **NVIDIA 8-12GB, 16GB RAM** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE (tight RAM) | — | L1/L2 |
| **NVIDIA 8-12GB, 32GB+ RAM** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE `--cpu-moe` (~12-15 tok/s) | `gemma4:31b` Dense (partial, slow) | L2 |
| **NVIDIA 12-16GB, 32GB+ RAM** | `gemma4:27b` MoE + `gemma3:12b` | `gemma4:31b` Dense (partial) | — | L2 |
| **NVIDIA 16-24GB** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA 24GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA Jetson 8GB** | `gemma4:e4b` + `functiongemma:270m` | — | — | L1 |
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

## Cloud Overflow Providers

Cloud overflow extends weak local hardware with remote API access. LiteLLM handles all providers transparently. Every provider supports **both free and paid tiers** — the skill auto-configures rate limiters based on which tier the user has.

### Provider Comparison

| Provider | Free Tier Limits | Paid Tier | Models (Free) | LiteLLM Prefix | Best For |
|---|---|---|---|---|---|
| **Gemini** | ~10 RPM, ~500 RPD (verify at ai.google.dev) | Pay-per-token, higher limits | Gemini 2.5 Flash | `gemini/gemini-2.5-flash` | Complex reasoning, manager decisions |
| **Groq** | 30 RPM, token limits vary | Pay-per-token, much higher RPM | Llama 3, Gemma, Mixtral | `groq/llama-3.3-70b-versatile` | **Fastest inference** — LPU architecture |
| **OpenAI (ChatGPT)** | $5 free credits (new accounts), 3 RPM, 200 RPD | Pay-per-token, tiered limits | GPT-4o-mini | `openai/gpt-4o-mini` | Strongest general reasoning, best tool calling |
| **Together.ai** | Free credits on signup (~$5) | Pay-per-token | 100+ open models | `together_ai/meta-llama/Llama-3-70b-chat-hf` | Bulk processing, model variety |
| **OpenRouter** | Some free models available | Pay-per-token, any model | 150+ models (some free) | `openrouter/meta-llama/llama-3-8b-instruct:free` | Widest model selection, last-resort fallback |
| **Cerebras** | Free tier with per-request limits | Pay-per-token | Llama models | `cerebras/llama3.1-70b` | Fast inference (wafer-scale) |

### Free vs Paid Tier Behavior

The agent-config.json stores per-provider configuration. Each provider entry has a `tier` field (`free` or `paid`) that controls behavior:

```json
{
  "cloud_providers": {
    "gemini": {
      "api_key": "...",
      "tier": "free",
      "model": "gemini/gemini-2.5-flash",
      "rpm_limit": 10,
      "rpd_limit": 500
    },
    "groq": {
      "api_key": "...",
      "tier": "free",
      "model": "groq/llama-3.3-70b-versatile",
      "rpm_limit": 30,
      "rpd_limit": 14400
    },
    "openai": {
      "api_key": "...",
      "tier": "paid",
      "model": "openai/gpt-4o-mini",
      "rpm_limit": 500,
      "rpd_limit": 0
    }
  }
}
```

**When `tier: "free"`:**
- Client-side rate limiters enforce configurable limits (RPM, RPD, TPM)
- Agent avoids high-frequency loops that would exhaust daily quotas
- Rate limit values default to known free-tier defaults but are always configurable by the user

**When `tier: "paid"`:**
- Rate limiters use much higher defaults (or `0` for unlimited)
- Provider becomes viable for high-frequency agent loops and bulk processing
- Model selection expands — user can override the default model to any model the provider offers (e.g., `openai/gpt-4o`, `openai/o4-mini`, `gemini/gemini-2.5-pro`, `groq/llama-3.1-405b`)
- Provider priority in fallback chain increases

**Detection:** During DETECT step, if the user provides an API key, ask: "Is this a free-tier or paid account?" Default to `free` if unsure. The user can change this in agent-config.json at any time.

### Cloud Overflow Rules

- **Always optional.** Zero friction if no API keys provided.
- **Potato tier:** Cloud overflow is **strongly recommended** — present it as "Your hardware handles quick tasks locally; complex reasoning routes to [provider] for free."
- **Low tier:** Cloud overflow is recommended for complex reasoning and multi-step planning.
- **Standard tier and above:** Cloud overflow is nice-to-have for comparison testing or when local models are busy.
- **Default fallback chain (free tier):** Local primary → Local secondary → Groq (fastest) → Gemini (smartest free) → OpenAI → Together/OpenRouter.
- **Default fallback chain (paid tier):** Local primary → Local secondary → Paid provider with best model (user-configured priority).
- **Any provider can be added.** LiteLLM supports 100+ providers. If a user has a paid account on any LiteLLM-supported provider (Anthropic, Azure, Mistral, Cohere, Fireworks, Replicate, etc.), they can add it to `cloud_providers` in agent-config.json with `tier: "paid"` and the appropriate LiteLLM model prefix. The agent script's LiteLLM Router handles it transparently.
- **API key storage:** Keys stored in `agent-config.json` under `cloud_providers.{provider_name}.api_key`. All optional.

---

## Alternative Runtimes

When Ollama can't be installed (corporate lockdown, no admin rights, minimal disk space), these alternatives work:

### llamafile — Zero-Install Single Executable

- **What:** Single .exe file containing both inference engine and model. Download, double-click, done.
- **When to use:** No admin rights, corporate lockdown, USB-stick deployment, Windows without WSL.
- **API:** Full OpenAI-compatible API at `http://localhost:8080/v1/`.
- **Models:** Any GGUF model can be bundled. Pre-built llamafiles available for popular models.
- **Setup:** Download llamafile binary + GGUF model file → run `./llamafile -m model.gguf --server --port 8080`.
- **Agent integration:** Same as Ollama — point LiteLLM at `http://localhost:8080/v1/` instead of Ollama URL.
- **Detection:** If Ollama install fails, offer llamafile as fallback. Generate download URLs for recommended model size.

### llama-server (standalone)

- **What:** llama.cpp's built-in server, already used for stretch/reach models.
- **When to use:** Already have llama.cpp installed, need fine-grained control, or Ollama is unavailable.
- **API:** OpenAI-compatible at configured port.
- **Advantage:** More control over quantization, context, threading than Ollama. Supports speculative decoding.
- **Low-spec flags:** See Optimization Playbook for CPU-specific tuning.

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
- **Secondary:** Lighter model for quick tool calls, fallback if primary chokes. **Task-specific selection** — see table above.
- **Stretch:** Larger model via optimized llama-server (offered, never forced)
- **Reach:** Largest possible model with significant optimization and performance caveats (offered with honest warnings)
- **Cloud overflow:** Free or paid cloud APIs when available (always optional). Configurable fallback chain with per-provider tier settings.

## Model Version Pinning

Tags like `gemma3:12b` are mutable — Ollama can update them at any time. After pulling, capture the exact model digest and record it in the state file's `model_digests` field. Users can pin to specific quantization versions (e.g., `gemma4:27b-q4_K_M`) for full reproducibility.

## Quantization Guidance for Low-Spec

Dense small models (≤3B) are more tolerant of aggressive quantization than MoE models. On potato/low tier hardware, consider pulling lighter quants:

| Quant | Use Case | Quality Impact on ≤3B Dense |
|---|---|---|
| Q4_K_M | Default — good quality/size balance | Minimal loss, recommended default |
| Q3_K_M | Tight RAM — need to fit in ≤4GB | ~5-10% quality loss, acceptable for tool routing |
| Q2_K | Extreme — need absolute minimum size | ~15-20% quality loss, usable for simple tasks only |
| Q8_0 | Quality priority — have enough RAM | Near-lossless, ~2x default size |

**MoE models (Gemma 4 E2B/E4B/27B):** Do NOT go below Q4_K_M. MoE routing decisions degrade severely under aggressive quantization. See Optimization Playbook.
