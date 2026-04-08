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
  "hardware_tier": "[potato | low | standard | high]",
  "primary_model": "ollama_chat/[PRIMARY]",
  "secondary_model": "ollama_chat/[SECONDARY]",
  "secondary_task_type": "[general | code | tools | reasoning | multilingual | speed]",
  "stretch_model": null,
  "ollama_url": "http://localhost:11434",
  "llama_server_url": null,
  "llamafile_url": null,
  "context_size": 8192,
  "ollama_env_vars": {
    "OLLAMA_KEEP_ALIVE": "300",
    "OLLAMA_NUM_PARALLEL": "1",
    "OLLAMA_MAX_LOADED_MODELS": "1",
    "OLLAMA_KV_CACHE_TYPE": "f16"
  },
  "cloud_providers": {
    "groq": {
      "api_key": null,
      "tier": "free",
      "model": "groq/llama-3.3-70b-versatile",
      "rpm_limit": 30,
      "rpd_limit": 14400,
      "verified": false
    }
  },
  "recommended_cloud_provider": null,
  "openwebui_url": "http://localhost:[PORT]",
  "agent_folder": "[USER_PROJECT_PATH]",
  "memory_hub_file": "_Memory_Agent_Hub.md",
  "archive_file": "_Memory_Agent_Archive.md",
  "progress_file": "_Progress_Agent_ActiveTask.md",
  "tools_dir": "tools",
  "sources_dir": "sources",
  "archive_threshold_chars": 12000,
  "physical_cpu_cores": "[FROM_DETECT]",
  "searxng_url": "auto",
  "perplexica_url": "auto"
}
```

**Key changes from v1.1:**
- `hardware_tier` — drives optimization behavior throughout the agent
- `context_size` — replaces old `context_limit`, set by detect step based on available RAM (potato: 2048, low: 4096, standard: 8192, high: 32768+)
- `ollama_env_vars` — env vars applied during install; stored here for reference and cheatsheet
- `cloud_providers` — replaces flat `gemini_*` fields. Each provider has its own config block. The skill auto-selects **one recommended provider** (stored in `recommended_cloud_provider`) based on the user's hardware tier and use case. Other providers are optional fallbacks — the user never has to think about routing.
- `recommended_cloud_provider` — the single provider the agent uses by default for cloud overflow. Set by detect step: Groq for speed-sensitive use (fastest inference), Gemini for reasoning-heavy use (smartest free model), OpenAI for tool-calling use (best function calling). `null` if no cloud configured.
- `llamafile_url` — set if llamafile is the runtime instead of Ollama

All values pulled from state files. Nothing hardcoded.

**Smart default provider selection logic (detect step decides, scaffold stores):**

| Hardware Tier | Primary Use | Recommended Provider | Why |
|---|---|---|---|
| Potato | Any | Groq (if key) → Gemini (if key) | Speed matters most when local is slow |
| Low | Code | OpenAI (`gpt-4o-mini`) | Best tool calling + code |
| Low | General | Groq (`llama-3.3-70b`) | Fastest free inference |
| Standard+ | Reasoning | Gemini (`gemini-2.5-flash`) | Smartest free model |
| Standard+ | General | Groq → Gemini | Speed first, quality second |
| Any | Paid tier available | User's paid provider | Paid always beats free |

### 2. Starter Tools (`tools/` directory)

Generate all 10 tools from the agent-scaffolds reference. Each tool:
- Auto-detects its dependencies
- Gracefully skips if unavailable (returns actionable install message)
- Works in both SmolAgents and CrewAI formats

Tools: `web_search`, `read_file`, `write_file`, `run_python`, `shell_command`, `fetch_url`, `search_documents`, `memory_read`, `memory_write`, `ask_cloud`

The `ask_cloud` tool replaces the old `ask_gemini`. It routes to whichever provider is set as `recommended_cloud_provider` in config. Falls back through the full `cloud_providers` chain if the primary is unavailable. Returns a clear "no cloud configured" message if no providers are set up — never errors.

### 3. Agent Script

**Level 1 → `agent.py`:** SmolAgents with multi-model routing, memory persistence, session recovery, health monitoring. Use `LiteLLMModel` for simplified setup; document that `LiteLLMRouterModel` is available in agent-scaffolds.md for full multi-model routing. The fallback chain is: primary (local) → secondary (local) → recommended cloud provider → remaining cloud providers in order.

**Level 2 → `crew.py`:** CrewAI with manager-on-cloud/workers-on-local (if cloud provider available), all three memory types, role-based agents (Researcher, Analyst, Writer), task dependency management. Manager model uses `recommended_cloud_provider` if configured; falls back to local primary if no cloud.

**Potato tier adaptations (both levels):**
- System prompt includes explicit instruction: "Be concise. Limit responses to 200 tokens unless asked for more."
- `max_tokens` parameter set to match `context_size` from config
- Tool outputs are truncated to fit context window (summarize if >1000 chars)
- Memory hub auto-archives at lower threshold (6000 chars instead of 12000)
- Agent script prints estimated tok/s on startup so user knows what to expect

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
- **Cloud provider setup** — how to add/change cloud providers (Groq, Gemini, OpenAI, Together, OpenRouter, Cerebras, or any LiteLLM-supported provider). Includes: getting free API keys, switching between free/paid tiers, changing the recommended provider.
- VRAM troubleshooting (if llama-server deployed)
- **Model version pinning** — how to pin to specific quantization versions
- **Cleanup/uninstall** — how to stop services, remove models, reclaim disk space
- **Potato/low tier tips** — Ollama env var tuning, context size adjustment, when to route to cloud vs local, llamafile as alternative runtime
- **llamafile usage** (if deployed) — how to swap models, update, run as service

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
    "tools/ask_cloud.py",
    "...",
    "_Memory_Agent_Hub.md",
    "CHEATSHEET.md"
  ],
  "level": 1,
  "hardware_tier": "low",
  "stretch_deployed": false,
  "llamafile_deployed": false,
  "cloud_providers_in_config": ["groq"],
  "recommended_cloud_provider": "groq",
  "context_size": 4096,
  "agent_folder": "[path]"
}
```

## References Needed

- `quick-agent-deployer/references/agent-scaffolds.md` — **Always load.** Contains all script templates and tool implementations.
- `quick-agent-deployer/references/optimization-playbook.md` — Load **only if** stretch/reach models are in play.

All paths are relative to `.claude/skills/`.
