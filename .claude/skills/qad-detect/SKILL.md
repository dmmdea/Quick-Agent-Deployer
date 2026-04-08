---
name: qad-detect
description: "Step 1 of Quick Agent Deployer: hardware profiling, user profiling, and model selection."
---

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

Walk the hardware profiles reference top-to-bottom. First match wins. Every profile gets:
- **Primary:** default for all agent tasks
- **Secondary:** lighter model for quick tool calls, fallback
- **Stretch:** larger model via optimized llama-server (offered, never forced)
- **Reach:** largest possible with caveats (offered with honest warnings)
- **Gemini 2.5 Flash:** cloud overflow when API key available (always optional)

**If stretch/reach models are in play, read:** `quick-agent-deployer/references/hardware-profiles.md` (relative to `.claude/skills/`) for the full decision matrix.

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

🤖 RECOMMENDED CONFIGURATION
   Level: [1 SmolAgents / 2 CrewAI] — [one-line reason]
   Primary model: [model] via [Ollama / llama-server] — [speed estimate]
   Secondary model: [model] via [Ollama] — [speed estimate]
   [Stretch model: [model] via llama-server — [speed estimate] ⚠️ requires optimization]
   [Reach model: [model] via llama-server — [speed estimate] ⚠️ experimental]
   Gemini 2.5 Flash: [available if API key provided / skip]

   This look right? Say 'go' to start, or correct anything.
```

## Output

Write results to: `[agent-folder]/state/detect-report.json`

The state file must include:
- All hardware detection results
- `memory_unified: true/false` field (for Apple Silicon, AMD APU, Jetson)
- `hardware_profile` string matching a row in the hardware matrix
- All recommended models (primary, secondary, stretch, reach)
- `model_digests` object (populated after models are pulled in INSTALL step)
- `user_technical_level` and `level_signals`
- `recommended_level` (1 or 2)
- `port_conflicts` array
- `status` field: `success`, `partial`, or `failed`
- `timestamp` in ISO 8601 format

Present the hardware report to the user and wait for confirmation before proceeding.

## References Needed

If stretch/reach models are in play, read:
`quick-agent-deployer/references/hardware-profiles.md` (relative to `.claude/skills/`) for the decision matrix.
