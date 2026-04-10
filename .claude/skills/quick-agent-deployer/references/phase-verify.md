# Phase 4: VERIFY

## Purpose

Automated health checks, inference benchmarks, tool dry-runs, and — new in v2 — cross-contamination audit. Every failure includes the exact fix command.

## Pre-Conditions

- All prior state files exist with `status: success`
- Validate agent script exists at expected path

## Instructions

### 4a. Health Check Sequence

| Check | How | Pass | Fail Action |
|---|---|---|---|
| Ollama responding | `curl localhost:11434/api/tags` | ✅ | `ollama serve` or `systemctl --user start ollama` |
| Executor model loaded | `ollama list` includes tag | ✅ | `ollama pull {tag}` |
| Reasoner model available | `curl localhost:{llama_swap_port}/health` or `ollama list` | ✅ | Check llama-swap service |
| llama-swap responding (if used) | `curl localhost:{port}/v1/models` | ✅ | `systemctl --user restart qad-{name}-llama-swap` |
| OpenWebUI at configured port | `curl localhost:{port}` | ✅ | Docker run command with all env vars |
| Agent script runs | `python agent.py --health` (or crew.py) | ✅ | Specific error + fix |
| Memory hub readable | Read `memory/hub.md` | ✅ | Permission fix command |
| Tool dry-run (each tool) | Execute with safe test input | ✅ per tool / ⏭️ if optional | Specific fix per tool or skip |
| Service persistence | Check QAD services survived 5s | ✅ | Fix daemon config + re-enable |
| Port conflicts | Probe all QAD-assigned ports | ✅ | Remap + update config |

Optional tools (SearXNG, ChromaDB, Gemini): show ⏭️ (skipped), not ❌ (failed).

### 4b. Inference Benchmark

Warm up the Reasoner model first (send a dummy request, wait for load — up to 300s for large models). Then benchmark:

```
🧪 INFERENCE BENCHMARK
   Executor ({model} via Ollama):
     Generation: {N} tok/s | Prefill: {N} tok/s | [{status}]
   Reasoner ({model} via llama-swap, {kv_cache} KV cache):
     Generation: {N} tok/s | Prefill: {N} tok/s | Context: {N}K tokens | [{status}]
   Cloud Fallback (Gemini 2.5 Flash):
     [✅ API key valid / ⏭️ Not configured — optional]
```

**Thresholds:**
- Executor < 5 tok/s → suggest lighter executor model
- Reasoner < 3 tok/s → check optimization flags in `references/optimization-playbook.md`

### 4c. Cross-Contamination Audit (Guest Mode — CRITICAL)

This is the most important new check in v2. A failure here is a critical failure — do not print "agent ready."

1. **File boundary check:** Verify NO files were written outside `~/qad-agents/{name}/`. Compare generated file list from scaffold-complete.json against actual filesystem.

2. **Existing agent health check:** For every agent detected in DISCOVER, re-verify it's still healthy:
   - Zora: `curl localhost:8070/health` (or its health endpoint)
   - Other agents: port + process checks

3. **Shared config integrity:** If llama-swap config was appended to:
   - Verify backup file exists at `{config_path}.bak.{timestamp}`
   - Verify original entries are still present and unchanged
   - Verify llama-swap is still serving original models correctly

4. **Port conflict recheck:** Verify no QAD service is squatting on a port belonging to an existing agent.

```
🛡️ CROSS-CONTAMINATION AUDIT
   File boundary:     ✅ All QAD files within ~/qad-agents/{name}/
   Existing agents:   ✅ Zora v0.11.0 still healthy on :8070
   Shared configs:    ✅ llama-swap backup intact, original entries preserved
   Port isolation:    ✅ No conflicts detected
```

If ANY cross-contamination check fails → critical failure. Present issue and remediation steps. Do not mark deployment complete.

### 4d. Final Summary

Only print this if ALL critical checks passed:

```
✅ Your agent is ready.

   Chat UI:    http://localhost:{openwebui_port}
   Agent CLI:  cd ~/qad-agents/{name}/ && python agent.py
   API:        http://localhost:{api_port}/v1/chat/completions

   Model routing: executor ({model}) → reasoner ({model}) → cloud (optional)
   Memory:        ~/qad-agents/{name}/memory/hub.md
   Cheat sheet:   ~/qad-agents/{name}/CHEATSHEET.md
```

## Output

Write to: `[agent-folder]/state/verify-report.json`

```json
{
  "timestamp": "ISO8601",
  "status": "success | partial | failed",
  "mode": "primary | guest",
  "events": [],
  "data": {
    "checks": {
      "ollama": {"pass": true},
      "executor_model": {"pass": true, "tok_s": 22.1},
      "reasoner_model": {"pass": true, "tok_s": 11.8, "context_k": 8},
      "llama_swap": {"pass": true, "port": 9102},
      "openwebui": {"pass": true, "port": 9101},
      "agent_script": {"pass": true},
      "memory": {"pass": true},
      "tools": {
        "read_file": "pass", "write_file": "pass", "run_python": "pass",
        "shell_command": "pass", "fetch_url": "pass", "escalate": "pass",
        "web_search": "skipped", "search_documents": "skipped", "ask_gemini": "skipped"
      },
      "service_persistence": {"pass": true}
    },
    "cross_contamination": {
      "file_boundary": "pass",
      "existing_agents_healthy": {"zora": "pass"},
      "shared_config_integrity": "pass",
      "port_isolation": "pass"
    },
    "critical_failures": [],
    "warnings": [],
    "agent_ready": true
  }
}
```

## References Needed

If Reasoner benchmark is slow (<3 tok/s), consult `references/optimization-playbook.md` for flag adjustments.
