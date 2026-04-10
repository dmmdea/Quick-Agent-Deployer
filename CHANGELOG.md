# Changelog

## [2.0.0] - 2026-04-10

Complete redesign based on retrospective of 28 deployment errors across 6 categories (see `docs/audits/`).

### Added

- **Phase 0 DISCOVER** (`references/phase-discover.md`) — mandatory environment scan before any installation. Detects existing QAD agents via `~/qad-agents/.registry.toml`, fingerprints 14 agent frameworks/services, inventories running services and ports, runs WSL2 pre-flight checks.
- **Guest mode** — automatic isolation when existing agents are detected: own directory under `~/qad-agents/{name}/`, own port assignments, additive-only writes to shared configs, no mutation of existing agent state.
- **Crash-resumable state** — append-only `events` array in every JSON state file. Resume from last incomplete event, not from scratch.
- **Cross-contamination audit in VERIFY** — file boundary check, existing agent health recheck, shared config integrity check, port conflict recheck.
- **Persistent registries** — `~/qad-agents/.registry.toml` (agent inventory) and `~/qad-agents/.ports.json` (port -> agent mapping).
- **KV cache tiers** — q8_0 default (~2x context), q4_0 standard with sanity check, tq3_0 experimental with 5-test quality gate and auto-revert.
- **Background polling** — long operations use start_process + polling. No script handoff.
- **Standalone operations** (`references/standalone-ops.md`) — model swap, Primary<->Guest mode swap, KV cache swap. Non-destructive, with rollback.
- **Environment signatures** (`references/environment-signatures.md`) — fingerprint database for 14 frameworks/services.
- **Timeout tiers** — defined per operation: model pull (30 min), docker pull (10 min), pip install (5 min), llama-server start (60s), health check (10s).
- **systemd --user services** — daemonization via `~/.config/systemd/user/`, prefixed `qad-{name}-*`. No root.
- **Zora SSE protocol** — Mode B orchestrator: POST /api/task + GET /api/events?task_id={id}.
- **OpenWebUI pipe file** — auto-generated, pre-configured for the agent port.

### Fixed

- **CrewAI tool format** (Category A/C) — plain functions replaced with `@tool` decorated functions (`from crewai.tools import tool`) for CrewAI >= 1.14. BaseTool subclass fallback for < 1.14. Version detected at install.
- **Model string normalization** (Category C) — per-framework: `ollama_chat/model` for SmolAgents, `ollama/model` for CrewAI, `ChatOllama(model=...)` for LangGraph. Wrong format caused silent API failures.
- **Docker `OLLAMA_BASE_URL`** (Category D) — now always included in OpenWebUI docker run command.
- **WSL2 pre-flight checks** (Category B) — IPv6, CUDA ldconfig, nvidia-smi, Docker Desktop, DNS — all verified in DISCOVER before installation.
- **Windows path safety** (Category B) — space-containing paths use script-file pattern, not inline args across shell boundaries.
- **q4_0 KV cache** (Category D) — was blacklisted in v1. Reclassified as standard option with sanity check. tq3_0 added as new experimental tier.
- **Timeout handling** (Category E) — defined timeout tiers for all long operations.
- **Progress visibility** (Category E) — background polling with status output replaces fire-and-forget.

### Changed

- 5 phases -> 6 phases. EXTEND restructured as CONNECT (Phase 5). New Phase 0 DISCOVER added.
- Hardware profiles updated for Gemma 3/4, Qwen3 (0.6B-32B), DeepSeek-R1, Phi-4 Mini, SmolLM2.
- VRAM tier columns: Executor/Reasoner (replacing primary/secondary/stretch).
- SKILL.md restructured as lean coordinator (~250 lines), routing to phase reference files.
- Phase reference files (`references/phase-*.md`) replace `references/steps/step-*.md`.

### Removed

- `references/steps/` directory — all step files replaced by `references/phase-*.md`
- `references/moe-integration-plan.md` — merged into `references/optimization-playbook.md`
- q4_0 KV cache blacklist — reclassified

---

## [1.2.0] - 2026-01-06

- 18+ models from Gemma, Qwen3, Phi-4, Llama 3.2, DeepSeek R1, SmolLM2, Granite
- Potato & low-tier support (sub-1B models, Ollama env var tuning, 2K-4K context)
- Multi-provider cloud overflow: Groq, Gemini, OpenAI, Together, OpenRouter, Cerebras
- llamafile alternative runtime (zero-install single-executable)
- Low-spec optimizations: OLLAMA_KEEP_ALIVE, KV_CACHE_TYPE, speculative decoding
- MoE integration plan: DeepSeek-V2-Lite 15.7B and Qwen3 30B-A3B identified

## [1.1.0] - 2026-01-05

- Initial public release
- 5-phase deployment: DETECT -> INSTALL -> SCAFFOLD -> VERIFY -> EXTEND
- SmolAgents Level 1, CrewAI Level 2
- Ollama + llama-server dual-engine inference
- OpenWebUI interface
- Hardware profiles: VRAM tiers 4GB to 24GB+
