# Quick Agent Deployer — Full Playbook (v1.1)

Deploy a functional local AI agent with maximum capabilities and minimum friction. Auto-profiles hardware, selects optimal model(s) and agent framework, generates all scripts and configs, and verifies everything works.

**Time to working agent:** ~15 minutes (Level 1) / ~25 minutes (Level 2)

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Tool Availability & Fallback Chain](#2-tool-availability--fallback-chain)
3. [Step 1: DETECT — Hardware & User Profiling](#3-step-1-detect)
4. [Step 2: INSTALL — Infrastructure Deployment](#4-step-2-install)
5. [Step 3: SCAFFOLD — Agent Generation](#5-step-3-scaffold)
6. [Step 4: VERIFY — Health Checks & Benchmarks](#6-step-4-verify)
7. [Step 5: EXTEND — Progressive Capabilities](#7-step-5-extend)
8. [Hardware Profiles Reference](#8-hardware-profiles-reference)
9. [Optimization Playbook (Zora Learnings)](#9-optimization-playbook)
10. [Memory & Persistence System](#10-memory--persistence-system)
11. [Agent Scaffolds](#11-agent-scaffolds)
12. [Deliverables Checklist](#12-deliverables-checklist)
13. [Cleanup & Uninstall](#13-cleanup--uninstall)
14. [Out of Scope](#14-out-of-scope)

---

## 1. Architecture Overview

### Stack

| Layer | Component | Purpose |
|---|---|---|
| Inference (comfortable) | **Ollama** | Runs Gemma models that fit fully in VRAM |
| Inference (stretch/reach) | **llama-server** (direct) | Precise tensor splitting for models exceeding VRAM via `--cpu-moe` |
| Interface | **OpenWebUI** | Browser chat UI at localhost:3000, connects to both backends |
| Agent (Level 1) | **SmolAgents** | Code-generation agent — single-agent, small-model friendly |
| Agent (Level 2) | **CrewAI** | Multi-agent orchestration — role-based, structured output |
| Cloud model | **Gemini 2.5 Flash** (free tier) | Secondary/manager model, optional |
| Memory | **Built-in persistence layer** | Session continuity, progress files, memory hub |
| Research | **SearXNG → Perplexica** (progressive) | Web search and AI-synthesized research |

### Dual-Engine Architecture

The skill deploys two inference backends depending on model-to-VRAM fit. This is non-negotiable — Ollama has a documented MoE VRAM estimation bug (Issues #11005, #14351) that silently destroys performance when models don't fully fit in VRAM.

| Scenario | Engine | Why |
|---|---|---|
| Model fits fully in VRAM | **Ollama** | Simple, well-tested, native OpenWebUI integration |
| Model exceeds VRAM, ample system RAM | **llama-server** (direct) | Precise tensor splitting via `--cpu-moe`; avoids Ollama's broken MoE heuristics |
| MoE model on constrained VRAM | **llama-server** (mandatory) | Ollama's layer scheduler miscalculates MoE sizes, overflows to CUDA_Host, and reports false "GPU offloaded" status while inference crawls at worse-than-CPU speeds |

OpenWebUI connects to both backends simultaneously. The user sees all models in one dropdown — they never need to know which engine runs which model.

### Level Selection Logic

The skill never asks "which level?" — it detects.

**Level 1 (SmolAgents)** is selected when:
- Hardware only supports models ≤4B (code-gen is the only reliable agent pattern at this scale)
- User describes a single-agent use case ("an agent that can search and answer")
- User says "quick," "experiment," "try out," "first time"
- No multi-agent signals detected
- Default when signals are ambiguous

**Level 2 (CrewAI)** is selected when:
- Hardware supports 12B+ models AND at least one strong multi-agent signal:
  - Mentions multiple roles or personas
  - Describes workflows with handoffs ("research, then analyze, then write")
  - Says "agents" (plural), "pipeline," "delegation," "team of agents"
  - Mentions CrewAI by name
- If hardware supports 12B+ but no multi-agent signals: deploy Level 1 with one-liner: "Your hardware also supports multi-agent workflows. Say 'level 2' anytime to upgrade."

**Hybrid pattern (Level 2 only):** When Gemini 2.5 Flash API key is available, configure manager-on-cloud / workers-on-local architecture. Gemini handles orchestration decisions (planning, evaluation, routing — low-frequency, stays within free tier). Local Gemma models handle inference-heavy work (high-frequency, stays free on local hardware).

---

## 2. Tool Availability & Fallback Chain

Run this check before Step 1. Do not proceed until tools are confirmed.

### File Operations (choose first available)

| Priority | Tool | Capability |
|---|---|---|
| 1 (Primary) | **Desktop Commander** | `start_process` for hardware probe, `read_file`/`write_file` for configs, `list_directory` for discovery |
| 2 (Fallback) | **Windows MCP** (`PowerShell`) | Hardware probe via PowerShell, file operations via FileSystem |
| 3 (Fallback) | **Cowork Bash** | Platform-appropriate shell commands |
| 4 (Manual) | **User paste** | Ask user to run probe script and paste output |

**Detection logic:** At session start, attempt `Desktop Commander → list_directory` on user's home path. Success → use Desktop Commander for session. Failure → try Windows MCP `PowerShell`. Failure → use Bash tool. All fail → manual fallback.

**Session consistency:** Once a tool is confirmed, use it throughout. Do not switch mid-session.

### Drive Mount Check

Before writing any file, verify the target directory exists via the active file tool. If writing to Google Drive: confirm sync is complete ("Open Google Drive for Desktop and ensure sync is complete before continuing").

---

## 3. Step 1: DETECT

### 3.1 Hardware Probe (Automatic)

The skill generates and executes a hardware probe script. Zero user interaction unless all automatic methods fail.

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
| AMD APU (unified) | CPU model string → Ryzen AI / 7000G / 8000G, RDNA 3 iGPU | **Unified memory:** treat total system RAM as shared pool, same logic as Apple Silicon. Skill recommends 50% of RAM for inference. |
| Apple Silicon | `sysctl hw.memsize` + chip ID (M1-M4 + variant) | **Unified memory:** all RAM available for inference. Metal always supported. |
| NVIDIA Jetson | `/proc/device-tree/model` or `tegrastats` | **Unified memory:** all system memory available to Ollama, same treatment as Apple Silicon. |
| NVIDIA Grace Hopper | Detection via `nvidia-smi` + unified memory flag | 141GB unified; no constraints. |
| Intel Arc | `xpu-smi` or system info | Treat as integrated for inference (too slow for meaningful GPU offload vs. the added complexity). |

**Tier 3 — Pre-existing infrastructure:**
- Ollama installed? Version? (`ollama --version`)
- Models already pulled? (`ollama list`) → skip re-downloading what's there
- Docker installed? Version? Docker Compose available?
- Python version? pip available?
- Port conflicts: 3000 (OpenWebUI), 8080 (llama-server), 11434 (Ollama), 8888 (SearXNG), 3001 (Perplexica)
- Existing OpenWebUI instance? → offer to reuse rather than duplicate
- llama-server or llama.cpp already installed? Version?

**Tier 4 — Performance estimation:**
- Based on all above, estimate tok/s for each candidate model
- Factor: VRAM (full vs. partial offload), RAM (for CPU layers / MoE experts), CPU speed (for CPU-bound inference)
- Current VRAM usage (not just total — check what's actually free via `nvidia-smi`)

**Manual fallback** (if all tools fail): Ask one question: "What's your computer like? (e.g., 'laptop no GPU' / 'desktop RTX 4070 32GB RAM' / 'Mac M3 Pro 36GB')" and infer from there using the hardware profiles reference.

### 3.2 User Profiling (Inferred, Never Asked)

**Technical level — infer from conversation language:**
- Uses framework names (CrewAI, LangChain, Ollama, Docker, llama.cpp) → **Technical**
- Describes goals in general terms ("I want an AI that can search the web") → **Non-technical**
- Mix → **Semi-technical**

| Profile | Behavior |
|---|---|
| **Technical** | Full guided walkthrough + bonus: CLI alternatives, raw config access, and rationale for every decision |
| **Non-technical** | Full hand-holding, plain language, no code jargon; step-by-step with expected output for each command |
| **Semi-technical** | Full hand-holding + optional technical depth ("Want to see the raw config?") |

Hand-holding is never removed for any profile. Technical detection ADDS options — it never removes care or steps.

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
| Describes a single task ("I want an agent that can search and answer") | Strong |
| Mentions "quick test" or "experiment" or "try out" | Strong |
| First time setting up local AI | Medium |
| Doesn't mention workflows or orchestration | Default |

**Decision logic:**
1. Hardware gates first — if hardware only supports ≤4B model, Level 1 regardless of user signals
2. If hardware supports 12B+, check user signals
3. If user signals ambiguous AND hardware supports 12B+, default Level 1 with mention: "Your hardware can also run multi-agent workflows with CrewAI. Say 'level 2' if you want that."
4. Never auto-select Level 2 without at least one Strong signal

### 3.3 Model Selection

The skill walks the hardware profiles reference (Section 8) top-to-bottom. First match wins. Every profile gets a primary model, a secondary model, and (where applicable) stretch/reach models.

**Multi-model configuration:**
- Primary: default for all agent tasks
- Secondary: lighter model for quick tool calls, fallback if primary chokes
- Stretch: larger model via optimized llama-server (offered, never forced)
- Reach: largest possible model with significant optimization and performance caveats (offered with honest warnings)
- Gemini 2.5 Flash: cloud overflow when API key is available (always optional)

### 3.4 Present Hardware Report

After detection, present a structured report:

```
🖥️ HARDWARE DETECTED
   OS: Windows 11 / Ubuntu 22.04 / macOS Sonoma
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
   [Reach model: [model] via llama-server — [speed estimate] ⚠️ experimental, expect reduced performance]
   Gemini 2.5 Flash: [available if API key provided / skip]

   This look right? Say 'go' to start, or correct anything.
```

---

## 4. Step 2: INSTALL

Generate OS-specific, copy-paste commands. Each command includes expected output so the user knows if it worked. Skip commands for infrastructure already detected in Step 1.

### 4.1 Ollama Installation

**Linux/WSL2:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
# Expected: ">>> Installing ollama..." then ">>> Ollama is ready."
```

**macOS:**
```bash
brew install ollama
# Or: download from https://ollama.com/download/mac
```

**Windows (native):**
```
Download installer from https://ollama.com/download/windows
Run installer, follow prompts.
```

### 4.2 Model Pulls

Pull all selected models. If models are already present (`ollama list` check from Step 1), skip.

```bash
ollama pull [PRIMARY_MODEL_TAG]
# Expected: "pulling manifest... [progress bar]... success"

ollama pull [SECONDARY_MODEL_TAG]
# Expected: same pattern
```

**Model Version Pinning:** Tags like `gemma3:12b` and `gemma4:27b` are mutable — Ollama can update them to point to a new quantization or version at any time, silently changing behavior. After pulling, capture the exact model digest for reproducibility:

```bash
# After pulling, record the exact digest
ollama show [MODEL_TAG] --modelfile | head -1
# Example output: FROM sha256:abc123...
# Record this digest in detect-report.json → "model_digests" field
```

Document in the cheat sheet that users can pin to specific quantization versions (e.g., `gemma4:27b-q4_K_M`) for full reproducibility. If a model tag updates and behavior changes, the user can re-pull the pinned digest.

### 4.3 llama-server Installation (Stretch/Reach profiles only)

This step activates ONLY when the hardware profile includes stretch or reach models that require direct llama-server deployment.

**Why llama-server instead of Ollama for these models:** Ollama's internal VRAM estimator miscalculates MoE layer sizes. It silently overflows tensors into CUDA_Host RAM and reports them as "GPU offloaded" while inference crawls at worse-than-CPU speeds. Furthermore, Ollama v0.11.5+ deprecated manual layer splitting (`--tensor-split`, `--n-gpu-layers`) and doesn't expose `--cpu-moe` or `--override-tensor`. For models that need precise VRAM/RAM tensor splitting, direct llama-server is mandatory.

**Linux/WSL2 (recommended — pre-built binary):**
```bash
# Download latest CUDA-enabled release
wget https://github.com/ggml-org/llama.cpp/releases/latest/download/llama-server-linux-x64-cuda
chmod +x llama-server-linux-x64-cuda
sudo mv llama-server-linux-x64-cuda /usr/local/bin/llama-server

# Download the optimized GGUF model file
# (Skill generates the exact Hugging Face URL based on selected model)
wget -O ~/models/[MODEL_FILENAME].gguf [HUGGINGFACE_URL]
```

**macOS (Metal-accelerated):**
```bash
brew install llama.cpp
# Or download from GitHub releases (ARM64 Metal build)
```

**Windows (recommended — WSL2):**
```bash
# Inside WSL2 — same as Linux instructions above
wget https://github.com/ggml-org/llama.cpp/releases/latest/download/llama-server-linux-x64-cuda
chmod +x llama-server-linux-x64-cuda
sudo mv llama-server-linux-x64-cuda /usr/local/bin/llama-server
```
WSL2 provides better CUDA passthrough and simpler setup. GPU is accessed via the host Windows driver — do NOT install NVIDIA drivers inside WSL2.

**Windows (fallback — native .exe):**
If the user does not have WSL2 and doesn't want to install it, use the native Windows build:
```powershell
# Download latest CUDA-enabled Windows release
Invoke-WebRequest -Uri "https://github.com/ggml-org/llama.cpp/releases/latest/download/llama-server-win-x64-cuda.exe" -OutFile "$env:USERPROFILE\llama-server.exe"

# Download the optimized GGUF model file
Invoke-WebRequest -Uri "[HUGGINGFACE_URL]" -OutFile "$env:USERPROFILE\models\[MODEL_FILENAME].gguf"
```
Native Windows llama-server works but may require manual CUDA toolkit installation and PATH configuration. WSL2 remains recommended for fewer edge cases, but native is a valid fallback — never block deployment because WSL2 is absent.

**WSL2 GPU passthrough note:** WSL2 accesses the physical GPU via the host Windows driver. Do NOT install NVIDIA drivers inside WSL2 — the kernel handles passthrough automatically. Just ensure your Windows NVIDIA drivers are up to date.

### 4.4 OpenWebUI

```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui --restart always \
  ghcr.io/open-webui/open-webui:main
# Expected: Docker pulls the image, then prints a container ID.
# Open http://localhost:3000 — you should see the OpenWebUI login page.
```

**No Docker fallback:** If Docker is unavailable, skip OpenWebUI. SmolAgents terminal mode or a lightweight Gradio UI serves as the interface. The skill adapts — it never fails because of a missing optional component.

**Port conflict handling:** If port 3000 is already in use, auto-remap to the next available port that is NOT in the reserved list (3000, 3001, 8080, 8888, 11434). The auto-remap logic must check against ALL reserved ports and pick the next truly free port (e.g., starting from 3002). Generate the docker run command with the correct port. Apply the same logic to any other port conflict — never remap to another reserved port.

### 4.5 Agent Framework

**Level 1:**
```bash
pip install smolagents litellm
# Expected: "Successfully installed smolagents-X.X litellm-X.X ..."
```

**Level 2:**
```bash
pip install crewai crewai-tools
# Expected: "Successfully installed crewai-X.X ..."
```

### 4.6 OpenWebUI Multi-Backend Configuration

After OpenWebUI is running, configure it to see all model backends:

1. **Ollama** — auto-detected at `localhost:11434` (OpenWebUI's default)
2. **llama-server** (if deployed) — add as OpenAI-compatible connection at `http://localhost:8080/v1` with API key `not-needed`
3. **Gemini 2.5 Flash** (if API key provided) — add as OpenAI-compatible connection at `https://generativelanguage.googleapis.com/v1beta/openai/` with the user's API key

The user sees all models in one dropdown. No engine knowledge required.

---

## 5. Step 3: SCAFFOLD

Generate the agent script tailored to the user's hardware, models, and level. Everything is produced ready-to-run.

### 5.1 Configuration File

Generate `agent-config.json` with all settings in one editable file:

```json
{
  "agent_name": "Local Agent",
  "level": 1,
  "primary_model": "ollama_chat/gemma3:12b",
  "secondary_model": "ollama_chat/gemma4:e4b",
  "stretch_model": null,
  "ollama_url": "http://localhost:11434",
  "llama_server_url": null,
  "gemini_api_key": null,
  "gemini_model": "gemini/gemini-2.5-flash",
  "gemini_rpm_limit": 10,
  "gemini_rpd_limit": 500,
  "gemini_tpm_limit": 250000,
  "openwebui_url": "http://localhost:3000",
  "agent_folder": "[USER_PROJECT_PATH]",
  "memory_hub_file": "_Memory_Agent_Hub.md",
  "archive_file": "_Memory_Agent_Archive.md",
  "progress_file": "_Progress_Agent_ActiveTask.md",
  "tools_dir": "tools",
  "sources_dir": "sources",
  "context_limit": 8192,
  "archive_threshold_chars": 12000,
  "physical_cpu_cores": 8,
  "searxng_url": "auto",
  "perplexica_url": "auto"
}
```

### 5.2 Starter Tools

Pre-load all tools that are zero-friction. Every tool auto-detects its dependencies and gracefully skips if unavailable.

| Tool | What it does | Dependencies | Fallback |
|---|---|---|---|
| `web_search` | SearXNG meta-search → parsed results | SearXNG (optional) | Returns "SearXNG not detected. Install: docker run -d --name searxng -p 8888:8888 searxng/searxng" |
| `read_file` | Read any local file by path | None | — |
| `write_file` | Write/create local files | None | — |
| `run_python` | Execute Python code in sandbox | None | — |
| `shell_command` | Run shell commands | None | — |
| `fetch_url` | Fetch and parse web page content | `requests` | pip install instruction |
| `search_documents` | RAG search over `sources/` directory | ChromaDB (optional) | "ChromaDB not installed. Using raw file reading." |
| `memory_read` | Read current memory hub | None | — |
| `memory_write` | Append to memory hub, parse MEMORY_UPDATE blocks | None | — |
| `ask_gemini` | Query Gemini 2.5 Flash for complex reasoning | API key (optional) | "No Gemini API key configured. Add to agent-config.json" |

All tools included by default. Those with optional dependencies auto-detect and gracefully skip. No tool is ever "not available" — it either works or explains how to enable it.

**SmolAgents tool format:**
```python
def web_search(query: str) -> str:
    """Search the web using SearXNG. Returns top results with titles, URLs, and snippets."""
    # Auto-detect SearXNG at localhost:8888
    # Graceful fallback if not available
    ...
```

**CrewAI tool format:**
```python
from crewai_tools import tool

@tool("Web Search")
def web_search(query: str) -> str:
    """Search the web using SearXNG. Returns top results with titles, URLs, and snippets."""
    ...
```

### 5.3 Agent Script Generation

**Level 1 — `agent.py`:**

The skill generates a complete SmolAgents script with:
- Multi-model routing via LiteLLM Router with fallback chain (primary → secondary → optional Gemini)
- All starter tools attached
- Memory persistence wrapper (reads hub on startup, parses MEMORY_UPDATE from output, writes back)
- Session recovery from progress file
- Health monitoring on startup (checks Ollama, models loaded, ports)
- Clean error handling with actionable messages

```python
# Generated agent.py structure (Level 1)
# NOTE: This simplified example uses LiteLLMModel for single-model setup.
# The full implementation in references/agent-scaffolds.md uses LiteLLM Router
# for multi-model routing with primary → secondary → Gemini fallback chain.
from smolagents import CodeAgent, LiteLLMModel
import json
from pathlib import Path

# Load config
config = json.loads(Path("agent-config.json").read_text())

# Initialize model (single-model simplified example)
# For multi-model routing with fallback, see agent-scaffolds.md → LiteLLM Router
model = LiteLLMModel(
    model_id=config["primary_model"],
    api_base=config["ollama_url"]
)

# Load tools
from tools import web_search, read_file, write_file, run_python, ...

# Load memory hub into system context
memory_hub = Path(config["memory_hub_file"]).read_text() if Path(config["memory_hub_file"]).exists() else ""

# Create agent
agent = CodeAgent(
    tools=[web_search, read_file, write_file, run_python, shell_command,
           fetch_url, search_documents, memory_read, memory_write, ask_gemini],
    model=model,
    system_prompt=f"You are a helpful AI agent.\n\n## Memory\n{memory_hub}",
    max_steps=15
)

# Interactive loop with memory persistence
# ... (full implementation in agent scaffold reference)
```

**Level 2 — `crew.py`:**

The skill generates a complete CrewAI script with:
- Manager agent on Gemini 2.5 Flash (if available), otherwise on primary local model
- Worker agents on local Gemma models (primary for heavy tasks, secondary for lightweight)
- All starter tools distributed across agents by role
- CrewAI's built-in memory enabled (short-term, long-term, entity)
- Additional memory hub persistence for cross-session domain knowledge
- Task dependency management
- Health monitoring

```python
# Generated crew.py structure (Level 2)
from crewai import Agent, Task, Crew, Process, LLM
import json
from pathlib import Path

config = json.loads(Path("agent-config.json").read_text())

# Model configuration
local_primary = LLM(model=config["primary_model"], base_url=config["ollama_url"])
local_secondary = LLM(model=config["secondary_model"], base_url=config["ollama_url"])
manager_llm = LLM(model=config["gemini_model"], api_key=config["gemini_api_key"]) \
    if config.get("gemini_api_key") else local_primary

# Define agents
researcher = Agent(
    role="Researcher",
    goal="Find accurate, relevant information for any task",
    backstory="You are a thorough researcher who finds the best sources and synthesizes information clearly.",
    llm=local_primary,
    tools=[web_search, fetch_url, search_documents, read_file]
)

analyst = Agent(
    role="Analyst",
    goal="Analyze information and produce structured insights",
    backstory="You are an analytical thinker who identifies patterns, draws conclusions, and presents findings.",
    llm=local_primary,
    tools=[run_python, read_file, write_file, memory_read]
)

writer = Agent(
    role="Writer",
    goal="Produce clear, well-structured written output",
    backstory="You are a skilled writer who transforms analysis into polished deliverables.",
    llm=local_secondary,
    tools=[write_file, memory_write]
)

# Crew with hierarchical management
crew = Crew(
    agents=[researcher, analyst, writer],
    manager_llm=manager_llm,
    process=Process.hierarchical,
    memory=True,
    verbose=True
)
```

### 5.4 llama-server Launch Script (Stretch/Reach profiles only)

For hardware profiles that include stretch or reach models, generate an optimized launch script. See Section 9 (Optimization Playbook) for the full flag reference.

**Linux/WSL2 — `launch-stretch-model.sh`:**
```bash
#!/bin/bash
# Launch optimized llama-server for [MODEL_NAME]
# Hardware profile: [DETECTED_PROFILE]
# Expected performance: [ESTIMATED_TOK/S] tok/s generation

GGML_CUDA_DISABLE_GRAPHS=1 llama-server \
  --model ~/models/[MODEL_FILENAME].gguf \
  --host 127.0.0.1 \
  --port 8080 \
  --ctx-size [CALCULATED_CTX] \
  --n-gpu-layers 999 \
  --cpu-moe \
  -np 1 \
  --cache-type-k q8_0 \
  --cache-type-v q8_0 \
  --flash-attn \
  --threads [PHYSICAL_CORES] \
  --jinja
```

Every flag value is calculated from the hardware probe results. Nothing is hardcoded.

### 5.5 Systemd/Launchd/Task Scheduler Service

For stretch/reach deployments, generate a persistent service so the server survives reboots:

**Linux/WSL2 — systemd:**
```ini
[Unit]
Description=Quick Agent Deployer - llama-server [MODEL_NAME]
After=network.target

[Service]
Type=simple
User=[USERNAME]
WorkingDirectory=/opt/llama.cpp
Environment="CUDA_VISIBLE_DEVICES=0"
Environment="GGML_CUDA_DISABLE_GRAPHS=1"
ExecStart=/usr/local/bin/llama-server [FULL_FLAGS]
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**macOS — launchd plist** (equivalent).

**Windows — Task Scheduler bat file + scheduled task** (equivalent).

### 5.6 Memory Hub Starter File

Generate `_Memory_Agent_Hub.md`:

```markdown
# Agent Memory Hub — Active

## §0 Identity
- **Agent name:** [configured name]
- **Deployed:** [date]
- **Hardware:** [detected profile summary]
- **Primary model:** [model]
- **Level:** [1/2]

## §1 User Context
[Populated from Step 1 conversation — domain, goals, constraints]

## §2 Learned Preferences
[Empty — populated by agent during use]

## §3 Domain Knowledge
[Empty — populated by agent during use]

## §4 Active Tasks
[Empty — populated by agent during use]
```

### 5.7 Upgrade Script (Level 1 only)

Generate `upgrade-to-l2.py` that migrates from SmolAgents to CrewAI:
- Reads existing `agent-config.json`
- Preserves all tool definitions
- Preserves memory hub
- Generates `crew.py` with the same models and tools
- Updates config `"level": 2`

### 5.8 Cheat Sheet

Generate `CHEATSHEET.md` — single file covering:
- How to add custom tools (with code template for both SmolAgents and CrewAI formats)
- How to switch models (`ollama pull [tag]` + update config)
- How to create agent presets in OpenWebUI
- Troubleshooting commands (restart Ollama, check logs, clear model cache)
- How to upgrade L1→L2
- How to add research infrastructure (SearXNG, RAG, Perplexica) — one command each
- How to configure Gemini 2.5 Flash
- VRAM troubleshooting (if llama-server, includes the optimization flags reference)

---

## 6. Step 4: VERIFY

Automated health check sequence. Every failure includes the exact fix command. No failure is ever just "something went wrong."

### 6.1 Health Check Sequence

| Check | How | Pass | Fail Action |
|---|---|---|---|
| Ollama responding | `curl localhost:11434/api/tags` | ✅ | `ollama serve` or `systemctl start ollama` |
| Primary model loaded | `ollama list` includes tag | ✅ | `ollama pull [tag]` |
| Secondary model loaded | `ollama list` includes tag | ✅ | `ollama pull [tag]` |
| llama-server responding (if deployed) | `curl localhost:8080/health` | ✅ | `bash launch-stretch-model.sh` |
| OpenWebUI at :3000 | `curl localhost:3000` | ✅ | Docker run command |
| Agent script runs | `python agent.py --health` | ✅ | Specific error + fix |
| Inference benchmark (primary) | Quick generation test → tok/s | Report | If <3 tok/s: suggest lighter model |
| Inference benchmark (stretch, if deployed) | Quick generation test → tok/s | Report | If <5 tok/s: check optimization flags |
| Memory hub read/write cycle | Read → write → read → verify | ✅ | Permission fix command |
| Tool dry-run (each) | Execute with test input | ✅ per tool | Specific fix per tool |
| Port conflicts | Probe all required ports | ✅ | Kill conflicting process or remap port |

### 6.2 Benchmark Output

```
🧪 INFERENCE BENCHMARK
   Primary (gemma3:12b via Ollama):
     Generation: 14.2 tok/s    Prefill: 92 tok/s    ✅ Ready
   Secondary (gemma4:e4b via Ollama):
     Generation: 22.1 tok/s    Prefill: 145 tok/s   ✅ Ready
   Stretch (gemma4:27b via llama-server):
     Generation: 11.8 tok/s    Prefill: 84 tok/s    ✅ Ready (optimized)

🔧 TOOLS CHECK
   ✅ read_file      ✅ write_file     ✅ run_python
   ✅ shell_command   ✅ fetch_url      ✅ memory_read
   ✅ memory_write    ⏭️ web_search (SearXNG not installed — optional)
   ⏭️ search_documents (ChromaDB not installed — optional)
   ⏭️ ask_gemini (no API key — optional)

🧠 MEMORY
   ✅ Hub read/write: working
   ✅ Progress file: working

Your agent is ready. Open http://localhost:3000 to chat, or run: python agent.py
```

---

## 7. Step 5: EXTEND

Silently maximalist. The skill doesn't ask "do you want web search?" — it detects what can be added with one command and presents the full menu AFTER the agent is already working.

```
Your agent is running. Here's what you can add — each is one command:

🔍 WEB SEARCH
   docker run -d --name searxng -p 8888:8888 searxng/searxng
   → Your agent's web_search tool auto-detects it on next start.

📚 RAG INDEXING
   pip install chromadb && python agent.py --index
   → Drop docs in sources/ folder first, then index. Enables semantic search.

🧠 DEEP RESEARCH
   docker compose -f perplexica-compose.yml up -d
   → AI-synthesized research (needs SearXNG running first).

🔑 GEMINI CLOUD FALLBACK
   Add your API key: edit agent-config.json → "gemini_api_key": "your-key"
   → Free tier: 10 req/min, 500 req/day. Used for complex reasoning overflow.

⬆️  UPGRADE TO LEVEL 2 (MULTI-AGENT)
   pip install crewai crewai-tools && python upgrade-to-l2.py
   → Multi-agent workflows with role-based delegation. Needs 12B+ model.

⚡ STRETCH MODEL (if hardware supports)
   bash launch-stretch-model.sh
   → Run [model] with optimized VRAM/RAM splitting. See CHEATSHEET.md for details.
```

Each add-on auto-detects on agent restart. No manual reconfiguration.

---

## 8. Hardware Profiles Reference

> **Read `references/hardware-profiles.md` for the full decision matrix.**

### Gemma Model Family

| Model | `ollama pull` | Size | Architecture | Quality |
|---|---|---|---|---|
| Gemma 3 1B | `gemma3:1b` | ~600 MB | Dense | ⭐⭐ Solid |
| Gemma 4 E2B | `gemma4:e2b` | ~900 MB | MoE (~800M active) | ⭐⭐+ Good |
| Gemma 4 E4B | `gemma4:e4b` | ~1.5 GB | MoE (~1.5B active) | ⭐⭐⭐ Strong |
| Gemma 3 12B | `gemma3:12b` | ~7 GB | Dense | ⭐⭐⭐⭐ High |
| Gemma 4 27B MoE | `gemma4:27b` | ~10 GB (Q4_K_M ~16 GB GGUF) | MoE (~4B active) | ⭐⭐⭐⭐+ Very High |
| Gemma 4 31B Dense | `gemma4:31b` | ~19 GB | Dense | ⭐⭐⭐⭐⭐ Frontier |

### Hardware → Model Decision Matrix

Every GPU profile from 6GB VRAM up gets three tiers: **Comfortable** (Ollama, fits fully), **Stretch** (llama-server optimized, partial offload), and **Reach** (llama-server with warnings, significant optimization).

| Hardware Profile | Comfortable (Ollama) | Stretch (llama-server) | Reach (llama-server + warnings) | Agent Level |
|---|---|---|---|---|
| **CPU-only, ≤4GB RAM** | `gemma3:1b` | — | — | L1 |
| **CPU-only, 8GB RAM** | `gemma3:1b` + `gemma4:e2b` | — | — | L1 |
| **CPU-only, 16GB+ RAM** | `gemma4:e4b` + `gemma3:1b` | — | — | L1 |
| **AMD APU, 16GB unified** | `gemma4:e4b` + `gemma4:e2b` | — | — | L1 |
| **AMD APU, 32GB+ unified** | `gemma3:12b` + `gemma4:e4b` | — | — | L1/L2 |
| **Apple M, 8GB** | `gemma4:e2b` + `gemma3:1b` | — | — | L1 |
| **Apple M, 16GB** | `gemma4:e4b` + `gemma3:1b` | `gemma3:12b` (~12 tok/s) | — | L1/L2 |
| **Apple M, 24GB** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE (~10 tok/s) | — | L1/L2 |
| **Apple M, 32GB+** | `gemma4:27b` MoE + `gemma3:12b` | `gemma4:31b` Dense | — | L2 |
| **Apple M, 48GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA 4-6GB VRAM** | `gemma4:e4b` + `gemma4:e2b` | — | — | L1 |
| **NVIDIA 6-8GB, 16GB RAM** | `gemma4:e4b` + `gemma4:e2b` | `gemma3:12b` (partial, ~8 tok/s) | — | L1 |
| **NVIDIA 6-8GB, 32GB+ RAM** | `gemma4:e4b` + `gemma4:e2b` | `gemma3:12b` (partial, ~10 tok/s) | `gemma4:27b` MoE `--cpu-moe` (~10-14 tok/s) | L1/L2 |
| **NVIDIA 8-12GB, 16GB RAM** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE (tight RAM) | — | L1/L2 |
| **NVIDIA 8-12GB, 32GB+ RAM** | `gemma3:12b` + `gemma4:e4b` | `gemma4:27b` MoE `--cpu-moe` (~12-15 tok/s) | `gemma4:31b` Dense (partial, slow) | L2 |
| **NVIDIA 12-16GB, 32GB+ RAM** | `gemma4:27b` MoE + `gemma3:12b` | `gemma4:31b` Dense (partial) | — | L2 |
| **NVIDIA 16-24GB** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA 24GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **NVIDIA Jetson 8GB** | `gemma4:e4b` + `gemma4:e2b` | — | — | L1 |
| **NVIDIA Jetson 16-32GB** | `gemma3:12b` + `gemma4:e4b` | — | — | L1/L2 |
| **NVIDIA Grace Hopper** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |
| **AMD discrete 8GB+** | `gemma3:12b` + `gemma4:e4b` | Same as NVIDIA equiv. (ROCm check) | — | L1/L2 |
| **AMD discrete 16GB+** | `gemma4:31b` Dense + `gemma3:12b` | — | — | L2 |

**"L1/L2" rows:** Hardware-capable of either. User profile signals break the tie (Section 3.2).

**Stretch/Reach rules:**
- Stretch models are offered with performance estimates: "Your hardware can also run [model] with optimized VRAM/RAM splitting. Expected ~[N] tok/s. Want to set it up?"
- Reach models are offered with explicit warnings: "Your hardware can attempt [model] but expect reduced performance (~[N] tok/s) and the need for further optimizations. This is experimental."
- Neither is ever auto-deployed. The comfortable tier is always the default.

### Gemini 2.5 Flash — Free Tier Integration

Always the third model option when API key is provided. Free tier guardrails enforced client-side.

**⚠️ Important:** The limits below are defaults based on Google's free tier as of April 2026. These limits change — Google has adjusted them multiple times. The skill writes these as configurable values in `agent-config.json` (fields: `gemini_rpm_limit`, `gemini_rpd_limit`, `gemini_tpm_limit`), NOT hardcoded constants. Instruct the user to verify current limits at [ai.google.dev](https://ai.google.dev) before deployment.

| Constraint | Default Limit | Enforcement |
|---|---|---|
| Requests per minute | 10 RPM (configurable) | Rate limiter wrapper in agent script, reads from agent-config.json |
| Requests per day | 500 RPD (configurable) | Counter in agent-config.json, reset daily |
| Tokens per minute | 250K shared (configurable) | Monitored but rarely hit |

**Use for:** Manager/orchestration decisions (L2), complex reasoning overflow (L1), comparison testing.
**Never for:** High-frequency agent loops, bulk processing, latency-sensitive tasks.
**Graceful skip:** If no API key provided, zero friction — entirely optional.

---

## 9. Optimization Playbook

> **Read `references/optimization-playbook.md` for the full technical reference.**

This section captures battle-tested optimization techniques from the Zora Deployment Projects. These apply to any stretch/reach deployment where models exceed available VRAM.

### 9.1 The Core Problem

When a model doesn't fully fit in GPU VRAM, the inference engine must split tensors across GPU memory and system RAM. Ollama handles this automatically but **incorrectly for MoE architectures** — its VRAM estimator miscalculates MoE layer sizes, silently overflows to CUDA_Host, and delivers worse-than-CPU performance while falsely reporting GPU offload.

The solution: bypass Ollama entirely for these models. Use `llama-server` with precise tensor-level control.

### 9.2 MoE Tensor Splitting (`--cpu-moe`)

MoE models (Gemma 4 E2B, E4B, 27B) have two categories of tensors:

| Category | What | VRAM behavior | Placement |
|---|---|---|---|
| **Always-active** | Attention layers (Q/K/V), embeddings, shared expert, layer norms | Accessed every token, needs fast memory | → **GPU VRAM** |
| **Conditionally-active** | 128 routed expert FFNs | Only 8/128 active per token (~6.25%), but all must be in memory | → **System RAM** |

The `--cpu-moe` flag automates this split. It's equivalent to `--override-tensor "\.ffn_(up|down|gate)_exps=CPU"` but without the regex error risk.

Combined with `--n-gpu-layers 999`, the command pushes everything to GPU first, then `--cpu-moe` rips the expert FFNs back to CPU. Result: attention on fast VRAM, experts on ample system RAM.

### 9.3 VRAM Budget Calculator

The skill calculates the exact VRAM budget for any hardware profile:

```
VRAM Budget = [Total VRAM] - [Currently Used VRAM]

Allocation:
  Dense layers (Q4_K_M):     ~[calculated] GB  → GPU
  SWA buffer (single slot):  ~0.3 GB           → GPU
  KV cache (ctx × q8_0):     ~[calculated] GB  → GPU
  CUDA runtime overhead:     ~0.8 GB           → GPU
  ─────────────────────────────────────
  Total GPU allocation:      ~[sum] GB
  Remaining margin:          ~[margin] GB

  MoE experts (128 routed):  ~[calculated] GB  → System RAM
  System RAM required:       [expert size] + 4GB OS overhead
```

If total GPU allocation exceeds available VRAM: reduce context size or drop to a lighter model. The skill never generates a configuration that will OOM.

### 9.4 Critical Optimization Flags

Every stretch/reach launch script includes these flags. Each has a specific, documented reason.

| Flag | Value | Why |
|---|---|---|
| `--n-gpu-layers 999` | Always | Push all layers toward GPU queue |
| `--cpu-moe` | Always (MoE models) | Rip expert FFNs back to system RAM after ngl pushes them to GPU |
| `--ctx-size [N]` | Calculated from VRAM budget | Hard cap prevents KV cache overflow. Default 8192 for ≤8GB VRAM. |
| `-np 1` | Always on <16GB VRAM | **Mission critical.** Prevents SWA buffer from multiplying across parallel slots (900MB → 300MB). |
| `--cache-type-k q8_0` | Always | 50% KV cache compression with <5% speed loss |
| `--cache-type-v q8_0` | Always | Same. **q4_0 is permanently blacklisted** — 92% prefill degradation, worse precision than the compression saves |
| `--flash-attn` | Always (GPU deployments) | Optimizes attention computation on GPU-resident dense layers |
| `--threads [N]` | Physical cores only | Map to real cores, not hyperthreads, for CPU-bound expert evaluation |
| `--jinja` | Always (Gemma 4 models) | Required for Gemma 4's non-standard chat template and tool-calling format |
| `GGML_CUDA_DISABLE_GRAPHS=1` | Always (split-device) | Prevents CUDA graph capture crash on split-device MoE inference |

### 9.5 Quantization Rules

| Quant | Use case | Status |
|---|---|---|
| Q5_K_M | Best quality, larger file | Preferred when VRAM/RAM allows |
| Q4_K_M | Standard, good quality/size balance | Default for most deployments |
| IQ3_XXS and below | Extreme compression | **Not recommended.** MoE models are acutely sensitive to quantization noise — routing decisions degrade, expert specialization collapses. The math doesn't work: even IQ2_XXS (9.66GB) still overflows 8GB VRAM after KV cache + CUDA overhead. |

### 9.6 Context Size Recommendations

| Available VRAM (after model load) | Max safe context (q8_0 KV cache) | Status |
|---|---|---|
| ~2.5 GB free | 8,192 tokens | ✅ Safe / Optimal |
| ~3.5 GB free | 12,288 tokens | ✅ Comfortable |
| ~5.0 GB free | 16,384 tokens | ⚠️ Marginal — monitor |
| <2.0 GB free | 4,096 tokens | ⚠️ Tight — reduce if unstable |

### 9.7 OpenWebUI Performance Notes

For stretch/reach deployments on tight VRAM, document these in the cheat sheet:
- **Disable auto-title generation** in OpenWebUI settings — it triggers background inference requests that cause KV cache fragmentation and race conditions during the prompt-decode handoff.
- **Single-session usage** — the `-np 1` flag limits to one concurrent request. Opening multiple chat tabs will queue, not parallelize.

### 9.8 Edge Cases

| Situation | Detection | Handling |
|---|---|---|
| Laptop on battery + dGPU | Power source check (Windows/Mac) | Warn: "Plug in for sustained inference. Battery mode may throttle GPU." |
| WSL2 on Windows | `/proc/version` contains "microsoft" | Docker networking: use `--network host` not port mapping. GPU passthrough: do NOT install NVIDIA drivers in WSL2, host driver handles it. |
| Old NVIDIA GPU (Pascal/Turing) | CUDA compute capability < 7.0 | Route to CPU inference or compatible quantization |
| VRAM in use by other processes | `nvidia-smi` current vs. total | Use *available* VRAM not total. Warn if <2GB free. |
| No Docker | `docker --version` fails | Skip OpenWebUI. Use SmolAgents terminal mode + optional Gradio fallback. |
| No Python | `python --version` fails | Generate install instructions first (winget/brew/apt). Pause until confirmed. |
| Corporate proxy | Probe Ollama download + Docker Hub | Offline model transfer instructions. Pre-built Docker image export/import. |
| Port conflicts | Probe all required ports | Auto-remap to next available. Generate configs with correct ports. |
| AMD GPU without ROCm | `rocm-smi` fails on AMD | Fall back to CPU inference. Note ROCm install for future speedup. |
| Multiple GPUs | `nvidia-smi` lists >1 | Pick strongest by VRAM. Note count. Ollama/llama-server handle multi-GPU automatically. |
| Existing Ollama + models | `ollama list` | Skip re-download. Reuse existing. Only pull what's missing. |
| Existing OpenWebUI | Port 3000 responds | Offer to reuse. Only deploy new if user confirms. |
| KV cache fragmentation (long sessions) | Performance degrades over time | Restart llama-server to clear. Note in cheat sheet. |

---

## 10. Memory & Persistence System

Adapted from the Super Gem Creator's Tier 4 memory architecture, simplified for agent use.

### 10.1 File Structure

```
[agent-folder]/
├── agent-config.json          # All settings in one file
├── agent.py (or crew.py)      # Main agent script
├── _Memory_Agent_Hub.md       # Active memory (cross-session knowledge)
├── _Memory_Agent_Archive.md   # Rolled-over memory when hub exceeds threshold
├── _Progress_Agent_ActiveTask.md  # Current task state for session recovery
├── tools/                     # Custom tool scripts
│   ├── web_search.py
│   ├── read_file.py
│   ├── write_file.py
│   ├── run_python.py
│   ├── shell_command.py
│   ├── fetch_url.py
│   ├── search_documents.py
│   ├── memory_read.py
│   ├── memory_write.py
│   └── ask_gemini.py
├── sources/                   # RAG-indexed reference documents (optional)
│   ├── core/
│   └── expansion/
├── research-cache/            # Cached SearXNG/Perplexica results (optional)
├── launch-stretch-model.sh    # Stretch model launch script (if applicable)
├── upgrade-to-l2.py           # Level 1→2 migration script
└── CHEATSHEET.md              # Quick reference for common operations
```

### 10.2 Memory Hub Lifecycle

**SmolAgents (L1):** No built-in persistence. The skill generates a memory wrapper:
- On startup: read `_Memory_Agent_Hub.md`, inject as system context
- During conversation: parse `[MEMORY_UPDATE]` blocks from agent output
- On update: write changes back to hub file
- On threshold (12K chars): archive old sections to `_Memory_Agent_Archive.md`, keep summary, continue

**CrewAI (L2):** Built-in short-term, long-term, and entity memory via SQLite. The skill enables all three AND generates the memory hub file for cross-session continuity that persists beyond CrewAI's own scope.
- CrewAI memory: task results, entity knowledge (within-framework)
- Memory hub: domain knowledge, user preferences (cross-session, cross-framework)

### 10.3 Session Recovery

The progress file (`_Progress_Agent_ActiveTask.md`) captures:
- Current task description
- Steps completed
- Intermediate results
- Timestamp

On startup, if a progress file exists, the agent offers: "I found an unfinished task from [timestamp]. Resume where you left off, or start fresh?"

### 10.4 Auto-Archive

When the memory hub exceeds 12K characters:
1. Read full hub
2. Extract sections §2-§4 content older than 7 days
3. Append extracted content to archive file with timestamp header
4. Replace archived sections with one-line summaries in hub
5. Write updated hub

User never manages this. It happens silently.

---

## 11. Agent Scaffolds

> **Read `references/agent-scaffolds.md` for complete, ready-to-run script templates.**

The reference file contains the full implementation code for:
- Level 1 agent (SmolAgents) with memory persistence wrapper, multi-model routing, health checks, and interactive loop
- Level 2 crew (CrewAI) with manager-on-cloud/workers-on-local, all three memory types, task templates, and health checks
- Tool implementations (all 10 starter tools with auto-detection and graceful degradation)
- Memory management functions (read, write, parse MEMORY_UPDATE, auto-archive)
- Health check module
- Benchmark module

---

## 12. Deliverables Checklist

After completing all 5 steps, the user should have:

| # | Deliverable | File/Location |
|---|---|---|
| 1 | Hardware report | Presented in conversation |
| 2 | Running Ollama | System service at :11434 |
| 3 | Primary + secondary models pulled | `ollama list` |
| 4 | Running OpenWebUI | Docker at :3000 |
| 5 | Agent script | `agent.py` or `crew.py` |
| 6 | Configuration file | `agent-config.json` |
| 7 | Memory hub | `_Memory_Agent_Hub.md` |
| 8 | Progress file | `_Progress_Agent_ActiveTask.md` |
| 9 | All starter tools | `tools/` directory |
| 10 | Cheat sheet | `CHEATSHEET.md` |
| 11 | Upgrade script (L1) | `upgrade-to-l2.py` |
| 12 | (If stretch/reach) llama-server binary | `/usr/local/bin/llama-server` |
| 13 | (If stretch/reach) GGUF model file | `~/models/[filename].gguf` |
| 14 | (If stretch/reach) Optimized launch script | `launch-stretch-model.sh` |
| 15 | (If stretch/reach) Persistent service file | systemd/launchd/Task Scheduler |
| 16 | (If stretch/reach) Benchmark results | Presented in conversation |

---

## 13. Cleanup & Uninstall

Complete teardown procedure for reclaiming disk space or starting fresh.

### 13.1 Stop Services

```bash
# Stop Ollama
systemctl stop ollama          # Linux systemd
launchctl unload ~/Library/LaunchAgents/com.ollama.plist  # macOS
# Windows: Stop via Task Manager or Services

# Stop llama-server (if running)
systemctl stop llama-server    # Linux systemd
pkill llama-server             # Manual process kill

# Stop Docker containers
docker stop open-webui searxng perplexica 2>/dev/null
docker rm open-webui searxng perplexica 2>/dev/null
```

### 13.2 Remove Model Files

```bash
# Remove Ollama models (largest disk consumer)
ollama rm gemma4:27b
ollama rm gemma3:12b
# Repeat for all pulled models — check with: ollama list

# Remove GGUF files (stretch/reach deployments)
rm ~/models/*.gguf
```

### 13.3 Remove Docker Volumes & Images

```bash
docker volume rm open-webui
docker image rm ghcr.io/open-webui/open-webui:main
docker image rm searxng/searxng 2>/dev/null
```

### 13.4 Remove Agent Files

```bash
# Remove the entire agent folder
rm -rf [AGENT_FOLDER_PATH]
# This removes: agent.py/crew.py, agent-config.json, tools/, memory hub, cheat sheet, etc.
```

### 13.5 Uninstall Software (Optional)

Only if the user wants to fully remove the tools — not just the agent:

```bash
# Uninstall Ollama
sudo rm /usr/local/bin/ollama     # Linux
brew uninstall ollama              # macOS

# Remove llama-server binary
sudo rm /usr/local/bin/llama-server

# Uninstall Python packages
pip uninstall smolagents litellm crewai crewai-tools -y

# Remove systemd/launchd service files
sudo rm /etc/systemd/system/llama-server.service
sudo systemctl daemon-reload
```

### 13.6 Verify Cleanup

```bash
# Confirm ports are freed
curl -s localhost:11434 && echo "Ollama still running" || echo "Ollama stopped"
curl -s localhost:3000 && echo "OpenWebUI still running" || echo "OpenWebUI stopped"
curl -s localhost:8080 && echo "llama-server still running" || echo "llama-server stopped"

# Check disk space recovered
df -h /
```

---

## 14. Out of Scope

- **Gem creation, persona design, system prompts for Gemini** — that's Super Gem Creator
- **Fine-tuning or training models** — this skill deploys pre-trained models
- **Multi-machine distributed inference** — single machine only
- **Authentication / multi-user deployment** — local single-user experimentation
- **NotebookLM integration** — cloud research tool, not relevant to local agents
