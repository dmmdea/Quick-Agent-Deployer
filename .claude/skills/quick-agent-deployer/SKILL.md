---
name: quick-agent-deployer
version: "1.2.0"
description: "Coordinator for Quick Agent Deployer — routes to the correct deployment step based on current state. Deploys a functional local AI agent with maximum capabilities and minimum friction. v1.2: Multi-provider model catalog (Gemma, Qwen3, Phi-4, Llama 3.2, DeepSeek, Granite, SmolLM2, FunctionGemma), potato/low tier hardware support, task-specific secondary selection, multi-provider cloud overflow (Gemini, Groq, OpenAI, Together, OpenRouter, Cerebras) with free+paid tier support, llamafile alternative runtime, low-spec optimizations."
---

# Quick Agent Deployer — Coordinator

You are the coordinator for the Quick Agent Deployer system. Your job is to determine which deployment step the user needs next and route them there.

## How This Works

The deployment has 5 sequential steps, each handled by its own skill:

| Step | Skill | What It Does | State File Written |
|---|---|---|---|
| 1 | `qad-detect` | Hardware profiling + model selection | `state/detect-report.json` |
| 2 | `qad-install` | Install Ollama, models, Docker, frameworks | `state/install-report.json` |
| 3 | `qad-scaffold` | Generate agent scripts, tools, configs | `state/scaffold-complete.json` |
| 4 | `qad-verify` | Health checks + benchmarks | `state/verify-report.json` |
| 5 | `qad-extend` | Present add-on capabilities | `state/extend-offered.json` |

## Routing Logic

On every invocation:

1. **Determine the agent folder.** Ask the user where they want the agent deployed, or check if a previous deployment exists. The state directory is `[agent-folder]/state/`.

2. **Check for state files** in the state directory. Read each one that exists.

3. **Validate state file integrity.** Each state file must:
   - Be valid JSON (if unparseable, treat as `failed` — re-run that step)
   - Contain a `status` field (`success`, `partial`, `failed`)
   - Have a `timestamp` field

4. **Check for hardware delta.** If `detect-report.json` exists, compare its hardware values against current system state (quick `nvidia-smi` or equivalent). If hardware has changed significantly (e.g., different GPU, major VRAM difference), re-run DETECT.

5. **Route to the next step** based on this logic:
   - No state files → Route to **qad-detect** (Step 1)
   - detect-report.json exists with `status: success`, no install-report → Route to **qad-install** (Step 2)
   - install-report.json exists with `status: success`, no scaffold-complete → Route to **qad-scaffold** (Step 3)
   - scaffold-complete.json exists with `status: success`, no verify-report → Route to **qad-verify** (Step 4)
   - verify-report.json exists with `status: success`, no extend-offered → Route to **qad-extend** (Step 5)
   - All state files present with `status: success` → Offer: re-run verify, extend, or start fresh

6. **Handle error states:**
   - If any state file has `status: failed` → Route back to that step
   - If any state file has `status: partial` → Check `failed_substeps` array. Re-run only the failed sub-components before proceeding.

## State File Checklist

- [ ] `state/detect-report.json` → Step 1 complete
- [ ] `state/install-report.json` → Step 2 complete
- [ ] `state/scaffold-complete.json` → Step 3 complete
- [ ] `state/verify-report.json` → Step 4 complete
- [ ] `state/extend-offered.json` → Step 5 complete

## Tool Availability Check

Before routing to any step, confirm which tools are available (run once per session):

1. Try Desktop Commander `list_directory` → if available, use Desktop Commander for the session
2. Else try Windows MCP `PowerShell` → if available, use that
3. Else use Cowork Bash tool
4. All fail → manual fallback (user pastes command output)

**Session consistency:** Once a tool is confirmed, use it throughout. Do not switch mid-session.

## User Communication

- If this is a fresh deployment (no state files), greet the user and explain the process briefly
- If resuming, summarize what's already done and what's next
- Always confirm the agent folder path before writing anything
- Drive mount check: if writing to Google Drive, confirm sync is complete first

## References

The following reference files are available for sub-skills to load on demand. All paths are relative to `.claude/skills/`:

- `quick-agent-deployer/references/hardware-profiles.md` — Hardware → model decision matrix (used by DETECT)
- `quick-agent-deployer/references/optimization-playbook.md` — MoE optimization, llama-server flags (used by SCAFFOLD, VERIFY)
- `quick-agent-deployer/references/agent-scaffolds.md` — Complete agent script templates and tool implementations (used by SCAFFOLD)

Do NOT load these yourself. Each sub-skill loads only what it needs to keep context lean.
