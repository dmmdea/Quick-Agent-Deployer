# Phase 2: INSTALL

## Purpose

Install all infrastructure components. Respects Guest mode boundaries. Generates OS-specific commands with expected output. Skips anything already detected by DISCOVER or DETECT.

## Pre-Conditions

- `state/discover-report.json` and `state/detect-report.json` exist with `status: success`
- Mode (primary/guest) confirmed from discover-report
- Model selections confirmed from detect-report

## Critical Rules

1. **In Guest mode:** never modify existing service configs. Never restart services you don't own. Never install into another agent's directory.
2. **All long operations (>30s):** use background launch + polling strategy (see coordinator). Fall through to user script execution only if all background options fail.
3. **All services must be daemonized.** No foreground processes. Every service must survive terminal close. Verify persistence after launch.
4. **Separate pull from run.** Check if Docker images exist locally before pulling. Check if models exist before pulling.
5. **Optional services are skip-on-fail.** SearXNG, ChromaDB, Perplexica — if they fail, log and continue. Never block deployment.

## Instructions

### 2a. Runtime Environment

```bash
# Guest mode (own isolated directory + venv)
mkdir -p ~/qad-agents/{name}/
cd ~/qad-agents/{name}/
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# OR: .venv\Scripts\activate  # Windows

# Primary mode
mkdir -p {user-specified-path}/
python -m venv .venv
```

### 2b. Ollama

**Skip entirely if:** discover-report shows Ollama running and healthy.

If not installed:
- Linux/WSL2: `curl -fsSL https://ollama.com/install.sh | sh`
- macOS: `brew install ollama`
- Windows native: download installer from ollama.com

### 2c. Model Pulls

Cross-reference `discover-report.data.reusable_models` against `detect-report.data.model_routing`. Only pull what's missing.

```bash
# Skip: models already available from discover scan
# Pull: only new models needed
ollama pull {model_tag}
```

**Long operation:** Use background launch + polling. Poll `read_process_output` every 15s. Relay download progress to user (MB downloaded, percentage).

**After pulling, capture digest for version pinning:**
```bash
ollama show {model} --modelfile | head -1
# Record in install-report → model_digests
```

### 2d. llama-swap Configuration (Reasoner model)

If a Reasoner model is selected and llama-swap is needed for on-demand loading:

**Primary mode:** Install llama-swap, create config YAML, set up as systemd --user service.

**Guest mode — ADDITIVE ONLY:**
1. Back up existing config: `cp {config_path} {config_path}.bak.{timestamp}`
2. Read existing YAML
3. Append QAD's model entry (never modify existing entries)
4. Validate YAML syntax before writing
5. Reload llama-swap (if it supports hot reload) or note restart needed

**llama-swap model entry with KV cache:**
```yaml
# QAD-managed entry — do not edit manually
qad-reasoner:
  cmd: llama-server --model {model_path} --ctx-size {calculated_ctx} --cache-type-k q8_0 --cache-type-v q8_0 --flash-attn --threads {physical_cores} -ngl 99
  env:
    - "CUDA_VISIBLE_DEVICES=0"
  proxy: "http://localhost:{qad_port}"
```

**KV cache type in llama-swap entry:**
- Default: `q8_0` — safe, negligible quality loss, ~2x context
- Standard upgrade: `q4_0` — well-understood tradeoff, ~4x context. Run quick sanity check after applying (see below).
- Experimental: `tq3_0` — only with user opt-in + mandatory 5-test quality gate (see below)

**q4_0 Sanity Check:**
When q4_0 is applied, run 2 quick tests: (1) a multi-step reasoning prompt and (2) a code generation prompt. Verify outputs are correct and coherent. Report: "q4_0 active. Context ~{N}K tokens. Sanity check passed." If issues arise later, offer to revert to q8_0.

**TurboQuant Quality Gate (tq3_0 only — MANDATORY):**
This gate is non-optional. Applies only to `tq3_0`, `turbo3`, `turbo4` KV cache types (experimental forks only — NOT in mainline llama.cpp).

1. Establish baseline with current KV cache (q8_0 or q4_0). Run 5 tests, save outputs.
2. Switch to tq3_0. Restart service.
3. Run 5 tests: reasoning chain, code generation, instruction following, long-context coherence, factual accuracy.
4. Compare outputs against baseline.
   - All 5 pass → APPROVED. Report context expansion achieved.
   - 1-2 degraded → WARN. Show diffs. Let user decide.
   - 3+ degraded OR any failed → AUTO-REVERT immediately. Return to previous KV cache. Report which tests failed.
5. Log result in state file events array.

**Context size calculation:** Based on VRAM budget after model weights load. Leave 500MB headroom for CUDA overhead. Calculate actual achievable context rather than assuming a fixed value.

### 2e. Docker Services

**Check image cache before pulling:**
```bash
docker image inspect {image} > /dev/null 2>&1 && echo "cached" || echo "needs pull"
```

**OpenWebUI (if not already running):**
```bash
docker run -d -p {port}:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui-qad:/app/backend/data \
  --name qad-openwebui --restart always \
  ghcr.io/open-webui/open-webui:main
```

**Guest mode naming:** All QAD containers prefixed `qad-`. Volume names also prefixed.

**Port selection:** Use `port_range_start` from discover-report. Never use ports in `reserved_ports`.

**Docker Desktop not running (Windows):** Do NOT try to start programmatically. Prompt user to start manually, then continue.

**No Docker fallback:** Skip OpenWebUI. Use agent CLI or Gradio interface instead. Never block deployment for lack of Docker.

### 2f. Agent Framework

Detect framework and version, install into QAD's own venv:

```bash
# Level 1
pip install smolagents litellm

# Level 2 — pin minimum version that uses BaseTool @tool format
pip install 'crewai>=1.14' crewai-tools

# OR LangGraph
pip install langgraph langchain-community langchain-ollama
```

**CrewAI version capture:** After install, run `pip show crewai | grep Version`. Store in install-report as `crewai_version`. This determines which scaffold template to use in Phase 3. CrewAI ≥1.14 requires `@tool` decorated BaseTool instances — not plain functions.

### 2g. Service Daemonization

Every QAD service must persist beyond terminal close. Use `systemd --user` (no root required):

| Service | Linux/WSL2 | macOS | Windows |
|---|---|---|---|
| llama-swap | `~/.config/systemd/user/qad-{name}-llama-swap.service` | launchd plist (user agent) | Task Scheduler .bat |
| llama-server | `~/.config/systemd/user/qad-{name}-llama-server.service` | launchd plist (user agent) | Task Scheduler .bat |
| Agent API | `~/.config/systemd/user/qad-{name}-agent.service` | launchd plist (user agent) | Task Scheduler .bat |

Enable lingering for boot startup: `loginctl enable-linger $USER`

**Verify persistence:** Start service, wait 3s, check it's still running. If dead, capture error log before reporting failure.

### 2h. RAM-Constrained Note

If total system RAM ≤ 16GB and Docker not already installed: note that Docker daemon overhead (~500MB) is significant. For constrained users, skipping OpenWebUI and using the agent CLI is a reasonable tradeoff. Don't block deployment for lack of Docker.

## Output

Write to: `[agent-folder]/state/install-report.json`

Include: events array, installed components, model digests, port assignments (all from guest's range), service PIDs/unit names, crewai_version (if applicable), kv_cache_type selected, `status`.

```json
{
  "timestamp": "ISO8601",
  "status": "success | partial | failed",
  "mode": "primary | guest",
  "events": [],
  "data": {
    "ollama_version": "...",
    "models_pulled": ["qwen3:14b"],
    "model_digests": {"qwen3:14b": "sha256:..."},
    "reused_models": ["gemma3:12b"],
    "llama_swap_configured": true,
    "kv_cache_type": "q8_0",
    "tq3_0_quality_gate_result": null,
    "docker_running": true,
    "openwebui_port": 9101,
    "framework": "crewai",
    "crewai_version": "1.14.1",
    "python_packages": ["crewai>=1.14", "crewai-tools"],
    "port_assignments": {"api": 9100, "openwebui": 9101, "llama_swap": 9102},
    "service_units": ["qad-myagent-llama-swap.service", "qad-myagent-agent.service"],
    "failed_substeps": [],
    "skipped_substeps": ["searxng_install"]
  }
}
```
