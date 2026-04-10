# Quick Agent Deployer v2 — Installation Guide

## Overview

QAD v2 is a multi-file skill. The coordinator (`SKILL.md`) routes between 6 phases, each with its own reference file loaded on-demand.

## Directory Structure

```
quick-agent-deployer/
  SKILL.md                     ← Coordinator — always loaded
  INSTALL.md                   ← This file
  references/
    phase-discover.md          ← Phase 0: Environment scan + mode selection
    phase-detect.md            ← Phase 1: Hardware profiling + model selection
    phase-install.md           ← Phase 2: Install runtimes, models, services
    phase-scaffold.md          ← Phase 3: Generate agent scripts + configs
    phase-verify.md            ← Phase 4: Health checks + contamination audit
    phase-connect.md           ← Phase 5: Orchestrator hookup + extensions
    standalone-ops.md          ← Model swap + mode swap (any time)
    hardware-profiles.md       ← VRAM tiers → model decision matrix
    optimization-playbook.md   ← KV cache types, llama-server flags, quality gates
    agent-scaffolds.md         ← Code templates: CrewAI ≥1.14, SmolAgents, LangGraph
    environment-signatures.md  ← Known agent fingerprints for DISCOVER
```

## Installation via Plugin

Place the entire `quick-agent-deployer/` directory under `.claude/skills/` in your workspace folder. Claude will automatically load the coordinator skill.

## Key Changes from v1

### New in v2
- **Phase 0 (DISCOVER):** Mandatory environment scan before any installation. Detects existing agents (Zora, CrewAI, etc.) and AI services.
- **Guest Mode:** If existing agents detected, strict isolation — own directory, own ports, shared services read-only.
- **Crash-resumable state:** Append-only event logs in every state file. Sessions can resume after interruption.
- **Tiered model routing:** Executor (always loaded) → Reasoner (on-demand via llama-swap) → Cloud Fallback.
- **KV cache quantization:** q8_0 default (~2x context), q4_0 standard option (~4x), tq3_0 experimental with mandatory quality gate.
- **Framework-aware scaffolds:** CrewAI version detected at install → matching @tool template. Zero rewrite cycles.
- **Connected mode:** Optional orchestrator hookup — generates OpenAI-compatible API + connection config for host orchestrator.
- **Persistent registries:** `~/qad-agents/.registry.toml` + `~/qad-agents/.ports.json` for cross-session agent discovery.
- **Standalone operations:** Model swap + mode swap available at any time, non-destructive with rollback.
- **Long-operation strategy:** Background launch + polling (no user manual execution unless all else fails).
- **Windows/WSL path safety:** Script-file pattern for space-containing paths (Google Drive, OneDrive).
- **systemd --user services:** No root required. All services scoped to user.

### Removed in v2
- Separate `qad-detect`, `qad-install`, `qad-scaffold`, `qad-verify`, `qad-extend` sub-skill directories. Replaced by `references/phase-*.md` files loaded by the coordinator.
- `references/steps/` directory. Replaced by flat `references/phase-*.md` structure.

## Hardware Requirements (Minimum)

- 8GB RAM (16GB+ recommended for Level 2)
- Any OS: Linux, macOS, Windows (WSL2 recommended for GPU on Windows)
- Optional: NVIDIA GPU (6GB+ VRAM for meaningful GPU offload), AMD GPU (ROCm 5.7+), Apple Silicon

## Supported Frameworks

| Framework | Version | Notes |
|---|---|---|
| SmolAgents | Any | Level 1 default |
| CrewAI | ≥1.14 | Level 2, requires @tool BaseTool format |
| LangGraph | Any | Level 2 alternative, ToolNode format |

## Agent Registries

QAD v2 maintains two persistent files in `~/qad-agents/`:

- `.registry.toml` — All deployed QAD agents with paths, ports, status, and model assignments
- `.ports.json` — Port → agent-name mapping to prevent conflicts

These files persist across sessions and are read first during Phase 0 as a fast-path to re-discover deployed agents without filesystem scanning.
