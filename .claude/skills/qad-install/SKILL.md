---
name: qad-install
description: "Step 2 of Quick Agent Deployer: install Ollama, pull models, deploy Docker/OpenWebUI, install agent framework."
---

# QAD Step 2: INSTALL

## What This Step Does

Installs all infrastructure components identified in DETECT. Generates OS-specific, copy-paste commands. Each command includes expected output so the user knows if it worked. Skips anything already detected in Step 1.

## Pre-Conditions

- `state/detect-report.json` exists with `status: success`
- Validate: read the detect report, confirm it has hardware_profile, recommended models, and OS info
- If detect report is missing or has `status: failed` → route back to qad-detect

## Instructions

### 1. Ollama Installation

**Skip if:** detect-report shows `ollama_installed: true` and version is recent.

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

### 2. Model Pulls

Pull all selected models. Skip models already present (`ollama_existing_models` from detect report).

```bash
ollama pull [PRIMARY_MODEL_TAG]
# Expected: "pulling manifest... [progress bar]... success"

ollama pull [SECONDARY_MODEL_TAG]
# Expected: same pattern
```

**Model Version Pinning:** After pulling, capture the exact model digest for reproducibility:
```bash
ollama show [MODEL_TAG] --modelfile | head -1
# Record the digest in detect-report.json → model_digests field
```

Update `detect-report.json` with the `model_digests` object after successful pulls.

### 3. llama-server Installation (Stretch/Reach profiles only)

This step activates ONLY when the hardware profile includes stretch or reach models.

**Why llama-server:** Ollama's VRAM estimator miscalculates MoE layer sizes. It silently overflows tensors into CUDA_Host RAM. For models needing precise VRAM/RAM tensor splitting, direct llama-server is mandatory.

**Linux/WSL2 (recommended):**
```bash
wget https://github.com/ggml-org/llama.cpp/releases/latest/download/llama-server-linux-x64-cuda
chmod +x llama-server-linux-x64-cuda
sudo mv llama-server-linux-x64-cuda /usr/local/bin/llama-server
wget -O ~/models/[MODEL_FILENAME].gguf [HUGGINGFACE_URL]
```

**macOS (Metal):**
```bash
brew install llama.cpp
```

**Windows (recommended — WSL2):**
Same as Linux instructions above, inside WSL2. GPU passthrough uses host Windows driver — do NOT install NVIDIA drivers in WSL2.

**Windows (fallback — native .exe):**
If user does not have or want WSL2:
```powershell
Invoke-WebRequest -Uri "https://github.com/ggml-org/llama.cpp/releases/latest/download/llama-server-win-x64-cuda.exe" -OutFile "$env:USERPROFILE\llama-server.exe"
Invoke-WebRequest -Uri "[HUGGINGFACE_URL]" -OutFile "$env:USERPROFILE\models\[MODEL_FILENAME].gguf"
```
Native Windows works but may require manual CUDA toolkit + PATH setup. Never block deployment because WSL2 is absent.

### 4. OpenWebUI

```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui --restart always \
  ghcr.io/open-webui/open-webui:main
```

**No Docker fallback:** Skip OpenWebUI. SmolAgents terminal mode or Gradio UI serves as interface.

**Port conflict handling:** If port 3000 is in use, auto-remap to next available port NOT in reserved list (3000, 3001, 8080, 8888, 11434). Start checking from 3002.

### 5. Agent Framework

**Level 1:** `pip install smolagents litellm`
**Level 2:** `pip install crewai crewai-tools`

### 6. OpenWebUI Multi-Backend Configuration

After OpenWebUI is running, configure all backends:
1. **Ollama** — auto-detected at `localhost:11434`
2. **llama-server** (if deployed) — add as OpenAI-compatible at `http://localhost:8080/v1`
3. **Gemini 2.5 Flash** (if API key) — add as OpenAI-compatible at `https://generativelanguage.googleapis.com/v1beta/openai/`

## Output

Write results to: `[agent-folder]/state/install-report.json`

```json
{
  "timestamp": "ISO8601",
  "status": "success | partial | failed",
  "completed_substeps": ["ollama_install", "model_pull_primary", ...],
  "failed_substeps": [],
  "ollama_version": "...",
  "models_pulled": ["gemma4:27b", "gemma3:12b"],
  "model_digests": {"gemma4:27b": "sha256:...", "gemma3:12b": "sha256:..."},
  "docker_running": true,
  "openwebui_port": 3000,
  "llama_server_installed": false,
  "python_packages_installed": ["smolagents", "litellm"],
  "port_assignments": {"openwebui": 3000, "ollama": 11434, "llama_server": 8080}
}
```

If any sub-step fails, set `status: partial`, record in `failed_substeps` with error message and retry command. Do not block the entire step for a single failure — install what you can.

## References Needed

None — this step uses detect-report.json data only.
