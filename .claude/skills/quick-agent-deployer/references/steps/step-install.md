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

### 2. Ollama Environment Variables (Potato/Low Tier)

**Skip if:** `hardware_tier` in detect-report is `standard` or `high`.

Before pulling models or starting Ollama for inference, set environment variables from `detect-report.json → ollama_env_vars`:

**Linux/macOS (systemd):**
```bash
sudo systemctl edit ollama
# Add under [Service]:
# Environment="OLLAMA_KEEP_ALIVE=0"        # potato: 0, low: 60
# Environment="OLLAMA_NUM_PARALLEL=1"
# Environment="OLLAMA_MAX_LOADED_MODELS=1"
# Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
sudo systemctl restart ollama
```

**macOS (launchd / Homebrew):**
```bash
launchctl setenv OLLAMA_KEEP_ALIVE "0"
launchctl setenv OLLAMA_NUM_PARALLEL "1"
launchctl setenv OLLAMA_MAX_LOADED_MODELS "1"
launchctl setenv OLLAMA_KV_CACHE_TYPE "q8_0"
# Restart Ollama app
```

**Windows (System Environment Variables):**
```powershell
[System.Environment]::SetEnvironmentVariable("OLLAMA_KEEP_ALIVE", "0", "User")
[System.Environment]::SetEnvironmentVariable("OLLAMA_NUM_PARALLEL", "1", "User")
[System.Environment]::SetEnvironmentVariable("OLLAMA_MAX_LOADED_MODELS", "1", "User")
[System.Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
# Restart Ollama from system tray
```

Values come directly from `detect-report.json → ollama_env_vars`. Never hardcode — the detect step already computed the right values per tier.

### 3. Model Pulls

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

### 3b. llamafile Alternative Runtime (Optional)

**Offer when:** User has no admin/root access, corporate-locked machine, or wants zero-install simplicity. Also recommended as fallback if Ollama install fails.

```bash
# Download llamafile binary + model in one executable
wget https://huggingface.co/Mozilla/[MODEL]-llamafile/resolve/main/[MODEL].llamafile
chmod +x [MODEL].llamafile
./[MODEL].llamafile --server --port 8080
# Expected: "llama server listening at http://0.0.0.0:8080"
```

**Windows:**
```powershell
# Rename to .exe and run
Invoke-WebRequest -Uri "https://huggingface.co/Mozilla/[MODEL]-llamafile/resolve/main/[MODEL].llamafile" -OutFile "$env:USERPROFILE\[MODEL].exe"
& "$env:USERPROFILE\[MODEL].exe" --server --port 8080
```

llamafile serves an OpenAI-compatible API. Configure as llama-server endpoint in agent-config.json. Record in install-report as `llamafile_installed: true`.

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

### 6. Cloud Provider API Verification (If Configured)

**Skip if:** No `cloud_providers` in detect-report.

For each provider in `detect-report.json → cloud_providers`, verify the API key works with a minimal test call:

```bash
# Example for the recommended provider (from detect-report → recommended_cloud_provider):
python -c "import litellm; print(litellm.completion(model='[PROVIDER_MODEL]', messages=[{'role':'user','content':'hi'}], api_key='[KEY]').choices[0].message.content[:20])"
# Expected: any short text response = key is valid
```

**On failure:** Mark provider as `"verified": false` in install-report. Don't block — the agent fallback chain handles missing providers gracefully.

### 7. OpenWebUI Multi-Backend Configuration

After OpenWebUI is running, configure all backends:
1. **Ollama** — auto-detected at `localhost:11434`
2. **llama-server** (if deployed) — add as OpenAI-compatible at `http://localhost:8080/v1`
3. **llamafile** (if deployed) — add as OpenAI-compatible at `http://localhost:8080/v1` (same API as llama-server)
4. **Cloud providers** (if any configured) — for each provider in `cloud_providers`, add as OpenAI-compatible endpoint using the provider's base URL. Only configure providers that passed API verification in Step 6.

**Provider base URLs for OpenWebUI:**

| Provider | Base URL |
|---|---|
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| Groq | `https://api.groq.com/openai/v1` |
| OpenAI | `https://api.openai.com/v1` |
| Together | `https://api.together.xyz/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| Cerebras | `https://api.cerebras.ai/v1` |

Only add the **recommended provider** (from detect-report → `recommended_cloud_provider`) by default. Other configured providers are available via the agent script's LiteLLM Router but don't need individual OpenWebUI entries unless the user requests them.

## Output

Write results to: `[agent-folder]/state/install-report.json`

```json
{
  "timestamp": "ISO8601",
  "status": "success | partial | failed",
  "completed_substeps": ["ollama_install", "ollama_env_vars", "model_pull_primary", "model_pull_secondary", "cloud_api_verify", ...],
  "failed_substeps": [],
  "ollama_version": "...",
  "ollama_env_vars_set": {"OLLAMA_KEEP_ALIVE": "0", "OLLAMA_NUM_PARALLEL": "1", "OLLAMA_MAX_LOADED_MODELS": "1", "OLLAMA_KV_CACHE_TYPE": "q8_0"},
  "models_pulled": ["qwen3:1.7b", "functiongemma:270m"],
  "model_digests": {"qwen3:1.7b": "sha256:...", "functiongemma:270m": "sha256:..."},
  "docker_running": true,
  "openwebui_port": 3000,
  "llama_server_installed": false,
  "llamafile_installed": false,
  "cloud_providers_configured": {
    "groq": {"verified": true, "tier": "free"},
    "gemini": {"verified": false, "tier": "free"}
  },
  "recommended_cloud_provider": "groq",
  "python_packages_installed": ["smolagents", "litellm"],
  "port_assignments": {"openwebui": 3000, "ollama": 11434, "llama_server": null, "llamafile": null}
}
```

If any sub-step fails, set `status: partial`, record in `failed_substeps` with error message and retry command. Do not block the entire step for a single failure — install what you can.

## References Needed

None — this step uses detect-report.json data only.
