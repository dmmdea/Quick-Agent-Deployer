---
name: qad-scaffold
description: "Step 3 of Quick Agent Deployer: generate agent scripts, tools, configs, memory hub, and cheat sheet."
---

# QAD Step 3: SCAFFOLD

## What This Step Does

Generates the complete agent — scripts, configuration, tools, memory hub, launch scripts, cheat sheet, and upgrade path. Everything produced is ready-to-run, tailored to the user's hardware, models, and level.

## Pre-Conditions

- `state/detect-report.json` exists with `status: success`
- `state/install-report.json` exists with `status: success`
- Validate: confirm models are actually pulled (check `ollama list` against install report)
- If either report is missing or failed → route back to the failed step

## Instructions

**Read `quick-agent-deployer/references/agent-scaffolds.md`** (relative to `.claude/skills/`) for complete script templates, tool implementations, and code patterns. This reference contains the full implementation code you will adapt.

If stretch/reach models are in play, also **read `quick-agent-deployer/references/optimization-playbook.md`** for llama-server flag values.

### 1. Configuration File (`agent-config.json`)

Generate with all settings from detect + install reports:

```json
{
  "agent_name": "Local Agent",
  "level": 1,
  "primary_model": "ollama_chat/[PRIMARY]",
  "secondary_model": "ollama_chat/[SECONDARY]",
  "stretch_model": null,
  "ollama_url": "http://localhost:11434",
  "llama_server_url": null,
  "gemini_api_key": null,
  "gemini_model": "gemini/gemini-2.5-flash",
  "gemini_rpm_limit": 10,
  "gemini_rpd_limit": 500,
  "gemini_tpm_limit": 250000,
  "openwebui_url": "http://localhost:[PORT]",
  "agent_folder": "[USER_PROJECT_PATH]",
  "memory_hub_file": "_Memory_Agent_Hub.md",
  "archive_file": "_Memory_Agent_Archive.md",
  "progress_file": "_Progress_Agent_ActiveTask.md",
  "tools_dir": "tools",
  "sources_dir": "sources",
  "context_limit": 8192,
  "archive_threshold_chars": 12000,
  "physical_cpu_cores": "[FROM_DETECT]",
  "searxng_url": "auto",
  "perplexica_url": "auto"
}
```

All values pulled from state files. Nothing hardcoded.

### 2. Starter Tools (`tools/` directory)

Generate all 10 tools from the agent-scaffolds reference. Each tool:
- Auto-detects its dependencies
- Gracefully skips if unavailable (returns actionable install message)
- Works in both SmolAgents and CrewAI formats

Tools: `web_search`, `read_file`, `write_file`, `run_python`, `shell_command`, `fetch_url`, `search_documents`, `memory_read`, `memory_write`, `ask_gemini`

### 3. Agent Script

**Level 1 → `agent.py`:** SmolAgents with multi-model routing, memory persistence, session recovery, health monitoring. Use `LiteLLMModel` for simplified setup; document that `LiteLLMRouterModel` is available in agent-scaffolds.md for full multi-model routing.

**Level 2 → `crew.py`:** CrewAI with manager-on-cloud/workers-on-local (if Gemini available), all three memory types, role-based agents (Researcher, Analyst, Writer), task dependency management.

### 4. llama-server Launch Script (Stretch/Reach only)

Generate `launch-stretch-model.sh` with optimized flags from `quick-agent-deployer/references/optimization-playbook.md`:
- Every flag value calculated from hardware probe results
- VRAM budget computed, context size set to safe maximum
- `--cpu-moe` for MoE models, `--flash-attn`, `--cache-type-k q8_0`, `--cache-type-v q8_0`
- `-np 1` for <16GB VRAM
- `GGML_CUDA_DISABLE_GRAPHS=1` for split-device

**Windows native fallback:** If user is on Windows without WSL2, generate a `.bat` file equivalent with PowerShell commands.

### 5. Persistent Service File (Stretch/Reach only)

- Linux/WSL2: systemd unit file
- macOS: launchd plist
- Windows: Task Scheduler bat + scheduled task

### 6. Memory Hub (`_Memory_Agent_Hub.md`)

Generate starter file with identity section pre-filled from state data.

### 7. Upgrade Script (`upgrade-to-l2.py`, Level 1 only)

Migration script: reads config, preserves tools + memory, generates crew.py, updates level.

### 8. Cheat Sheet (`CHEATSHEET.md`)

Single file covering:
- How to add custom tools (templates for both formats)
- How to switch models + update config
- How to create agent presets in OpenWebUI
- Troubleshooting commands
- How to upgrade L1→L2
- How to add research infrastructure (SearXNG, RAG, Perplexica)
- How to configure Gemini 2.5 Flash
- VRAM troubleshooting (if llama-server deployed)
- **Model version pinning** — how to pin to specific quantization versions
- **Cleanup/uninstall** — how to stop services, remove models, reclaim disk space

## Output

Write results to: `[agent-folder]/state/scaffold-complete.json`

```json
{
  "timestamp": "ISO8601",
  "status": "success | partial | failed",
  "files_generated": [
    "agent-config.json",
    "agent.py",
    "tools/web_search.py",
    "tools/read_file.py",
    "...",
    "_Memory_Agent_Hub.md",
    "CHEATSHEET.md"
  ],
  "level": 1,
  "stretch_deployed": false,
  "agent_folder": "[path]"
}
```

## References Needed

- `quick-agent-deployer/references/agent-scaffolds.md` — **Always load.** Contains all script templates and tool implementations.
- `quick-agent-deployer/references/optimization-playbook.md` — Load **only if** stretch/reach models are in play.

All paths are relative to `.claude/skills/`.
