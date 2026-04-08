# QAD Step 4: VERIFY

## What This Step Does

Runs an automated health check sequence across all deployed components. Every failure includes the exact fix command. Benchmarks inference speed. Validates tools. Reports a clear pass/fail summary.

## Pre-Conditions

- `state/detect-report.json` exists with `status: success`
- `state/install-report.json` exists with `status: success`
- `state/scaffold-complete.json` exists with `status: success`
- Validate: confirm agent script exists at the expected path
- If any prior report is missing or failed → route back to the failed step

## Instructions

### 1. Health Check Sequence

Run each check. Record results. Every failure gets an exact fix command.

| Check | How | Pass | Fail Action |
|---|---|---|---|
| Ollama responding | `curl localhost:11434/api/tags` | ✅ | `ollama serve` or `systemctl start ollama` |
| Ollama env vars (potato/low) | Check `OLLAMA_KEEP_ALIVE`, `OLLAMA_NUM_PARALLEL`, `OLLAMA_MAX_LOADED_MODELS` are set | ✅ | Re-run env var setup from install step |
| Primary model loaded | `ollama list` includes tag | ✅ | `ollama pull [tag]` |
| Secondary model loaded | `ollama list` includes tag | ✅ | `ollama pull [tag]` |
| llamafile responding (if deployed) | `curl localhost:8080/health` | ✅ | Restart llamafile binary |
| llama-server responding (if deployed) | `curl localhost:8080/health` | ✅ | `bash launch-stretch-model.sh` |
| Cloud provider API (if configured) | Test call to `recommended_cloud_provider` | ✅ | Check API key, show provider dashboard URL |
| Cloud fallback chain (if >1 provider) | Test call to each configured provider | ✅ per provider | Mark failed providers, agent skips them |
| OpenWebUI at configured port | `curl localhost:[port]` | ✅ | Docker run command |
| Agent script runs | `python agent.py --health` | ✅ | Specific error + fix |
| Memory hub read/write cycle | Read → write → read → verify | ✅ | Permission fix command |
| Tool dry-run (each tool) | Execute with test input | ✅ per tool | Specific fix per tool |
| Port conflicts | Probe all reserved ports | ✅ | Kill conflicting process or remap |

**Ollama env var verification (potato/low tier only):**
```bash
# Linux/macOS:
printenv | grep OLLAMA_
# Or check systemd override:
systemctl show ollama --property=Environment

# Windows:
[System.Environment]::GetEnvironmentVariable("OLLAMA_KEEP_ALIVE", "User")
```
Compare against `install-report.json → ollama_env_vars_set`. If mismatched, re-apply.

### 2. Inference Benchmark

Quick generation test for each deployed model:

```
🧪 INFERENCE BENCHMARK
   Primary ([model] via Ollama):
     Generation: [N] tok/s    Prefill: [N] tok/s    [✅ Ready / ⚠️ Slow]
   Secondary ([model] via Ollama):
     Generation: [N] tok/s    Prefill: [N] tok/s    [✅ Ready / ⚠️ Slow]
   Stretch ([model] via llama-server):
     Generation: [N] tok/s    Prefill: [N] tok/s    [✅ Ready / ⚠️ Check flags]
```

**Thresholds (tier-aware):**

| Hardware Tier | Acceptable Generation | Warning | Action |
|---|---|---|---|
| Potato | ≥ 0.5 tok/s | < 0.5 tok/s | Suggest even lighter model or llamafile |
| Low | ≥ 2 tok/s | < 2 tok/s | Suggest lighter model or cloud overflow |
| Standard | ≥ 5 tok/s | < 3 tok/s | Check GPU offload, suggest lighter quant |
| High | ≥ 10 tok/s | < 5 tok/s | Check for background GPU usage |
| Stretch (any tier) | ≥ 3 tok/s | < 3 tok/s | Check optimization flags in optimization-playbook.md |

**Potato tier note:** Sub-1B models on CPU-only hardware will be slow. < 1 tok/s is expected and acceptable for models like `gemma3:270m` on weak hardware. Don't alarm the user — frame it as "Your local model handles simple tasks; complex work routes to [cloud provider] automatically."

### 3. Tools Check

Dry-run every tool with a safe test input:

```
🔧 TOOLS CHECK
   ✅ read_file      ✅ write_file     ✅ run_python
   ✅ shell_command   ✅ fetch_url      ✅ memory_read
   ✅ memory_write    ⏭️ web_search (SearXNG not installed — optional)
   ⏭️ search_documents (ChromaDB not installed — optional)
   ✅ ask_cloud (via groq — verified)
```

Optional tools that aren't available get ⏭️ (skipped), not ❌ (failed). `ask_cloud` shows which provider it's using.

### 4. Cloud Overflow Response Test (If Configured)

If `recommended_cloud_provider` is set, run a quick end-to-end test that exercises the actual fallback path the agent will use:

```
☁️ CLOUD OVERFLOW TEST
   Recommended provider: [provider] ([model])
   Test query: "What is 2+2?" → [response in N ms] ✅
   Fallback chain: [provider1] → [provider2] → local secondary
   Rate limiter: [RPM limit] RPM, [RPD limit] RPD ([free/paid] tier)
```

This test is informational — a cloud failure here is a warning (⚠️), not a critical failure. The agent works fully locally without cloud.

### 5. Memory Verification

```
🧠 MEMORY
   ✅ Hub read/write: working
   ✅ Progress file: working
```

### 6. Final Summary

```
Your agent is ready. Open http://localhost:[port] to chat, or run: python agent.py
```

**Potato/low tier addendum:** Also display: "Tip: Complex questions route automatically to [cloud provider] for better results. Your local model handles quick tasks and tool calls."

If any critical check fails, do NOT print the "ready" message. Instead, list the failures with fix commands and offer to re-run verify after the user applies fixes.

## Output

Write results to: `[agent-folder]/state/verify-report.json`

```json
{
  "timestamp": "ISO8601",
  "status": "success | partial | failed",
  "hardware_tier": "low",
  "checks": {
    "ollama": {"pass": true},
    "ollama_env_vars": {"pass": true, "vars_verified": ["OLLAMA_KEEP_ALIVE", "OLLAMA_NUM_PARALLEL"]},
    "primary_model": {"pass": true, "tok_s": 4.2},
    "secondary_model": {"pass": true, "tok_s": 12.1},
    "llamafile": {"pass": false, "reason": "not deployed"},
    "llama_server": {"pass": false, "reason": "not deployed"},
    "cloud_providers": {
      "groq": {"pass": true, "latency_ms": 320, "tier": "free"},
      "gemini": {"pass": false, "reason": "invalid API key"}
    },
    "cloud_overflow_test": {"pass": true, "provider": "groq", "latency_ms": 320},
    "openwebui": {"pass": true, "port": 3000},
    "agent_script": {"pass": true},
    "memory": {"pass": true},
    "tools": {
      "read_file": "pass",
      "write_file": "pass",
      "web_search": "skipped",
      "ask_cloud": "pass"
    }
  },
  "critical_failures": [],
  "warnings": ["gemini API key invalid — removed from fallback chain"],
  "agent_ready": true
}
```

## References Needed

None for standard verification. If stretch model benchmark is slow, consult `quick-agent-deployer/references/optimization-playbook.md` (relative to `.claude/skills/`) for flag adjustments.
