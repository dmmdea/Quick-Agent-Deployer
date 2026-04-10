# Phase 1: DETECT

## Purpose

Hardware profiling, user profiling, and model selection. Informed by Phase 0's software inventory — skip re-detecting what DISCOVER already found.

## Pre-Conditions

- `state/discover-report.json` exists with `status: success`
- Read discover-report to know: mode, reusable models, pre-installed software, WSL state

## Instructions

### 1a. Hardware Probe

Generate and execute a hardware probe script. Zero user interaction unless all automatic methods fail.

**Detect:**

| Category | Details |
|---|---|
| System | OS, version, architecture |
| CPU | Model, physical core count (not hyperthreads), clock speed, VNNI support |
| RAM | Total, available |
| GPU | Model, total VRAM, used VRAM (check actual free, not just total), CUDA/ROCm version, driver, compute capability |
| Disk | Available space (model downloads need room) |
| Thermal | Boost clock capability (affects sustained throughput) |
| Resizable BAR | Supported? (40%+ PCI-e I/O improvement if yes) |

**GPU detection cascade** (try in order until one works):

| Method | Context |
|---|---|
| `nvidia-smi` (WSL) | Most reliable on Windows+WSL2 |
| `nvidia-smi` (native) | Direct Linux or native Windows with full PATH |
| `nvidia-smi` (full path) | `"C:\Windows\System32\nvidia-smi.exe"` or `/usr/lib/wsl/lib/nvidia-smi` |
| WMIC query | Windows fallback: `wmic path win32_VideoController` |
| `rocm-smi` | AMD discrete GPUs (ROCm 5.7+ required for Ollama) |
| CPU model string parse | AMD APU unified memory detection (Ryzen AI/7000G/8000G series) |
| `sysctl hw.memsize` + chip ID | Apple Silicon (M1-M4 + variants) |
| Manual fallback | Ask user to describe hardware in plain language |

**Unified memory detection:** Apple Silicon, AMD APU (7000G/8000G/RDNA3 iGPU), NVIDIA Jetson, Grace Hopper → set `memory_unified: true`. Treat system RAM as shared inference pool.

**Current VRAM usage matters.** Don't report total VRAM — check what's actually free. An 8GB card with 2GB used is a 6GB card for inference.

**Pre-existing infrastructure (from discover-report):**
- Models already pulled → skip re-downloading
- Services already running → note as reusable in report
- Port conflicts → record in `port_conflicts` array

### 1b. User Profiling (Inferred, Never Asked)

Infer technical level from conversation language:

| Signal | Level |
|---|---|
| Uses framework names, CLI commands, Docker flags | Technical |
| Describes goals in general terms | Non-technical |
| Mix of both | Semi-technical |

**Hand-holding is never removed.** Technical detection ADDS options (CLI alternatives, raw config access, rationale). It never removes care or steps.

### 1c. Agent Complexity Decision

| Signal | Points toward Level 2 (multi-agent) |
|---|---|
| Mentions multiple roles or personas | Strong |
| Describes workflow with handoffs ("research then summarize then write") | Strong |
| Mentions "agents" (plural) | Medium |
| Describes a pipeline or DAG | Strong |

| Signal | Points toward Level 1 (single agent) |
|---|---|
| Describes a single task | Strong |
| Mentions "quick test" or "experiment" | Strong |
| First time with local AI | Medium |

**Decision logic:**
1. Hardware gates first — if ≤4B model is the ceiling, Level 1 regardless
2. If 12B+ capable, check user signals
3. If ambiguous + 12B+ hardware: default Level 1, mention Level 2 is available
4. Never auto-select Level 2 without at least one Strong signal

### 1d. Model Selection — Tiered Routing

v2 uses tiered model routing (replaces flat primary/secondary/stretch hierarchy):

| Role | Purpose | Selection Criteria |
|---|---|---|
| **Executor** | Handles most tasks. Fast, always-loaded. | Fastest model that fits comfortably in VRAM with room for KV cache |
| **Reasoner** | Complex reasoning, planning, code generation. Loaded on-demand via llama-swap. | Largest model that fits with quantized KV cache (q8_0 default) |
| **Cloud Fallback** | Tasks beyond local capability. Optional. | Gemini 2.5 Flash (free tier) or user's preferred cloud API |

**Read `references/hardware-profiles.md`** for the full VRAM tier → model decision matrix.

**KV cache quantization for context expansion:**

| Cache Type | Context Expansion | Quality Impact | Status |
|---|---|---|---|
| `f16` (default) | Baseline | None | Stable |
| `q8_0` | ~2x context | Negligible | **Stable — recommended default** |
| `q4_0` | ~4x context | Modest, task-dependent | Stable, standard option |
| `tq3_0` | ~4.9x context | Significant (+7.6% perplexity, throughput -37% at long context) | **Experimental — forks only** |

Default is q8_0. Offer q4_0 as a standard upgrade with a quick sanity check. tq3_0 requires opt-in + mandatory quality gate (see Phase 2).

**Intent-based routing:**
```
Task arrives → classify intent:
  - Quick tool call, short response → Executor (always loaded, instant)
  - Complex reasoning, planning, code → Reasoner (load on-demand via llama-swap)
  - Beyond local capability, needs web → Cloud Fallback (optional)
```

### 1e. Present Hardware Report

```
🖥️ HARDWARE DETECTED
   OS: [detected] | CPU: [model] ([N] cores) | RAM: [total]GB ([free]GB free)
   GPU: [model] ([VRAM]GB, [used]GB in use, [free]GB available)
   CUDA: [version] | Docker: [yes/no] | Resizable BAR: [yes/no]

🤖 DEPLOYMENT PLAN
   Mode: [PRIMARY / GUEST alongside {detected agents}]
   Level: [1 Single-Agent / 2 Multi-Agent] — [reason]

   Model Routing:
     Executor: [model] via Ollama — [speed estimate] tok/s (always loaded)
     Reasoner: [model] via llama-swap — [speed estimate] tok/s (on-demand, q8_0 KV cache)
     Cloud:    Gemini 2.5 Flash (optional) — free tier limits configurable

   Reusing from existing infrastructure:
     • [models already pulled]
     • [services already running]

   This look right? Say 'go' to proceed.
```

## Output

Write to: `[agent-folder]/state/detect-report.json`

Include: all hardware detection results, `memory_unified`, `hardware_profile`, model selections (executor/reasoner/cloud), `user_technical_level`, `recommended_level`, `port_conflicts`, reusable_models from discover-report, `status`, `timestamp`, `events` array.

## References Needed

Read `references/hardware-profiles.md` for the VRAM tier → model decision matrix.
