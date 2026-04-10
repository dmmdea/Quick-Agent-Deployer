# QAD v2 — Environment Signatures

## Purpose

Fingerprint database for DISCOVER phase (phase-discover.md). Each entry describes how to detect a specific agent framework or tool already running on the system, so QAD can inventory existing infrastructure before deploying anything new.

---

## Detection Strategy

Run all detections in parallel during DISCOVER. Each check probes a combination of: running processes, listening ports, config files, installed Python packages, and registry entries (Windows).

Result feeds into `discover-report.json` → `existing_agents` array and `service_inventory` object.

---

## 1. Previous QAD Agent

**Fingerprint:**
- Config file exists: `~/qad-agents/{name}/agent-config.json` with `"framework": "smolagents"` or `"crewai"`
- Registry entry: `~/qad-agents/.registry.toml` contains `[agents.{name}]` block
- Port registered: `~/qad-agents/.ports.json` has entry for this agent

**Detection commands:**
```bash
# List all registered QAD agents
cat ~/qad-agents/.registry.toml 2>/dev/null || echo "(no registry)"
cat ~/qad-agents/.ports.json 2>/dev/null || echo "(no port map)"
ls ~/qad-agents/ 2>/dev/null
```

**QAD action:** DISCOVER fast path — skip full detection and load existing config. Offer to manage existing agent (start/stop/update/add capability).

---

## 2. Zora Orchestrator

**Fingerprint:**
- Process: `zora` or `zora-server` in process list
- Port: 8090 (default) listening
- API response: `GET /api/health` returns `{"status": "ok"}`
- Config: `~/.zora/config.yaml` or `~/.config/zora/config.yaml`

**Detection commands:**
```bash
pgrep -fl zora
curl -s http://localhost:8090/api/health 2>/dev/null
ls ~/.zora/ ~/.config/zora/ 2>/dev/null
```

**QAD action:** Record in `service_inventory.orchestrators`. Offer to register new agent with Zora in CONNECT phase (Mode B SSE endpoint).

---

## 3. CrewAI (standalone, not QAD-managed)

**Fingerprint:**
- Python package: `pip show crewai` succeeds, version ≥ 0.1.0
- Process: Python process running with `crew.py` or `main.py` + crewai in imports
- Config files: `agents.yaml` + `tasks.yaml` in working directory (CrewAI YAML config pattern)

**Detection commands:**
```bash
pip show crewai 2>/dev/null | grep Version
pgrep -fl "crew.py\|crewai"
find ~ -name "agents.yaml" -path "*/crewai/*" 2>/dev/null | head -5
```

**QAD action:** Record version in `service_inventory.frameworks`. Use version to select correct `@tool` format in SCAFFOLD phase. If < 1.14, generate BaseTool subclass format.

---

## 4. LangGraph / LangChain

**Fingerprint:**
- Python packages: `pip show langgraph` and/or `pip show langchain`
- Process: Python + LangGraph StateGraph patterns
- Serve port: LangGraph Studio at 8123 (default), or LangServe at 8000

**Detection commands:**
```bash
pip show langgraph langchain 2>/dev/null | grep -E "^(Name|Version)"
curl -s http://localhost:8123/health 2>/dev/null
curl -s http://localhost:8000/health 2>/dev/null
```

**QAD action:** Record in `service_inventory.frameworks`. Note: QAD v2 does not scaffold LangGraph natively (Level 1 = SmolAgents, Level 2 = CrewAI). Inform user and offer SmolAgents or CrewAI as alternatives.

---

## 5. AutoGen / AutoGen Studio

**Fingerprint:**
- Python package: `pip show pyautogen` or `pip show autogen-agentchat`
- AutoGen Studio port: 8081 (default)
- Config: `~/.autogen/` directory or `OAI_CONFIG_LIST` env var set

**Detection commands:**
```bash
pip show pyautogen autogen-agentchat 2>/dev/null | grep -E "^(Name|Version)"
curl -s http://localhost:8081 2>/dev/null | head -1
ls ~/.autogen/ 2>/dev/null
echo $OAI_CONFIG_LIST
```

**QAD action:** Record in `service_inventory.frameworks`. Warn about potential port conflict if 8081 is in use. QAD reserves 8081 for llama-swap — remap to 8082 if AutoGen Studio is running.

---

## 6. MemGPT / Letta

**Fingerprint:**
- Python package: `pip show memgpt` or `pip show letta`
- Letta server port: 8283 (REST API) or 8283/ws (WebSocket)
- Config: `~/.memgpt/config` or `~/.letta/` directory
- Database: SQLite at `~/.memgpt/sqlite.db`

**Detection commands:**
```bash
pip show memgpt letta 2>/dev/null | grep -E "^(Name|Version)"
curl -s http://localhost:8283/api/health 2>/dev/null
ls ~/.memgpt/ ~/.letta/ 2>/dev/null
```

**QAD action:** Record in `service_inventory.frameworks`. MemGPT/Letta manages its own memory — QAD's `_Memory_Agent_Hub.md` is a separate, simpler system. No conflict; note both in CONNECT phase.

---

## 7. Open Interpreter

**Fingerprint:**
- Python package: `pip show open-interpreter`
- Process: `interpreter` CLI running
- Config: `~/.openinterpreter/` or `~/.config/open-interpreter/`
- Serves: HTTP at 8000 (if `--server` mode)

**Detection commands:**
```bash
pip show open-interpreter 2>/dev/null | grep Version
which interpreter 2>/dev/null
pgrep -fl interpreter
curl -s http://localhost:8000/heartbeat 2>/dev/null
```

**QAD action:** Record in `service_inventory.frameworks`. Port 8000 conflict possible with LangServe — check and report.

---

## 8. SmolAgents (standalone, not QAD-managed)

**Fingerprint:**
- Python package: `pip show smolagents`
- Process: Python running `agent.py` with smolagents imports
- No standard service port (runs as CLI tool)

**Detection commands:**
```bash
pip show smolagents 2>/dev/null | grep Version
pgrep -fl "smolagents\|agent.py"
```

**QAD action:** Record version. This is QAD's own Level 1 framework — if version is old, INSTALL phase will upgrade it.

---

## 9. Ollama

**Fingerprint:**
- Binary: `ollama` in PATH
- Process: `ollama serve` or `ollama` daemon running
- Port: 11434 (API)
- API response: `GET http://localhost:11434/api/tags` returns model list

**Detection commands:**
```bash
ollama --version 2>/dev/null
curl -s http://localhost:11434/api/tags 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print([m['name'] for m in d.get('models',[])])"
```

**QAD action:** Record version and existing models in `service_inventory`. Skip Ollama install if already present. Skip model pulls for models already in the list.

---

## 10. OpenWebUI

**Fingerprint:**
- Docker container: `open-webui` container running
- Port: 3000 or 3001 (default), could be remapped
- API response: `GET http://localhost:{port}` returns HTML with "Open WebUI" in title

**Detection commands:**
```bash
docker ps --filter name=open-webui --format "{{.Names}} {{.Ports}}" 2>/dev/null
curl -s http://localhost:3000 2>/dev/null | grep -i "open webui" | head -1
curl -s http://localhost:3001 2>/dev/null | grep -i "open webui" | head -1
```

**QAD action:** If already running, offer to reuse (add new model connection) rather than launch a second instance. Record port in `service_inventory.openwebui_port`.

---

## 11. SearXNG

**Fingerprint:**
- Docker container: `searxng` container running
- Port: 8888 (default in QAD deployments) or 8080
- API response: `GET http://localhost:8888/search?q=test&format=json` returns JSON

**Detection commands:**
```bash
docker ps --filter name=searxng --format "{{.Names}} {{.Ports}}" 2>/dev/null
curl -s "http://localhost:8888/search?q=test&format=json" 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print('SearXNG OK, results:', len(d.get('results',[])))"
```

**QAD action:** If running, mark `web_search` tool as pre-available in verify output. Skip SearXNG install option in CONNECT phase.

---

## 12. Docker / Docker Desktop

**Fingerprint:**
- Binary: `docker` in PATH
- Docker daemon responding: `docker info` succeeds
- Windows: Docker Desktop process running
- Docker Compose: `docker compose version` succeeds (v2) or `docker-compose --version` (v1)

**Detection commands:**
```bash
docker --version 2>/dev/null
docker info --format "{{.ServerVersion}}" 2>/dev/null
docker compose version 2>/dev/null
```

**Windows-specific:**
```powershell
Get-Process "Docker Desktop" -ErrorAction SilentlyContinue | Select-Object Name,Id
```

**QAD action:** If Docker not available, skip OpenWebUI install and offer Gradio fallback. Record `docker_available: true/false` in detect report.

---

## 13. llama.cpp / llama-server

**Fingerprint:**
- Binary: `llama-server` in PATH or `~/llama-server` or `~/.local/bin/llama-server`
- Process: `llama-server` running
- Port: 8080 (default)
- API response: `GET http://localhost:8080/health` returns `{"status":"ok"}`

**Detection commands:**
```bash
which llama-server 2>/dev/null || ls ~/llama-server ~/.local/bin/llama-server 2>/dev/null
llama-server --version 2>/dev/null
curl -s http://localhost:8080/health 2>/dev/null
```

**QAD action:** If already present, skip llama-server install. Check version for `--cpu-moe` support (requires build ≥ b3400).

---

## 14. WSL2 Environment

**Fingerprint (from inside WSL2):**
- `/proc/version` contains "microsoft" or "WSL2"
- `wsl.exe --version` accessible from within WSL2

**Fingerprint (from Windows PowerShell):**
- `wsl --list --verbose` shows running distributions

**Detection commands:**
```bash
# Inside WSL2
grep -qi microsoft /proc/version 2>/dev/null && echo "WSL2 detected"
cat /proc/sys/kernel/osrelease 2>/dev/null
```

```powershell
# From Windows
wsl --list --verbose 2>$null
```

**QAD action:** If WSL2 detected, run additional pre-flight checks (IPv6, CUDA ldconfig, DNS). Record `wsl2: true` in detect report. Use Linux commands for all install steps; use Windows commands only for Docker Desktop check.

---

## Signature Quick Reference

| Signature | Primary Port | Key Detection | Conflict Risk |
|---|---|---|---|
| QAD Agent | varies | `~/.qad-agents/.registry.toml` | Self (registry handles it) |
| Zora | 8090 | `GET /api/health` | None |
| CrewAI | — | `pip show crewai` | None |
| LangGraph | 8123 | `pip show langgraph` | 8000 (LangServe) |
| AutoGen Studio | 8081 | `pip show pyautogen` | 8081 (llama-swap) |
| MemGPT/Letta | 8283 | `pip show letta` | None |
| Open Interpreter | 8000 | `pip show open-interpreter` | 8000 (LangServe) |
| SmolAgents | — | `pip show smolagents` | None |
| Ollama | 11434 | `ollama --version` | None |
| OpenWebUI | 3000/3001 | Docker: `open-webui` | 3000, 3001 |
| SearXNG | 8888 | Docker: `searxng` | 8080, 8888 |
| Docker | — | `docker info` | None |
| llama-server | 8080 | Binary + `/health` | 8080 (SearXNG alt) |

QAD Reserved Ports: 11434 (Ollama), 3000–3001 (OpenWebUI), 8080 (llama-server), 8081 (llama-swap), 8082 (llama-swap proxy), 8888 (SearXNG), 8090 (Zora).
