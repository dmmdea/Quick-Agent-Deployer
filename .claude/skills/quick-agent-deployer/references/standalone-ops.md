# Standalone Operations

These operations can be triggered at any point — during deployment, after deployment, or in a fresh session with an existing QAD deployment. They are non-destructive and include rollback.

**Trigger phrases:**
- Model Swap: "change model" / "swap model" / "switch to {model}" / "use {model} instead" / "update executor" / "update reasoner"
- Mode Swap: "switch to guest mode" / "switch to primary" / "change mode" / "another agent was installed" / "I removed Zora"

---

## Model Swap

The user can change the executor or reasoner model at any point. Never breaks the running agent — rollback to previous model if verification fails.

### Procedure

**Step 1: Read current state.**
Load `agent-config.json` (or detect-report if pre-scaffold). Identify current executor and reasoner models.

**Step 2: Validate the new model.**
- Check VRAM budget: will the new model fit? Factor in KV cache overhead.
- If the model is larger than available VRAM, warn clearly: "This model requires {X}GB but you have {Y}GB free. It will partially offload to CPU (~{Z} tok/s). Proceed?"
- If the model is a different family/architecture, note any known compatibility issues.

**Step 3: Pull the model** (if not already present).
Use background launch + polling strategy (see coordinator). Skip pull if model already in `ollama list`.

**Step 4: Update configuration.**

*Executor changed:*
- Update `agent-config.json` → `model_routing.executor.model`
- For CrewAI: update model strings in `agents.yaml` (`ollama/{new_model}`)
- For SmolAgents: update model string in `agent.py` / `agent-config.json` (`ollama_chat/{new_model}`)
- No service restart needed (Ollama loads models on demand)

*Reasoner changed:*
- Update `agent-config.json` → `model_routing.reasoner.model`
- If llama-swap is in use → update the llama-swap config entry:
  - **Guest mode:** append new entry, keep old until confirmed working, then offer to remove old entry
  - **Primary mode:** replace the QAD-managed entry in the YAML
  - Back up config before modifying: `cp {config_path} {config_path}.bak.{timestamp}`
  - Validate YAML syntax before writing
  - Restart llama-swap service (or reload config if hot-reload supported)

**Model string normalization (must get this right):**
- CrewAI: `ollama/{model}` (e.g., `ollama/qwen3:14b`)
- SmolAgents: `ollama_chat/{model}` (e.g., `ollama_chat/qwen3:14b`)
- LangGraph: `ChatOllama(model="{model}")` → just update the model name string

**Step 5: Restart affected services.**
- Reasoner change: restart llama-swap (`systemctl --user restart qad-{name}-llama-swap`)
- Executor change: no restart needed

**Step 6: Quick verification.**
Run inference benchmark on the new model. Report tok/s. Run `python agent.py --health` (or `crew.py --health`) to confirm the agent works.

**Step 7: Rollback if verification fails.**
- Restore the backed-up config files
- Restart services with the old model
- Report the failure clearly

**Step 8: Update state files.**
Write the model change as a new event to detect-report.json and scaffold-complete.json:
```json
{"step": "model_swap_executor", "started": "ISO8601", "completed": "ISO8601", "result": "success", "from": "old_model", "to": "new_model"}
```

---

## Mode Swap: Primary ↔ Guest

The user can switch deployment modes at any point. Useful when a new agent is installed on a previously blank machine, or when an existing agent is removed.

### Primary → Guest Procedure

**Trigger:** "Another agent was installed" / "I just set up Zora" / "switch to guest mode"

1. **Re-run DISCOVER scan.** Detect the newly-installed agent(s) and services (read `references/phase-discover.md` for full discovery procedure).

2. **Identify conflicts.** Check if QAD is currently using any ports, directories, or configs that now conflict with the new agent.

3. **Present migration plan:**
   - Ports that need to move (if QAD claimed a port the new agent now needs)
   - Config entries that need to become additive-only (e.g., llama-swap YAML that QAD previously owned outright)
   - Directories: usually no change (QAD should already have its own directory)

4. **Apply changes** after user confirms:
   - Remap conflicting ports → update `agent-config.json`, service unit files, and port registry
   - Back up any shared configs before switching to additive-only mode
   - Update `no_write_zones` in discover-report.json
   - Update `mode` field in all state files

5. **Verify.** Run cross-contamination audit (Phase 4 VERIFY). Confirm:
   - New agent is healthy
   - QAD agent is still healthy
   - No port conflicts

6. **Update registries.** Update `~/qad-agents/.registry.toml` and `~/qad-agents/.ports.json` to reflect the new mode.

### Guest → Primary Procedure

**Trigger:** "I removed Zora" / "the other agent is gone" / "switch to primary"

1. **Re-run DISCOVER scan.** Confirm the previous host agent is truly gone (no process, no ports, no directory).

2. **Present ownership plan:**
   - Services QAD can now own outright (llama-swap config, Ollama flags, etc.)
   - Ports QAD can reclaim if desired
   - Config files QAD can now manage directly instead of append-only

3. **Apply changes** after user confirms:
   - Clear `no_write_zones` in discover-report.json
   - Update `mode` field in all state files
   - Optionally consolidate: move QAD from `~/qad-agents/{name}/` to a user-preferred location

4. **Verify.** Run health checks on all QAD services.

5. **Update registries.** Update `~/qad-agents/.registry.toml` and `~/qad-agents/.ports.json`.

---

## KV Cache Swap (Context Expansion)

The user can change the KV cache quantization type at any point. Each change is revertible.

**Trigger:** "expand context" / "more context" / "switch to q4_0" / "try tq3_0" / "revert KV cache"

### q8_0 ↔ q4_0

Safe, standard swap. q4_0 gives ~4x context expansion with a modest quality tradeoff.

1. Update llama-swap config entry: change `--cache-type-k` and `--cache-type-v` values
2. Back up config before modifying
3. Recalculate context size (q4_0 allows larger ctx than q8_0 with same VRAM budget)
4. Restart llama-swap service
5. Run sanity check: send a multi-step reasoning prompt and a code generation prompt
6. Report: "q4_0 active. Context expanded to ~{N}K tokens. Sanity check passed/failed."
7. If user reports quality issues: offer to revert to q8_0

### → tq3_0 (Experimental — mandatory quality gate)

**⚠️ This requires a llama.cpp fork that supports TurboQuant. Not in mainline llama.cpp.**

1. Verify user has a supporting fork: attempt to set the flag, check for errors
2. If build doesn't support it: stop, explain, suggest q4_0 instead
3. Run mandatory quality gate (see Phase 2 phase-install.md for full procedure)
4. Gate determines: APPROVED / WARN (user decides) / AUTO-REVERT
5. Log result in state file with all test outputs

### Revert to Previous

1. Restore backed-up config
2. Restart llama-swap service
3. Update agent-config.json to reflect the reverted KV cache type
4. Run quick benchmark to confirm recovery
