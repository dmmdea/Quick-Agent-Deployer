# Phase 0: DISCOVER

## Purpose

Scan the environment for existing AI infrastructure BEFORE any installation begins. This phase answers: "What's already here?" Its output determines Primary vs Guest mode for all subsequent phases.

**This is the #1 architectural change from v1.** v1 treated every machine as a blank slate and destroyed pre-existing agent installations. v2 discovers first.

## Instructions

### 0a. Agent Detection

Check `~/qad-agents/.registry.toml` first (fast path — lists all previously deployed QAD agents). Then scan for known agents.

**Read `references/environment-signatures.md`** for the full fingerprint database. Summary of known agents:

| Agent | Detection Method |
|---|---|
| Zora | `~/.zora/` dir, port 8070, `zora` or `node` process with zora path |
| CrewAI | `crewai` in pip list, `crew.py` files, CrewAI project structures |
| AutoGen | `autogen` in pip list, `OAI_CONFIG_LIST` files |
| LangGraph | `langgraph` in pip list, LangGraph project structures |
| MemGPT/Letta | `~/.memgpt/` dir, `memgpt` in pip list, port 8283 |
| Open Interpreter | `interpreter` in pip list, `~/.openinterpreter/` |
| SmolAgents | `smolagents` in pip list |
| Previous QAD | `~/qad-agents/` dir, state/ dirs with QAD state files, `.registry.toml` |

Scan locations: `~/`, `~/.local/`, `~/agents/`, `~/projects/`, any user-specified path, and the current working directory.

For each detected agent, record: name, version, root directory, ports used, config file paths, health status.

### 0b. Service Inventory

Map all AI-related services currently running:

| Service | Detection | Record |
|---|---|---|
| Ollama | Port 11434, `ollama` process, `ollama list` | Version, loaded models, GPU/CPU mode, config path |
| llama-swap | Common ports (11435-11440), process name | Port, config YAML path, configured models |
| llama-server | Port 8080, process name | Port, loaded model, launch flags |
| LiteLLM | Port 4000, process name | Port, config path |
| Docker | `docker ps` | Running containers, ports, images |
| OpenWebUI | Port 3000/8080, Docker container | Port, connected backends |
| SearXNG | Port 8888, Docker container | Port |
| ChromaDB | Port 8000, Docker container | Port, collection count |

Scan port range: 3000-3010, 8000-8100, 9100-9200, 11434-11440.

Also read `~/qad-agents/.ports.json` if it exists — maps port → agent-name for all previously deployed QAD agents.

### 0c. Software Inventory

Check what's pre-installed (to skip redundant installs later):

- Python version + pip
- Node.js version + npm
- Docker + Docker Compose versions
- CUDA toolkit version (via `nvcc --version` or `nvidia-smi`)
- Git
- WSL2 state (Windows only): distro, version, GPU passthrough working

### 0d. Path Analysis

- Detect Google Drive / OneDrive paths (spaces in path)
- Identify the Cowork workspace mount path vs. the actual filesystem path
- Set `path_has_spaces: true` flag if applicable
- Determine correct `computer://` link format for file sharing

### 0e. WSL2 Pre-Flight (Windows only)

Run these checks proactively — every one burned time in v1:

| Check | How | Fix if Failed |
|---|---|---|
| IPv6 disabled | `sysctl net.ipv6.conf.all.disable_ipv6` | `sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1` |
| CUDA ldconfig | Check `/etc/ld.so.conf.d/` for CUDA paths | Write `wsl-cuda.conf` → `ldconfig` |
| nvidia-smi accessible | Try `nvidia-smi` in WSL | Check Windows driver, `/usr/lib/wsl/lib/` |
| Docker Desktop running | `docker info` | Prompt user to start manually before proceeding |
| DNS resolution | `nslookup registry.ollama.ai` | Fix `/etc/resolv.conf` or Docker DNS |

### 0f. Deployment Mode Decision

```
IF no_agents_detected AND no_ai_services_running:
    mode = "primary"
    message = "Clean machine detected. Full installation mode."
ELSE:
    mode = "guest"
    existing = list of detected agents and services
    no_write_zones = list of all detected agent directories
    reserved_ports = list of all ports in use by existing services
    reusable = list of services/models that can be shared read-only
    message = "Existing infrastructure detected: {summary}. Guest mode: own directory, own ports, shared services read-only."
```

**Present the discovery report to the user and get confirmation before proceeding.**

```
🔍 ENVIRONMENT SCAN

   Existing Agents:
     • Zora v0.11.0 at ~/.zora/ (port 8070) — HEALTHY
     [or] • No existing agents detected

   Running Services:
     • Ollama v0.9.x on :11434 (GPU) — 5 models loaded
     • llama-swap on :11436 — config at ~/.zora/llama-swap.yaml
     • OpenWebUI on :3000 — connected to Ollama
     [or] • No AI services running

   Reusable Infrastructure:
     • Ollama models: gemma3:12b, qwen3:8b, llama3.2:3b (skip re-pulling)
     • Docker: running, v27.x
     • Python: 3.12, pip available
     [or] • Nothing pre-installed

   ⚙️ DEPLOYMENT MODE: GUEST
   → Own directory: ~/qad-agents/{name}/
   → Own ports: auto-selected from 9100+
   → Shared services: read-only (reuse models, don't reconfigure)
   → No-write zones: ~/.zora/, [any other detected dirs]

   Proceed? Say 'go' or adjust anything.
```

## Output

Write to: `[agent-folder]/state/discover-report.json`

```json
{
  "timestamp": "ISO8601",
  "status": "success | partial | failed",
  "mode": "primary | guest",
  "events": [],
  "data": {
    "agents_detected": [
      {"name": "zora", "version": "0.11.0", "root": "~/.zora/", "ports": [8070], "health": "ok"}
    ],
    "services_running": [
      {"name": "ollama", "port": 11434, "gpu": true, "models": ["gemma3:12b"], "config": null, "owner": "zora"}
    ],
    "no_write_zones": ["~/.zora/"],
    "reserved_ports": [3000, 8070, 11434, 11436],
    "reusable_models": ["gemma3:12b", "qwen3:8b"],
    "software_installed": {"python": "3.12", "docker": "27.x", "cuda": "12.4", "wsl2": true},
    "path_has_spaces": true,
    "wsl_preflight": {"ipv6_disabled": true, "cuda_ldconfig": true, "nvidia_smi": true, "docker": true, "dns": true},
    "agent_folder": "~/qad-agents/{name}/",
    "port_range_start": 9100
  }
}
```

## References Needed

Read `references/environment-signatures.md` for the full fingerprint database.
