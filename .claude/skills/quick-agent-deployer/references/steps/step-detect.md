# QAD Step 1: DETECT

## What This Step Does

Automatically profiles the user's hardware, infers their technical level and agent complexity needs, selects optimal models from the hardware decision matrix, and presents a structured report for confirmation.

## Pre-Conditions

- Tool availability confirmed (Desktop Commander > Windows MCP > Bash > Manual)
- No prior state files required (this is always the first step)
- Agent folder path confirmed with user

## Instructions

### 1. Hardware Probe (Automatic)

Generate and execute a hardware probe script. Zero user interaction unless all automatic methods fail.

**Primary method:** Execute probe via Desktop Commander `start_process` or Windows MCP `PowerShell`.

**Probe script detects:**

**Tier 1 — System basics:**
- OS, version, architecture (x86_64 / ARM / Apple Silicon chip ID)
- Total RAM, available RAM
- CPU model, core count (physical only — not hyperthreads), clock speed
- Available disk space (model downloads need room)

**Tier 2 — GPU detection:**

| GPU Type | Detection Method | Special Handling |
|---|---|---|
| NVIDIA discrete | `nvidia-smi` → model, total VRAM, used VRAM, CUDA version, driver, compute capability | Multi-GPU: pick strongest by VRAM, note count |
| AMD discrete | `rocm-smi` → model, VRAM, ROCm version | ROCm 5.7+ required for Ollama |
| AMD APU (unified) | CPU model string → Ryzen AI / 7000G / 8000G, RDNA 3 iGPU | **Unified memory:** treat total system RAM as shared pool. Skill recommends 50% of RAM for inference. Set `memory_unified: true` in state file. |
| Apple Silicon | `sysctl hw.memsize` + chip ID (M1-M4 + variant) | **Unified memory:** all RAM available for inference. Metal always supported. Set `memory_unified: true`. |
| NVIDIA Jetson | `/proc/device-tree/model` or `tegrastats` | **Unified memory:** all system memory available to Ollama. Set `memory_unified: true`. |
| NVIDIA Grace Hopper | Detection via `nvidia-smi` + unified memory flag | 141GB unified; no constraints. Set `memory_unified: true`. |
| Intel Arc | `xpu-smi` or system info | Treat as integrated (too slow for meaningful GPU offload). |

**Tier 3 — Pre-existing infrastructure:**
- Ollama installed? Version? (`ollama --version`)
- Models already pulled? (`ollama list`) → skip re-downloading what's there
- Docker installed? Version? Docker Compose available?
- Python version? pip available?
- Port conflicts: check ALL reserved ports (3000, 3001, 8080, 8888, 11434) — never remap to another reserved port
- Existing OpenWebUI instance? → offer to reuse rather than duplicate
- llama-server or llama.cpp already installed? Version?

**Tier 4 — Performance estimation:**
- Based on all above, estimate tok/s for each candidate model
- Factor: VRAM (full vs. partial offload), RAM (for CPU layers / MoE experts), CPU speed
- Current VRAM usage (not just total — check what's actually free via `nvidia-smi`)

**Manual fallback** (if all tools fail): Ask one question: "What's your computer like? (e.g., 'laptop no GPU' / 'desktop RTX 4070 32GB RAM' / 'Mac M3 Pro 36GB')" and infer from there using the hardware profiles reference.

### 2. User Profiling (Inferred, Never Asked)

**Technical level — infer from conversation language:**
- Uses framework names (CrewAI, LangChain, Ollama, Docker, llama.cpp) → **Technical**
- Describes goals in general terms ("I want an AI that can search the web") → **Non-technical**
- Mix → **Semi-technical**

| Profile | Behavior |
|---|---|
| **Technical** | Full guided walkthrough + bonus: CLI alternatives, raw config access, and rationale for every decision |
| **Non-technical** | Full hand-holding, plain language, no code jargon; step-by-step with expected output for each command |
| **Semi-technical** | Full hand-holding + optional technical depth ("Want to see the raw config?") |

**Hand-holding is never removed for any profile.** Technical detection ADDS options — it never removes care or steps.

**Agent complexity signals:**

| Signal | Points toward Level 2 (CrewAI) |
|---|---|
| Mentions multiple roles or personas | Strong |
| Describes workflow with handoffs ("research then summarize then write") | Strong |
| Mentions "agents" (plural) | Medium |
| Describes a pipeline or DAG | Strong |
| Wants delegation between specialized agents | Strong |

| Signal | Points toward Level 1 (SmolAgents) |
|---|---|
| Describes a single task | Strong |
| Mentions "quick test" or "experiment" or "try out" | Strong |
| First time setting up local AI | Medium |
| Doesn't mention workflows or orchestration | Default |

**Decision logic:**
1. Hardware gates first — if hardware only supports ≤4B model, Level 1 regardless
2. If hardware supports 12B+, check user signals
3. If signals ambiguous AND hardware supports 12B+, default Level 1 with mention: "Your hardware can also run multi-agent workflows with CrewAI. Say 'level 2' if you want that."
4. Never auto-select Level 2 without at least one Strong signal

### 3. Model Selection

**Read:** `quick-agent-deployer/references/hardware-profiles.md` (relative to `.claude/skills/`) for the full model catalog and decision matrix.

Walk the hardware profiles reference top-to-bottom. First match wins. Every profile gets:
- **Primary:** default for all agent tasks — selected from multi-provider catalog (Gemma, Qwen3, Phi-4, Llama 3.2, etc.)
- **Secondary:** lighter model for quick tool calls, fallback — **task-specific selection** based on user intent (see Task-Specific Secondary table in hardware-profiles.md)
- **Stretch:** larger model via optimized llama-server (offered, never forced)
- **Reach:** largest possible with caveats (offered with honest warnings)
- **Cloud overflow:** Multiple free/paid providers (Gemini, Groq, OpenAI, Together, OpenRouter, Cerebras) — always optional

**Task-specific secondary selection (new in v1.2):**

After determining the hardware profile, infer the user's primary use case from conversation:
- Mentions code/programming → code-focused secondary (`qwen2.5-coder:1.5b` or `qwen3:0.6b`)
- Mentions research/analysis → reasoning secondary (`deepseek-r1:1.5b` or `qwen3:0.6b`)
- Mentions tools/automation/agents → tool-call secondary (`functiongemma:270m` or `granite3.1-dense:2b`)
- Mentions multiple languages → multilingual secondary (`qwen2.5:0.5b` or `qwen2.5:1.5b`)
- Unknown/general → safe defaults (`gemma3:270m` or `gemma3:1b`)

### 3b. Cloud Overflow Setup

After model selection, offer cloud overflow configuration. Adapt urgency to hardware tier:

**Potato tier (≤4GB):** Proactively recommend **one specific provider**: "Your hardware handles quick tasks locally. I'd recommend setting up Groq (free, fastest cloud inference) so complex questions route there automatically. Want me to walk you through getting a free API key? Takes about 30 seconds."

**Low tier (8GB):** Recommend one provider based on use case: "For complex tasks, a free cloud API supplements your local models. I'd recommend [Groq for speed / OpenAI for code / Gemini for reasoning]. Want to set it up?"

**Standard+ tier:** Mention briefly: "You can optionally add a cloud API for overflow. Want to configure one?"

**The skill picks the recommended provider — the user just says yes or no.** The selection logic:

| Hardware Tier | User Intent | Auto-Recommend | Why |
|---|---|---|---|
| Potato | Any | Groq | Fastest free — compensates for slow local |
| Low | Code focus | OpenAI (gpt-4o-mini) | Best tool calling + code |
| Low | General | Groq | Fastest free inference |
| Standard+ | Reasoning | Gemini (2.5 Flash) | Smartest free model |
| Standard+ | General | Groq | Speed first |
| Any | Has paid account | Their paid provider | Paid always wins |

**If the user says yes:**
1. Walk them through getting the API key (provider-specific signup URL)
2. Ask: "Is this a free-tier or paid account?" (default to `free`)
3. Store in `cloud_providers` and set as `recommended_cloud_provider`
4. Done. No further choices needed.

**If the user wants additional providers:** Accept any LiteLLM-supported provider. Store with the appropriate model prefix and tier. But the `recommended_cloud_provider` stays as the auto-selected one unless the user explicitly changes it.

**If the user says no or skips:** Move on. Cloud is always optional. Set `recommended_cloud_provider: null`.

### 4. Present Hardware Report

After detection, present a structured report:

```
🖥️ HARDWARE DETECTED
   OS: [detected]
   CPU: [model] ([N] physical cores)
   RAM: [total] GB ([available] GB free)
   GPU: [model] ([VRAM] GB, [used] GB in use)
   Disk: [available] GB free
   Docker: [yes/no] [version]
   Ollama: [yes/no] [version] [models already pulled]
   Hardware tier: [Potato / Low / Standard / High]

🤖 RECOMMENDED CONFIGURATION
   Level: [1 SmolAgents / 2 CrewAI] — [one-line reason]
   Primary model: [model] via [Ollama / llama-server] — [speed estimate]
   Secondary model: [model] via [Ollama] — [speed estimate] ([task-specific: general/code/tools/reasoning])
   [Stretch model: [model] via llama-server — [speed estimate] ⚠️ requires optimization]
   [Reach model: [model] via llama-server — [speed estimate] ⚠️ experimental]

☁️ CLOUD OVERFLOW
   [Provider 1]: [model] ([free/paid] tier) — [RPM limit]
   [Provider 2]: [model] ([free/paid] tier) — [RPM limit]
   [or: "No cloud APIs configured. Recommended for your hardware tier."]

⚙️ OPTIMIZATIONS [potato/low tier only]
   OLLAMA_KEEP_ALIVE: [value]
   Context window: [value] tokens
   [Speculative decoding: available via llama-server]

   This look right? Say 'go' to start, or correct anything.
```

## Output

Write results to: `[agent-folder]/state/detect-report.json`

The state file must include:
- All hardware detection results
- `memory_unified: true/false` field (for Apple Silicon, AMD APU, Jetson)
- `hardware_tier` string: `potato`, `low`, `standard`, or `high`
- `hardware_profile` string matching a row in the hardware matrix
- All recommended models (primary, secondary, stretch, reach)
- `secondary_task_type` string: `general`, `code`, `tools`, `reasoning`, `multilingual`, `speed`
- `cloud_providers` object with per-provider config (api_key, tier, model, rpm_limit, rpd_limit)
- `recommended_cloud_provider` string — the single auto-selected provider for this user's tier/use case, or `null` if none configured
- `ollama_env_vars` object with recommended environment variable settings
- `context_size` recommended context window size
- `model_digests` object (populated after models are pulled in INSTALL step)
- `user_technical_level` and `level_signals`
- `recommended_level` (1 or 2)
- `port_conflicts` array
- `status` field: `success`, `partial`, or `failed`
- `timestamp` in ISO 8601 format

Present the hardware report to the user and wait for confirmation before proceeding.

## References Needed

Always read: `quick-agent-deployer/references/hardware-profiles.md` (relative to `.claude/skills/`) for the model catalog and decision matrix.
