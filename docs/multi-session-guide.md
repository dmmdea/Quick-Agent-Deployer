# Quick Agent Deployer — Multi-Session Implementation Guide (v1.1)

How to run the v1.1 Playbook across multiple Cowork/Claude sessions while maintaining context and output quality.

---

## The Problem

The playbook is ~14K tokens of dense, sequential instruction plus three external reference files. A single session can't hold it all and still have working room for execution. Steps are also tightly coupled — SCAFFOLD depends on DETECT results, VERIFY depends on everything before it. If context drops, output quality degrades silently.

---

## Strategy Overview: Two Approaches (Combinable)

### Approach A — "Skill-ify the Playbook" (Recommended)

Convert each playbook step into a Cowork skill. Each skill loads only the instructions it needs, reads prior outputs from disk, and writes its own outputs for the next step.

**Why this wins:**
- Skills are loaded on-demand — only the relevant ~2-4K tokens enter context per step
- State passes through files on disk, not conversation memory
- Each session starts clean with full context budget available for execution
- Reusable across deployments — run the same skill for different users/machines

### Approach B — "Handoff File Protocol"

Keep the playbook as-is, but define a structured handoff file that each session writes and the next session reads. Simpler to set up, but requires the operator to manually prime each session.

**Why this works when skills are overkill:**
- No skill authoring overhead
- Good for one-off deployments or iterating on the playbook itself
- The handoff file acts as compressed, structured context

### Recommended: A for production use, B for prototyping/iteration, or combine both.

---

## Approach A — Skill-Based Session Architecture

### Skill Breakdown

Create 5 skills, one per playbook step, plus a coordinator:

```
.claude/skills/
├── quick-agent-deployer/
│   ├── SKILL.md              # Coordinator — routes to the right step
│   ├── references/
│   │   ├── hardware-profiles.md
│   │   ├── optimization-playbook.md
│   │   └── agent-scaffolds.md
│   └── state/                # Shared state directory
│       └── (written at runtime)
├── qad-detect/
│   ├── SKILL.md              # Step 1: DETECT instructions only
│   └── (reads: nothing / writes: state/detect-report.json)
├── qad-install/
│   ├── SKILL.md              # Step 2: INSTALL instructions only
│   └── (reads: state/detect-report.json / writes: state/install-report.json)
├── qad-scaffold/
│   ├── SKILL.md              # Step 3: SCAFFOLD instructions only
│   └── (reads: detect + install reports / writes: all agent files)
├── qad-verify/
│   ├── SKILL.md              # Step 4: VERIFY instructions only
│   └── (reads: all prior state / writes: state/verify-report.json)
└── qad-extend/
    ├── SKILL.md              # Step 5: EXTEND instructions only
    └── (reads: verify report / writes: extension menu)
```

### State File Format

Each step writes a structured JSON state file that the next step reads:

```json
// state/detect-report.json (written by qad-detect)
{
  "timestamp": "2026-04-07T14:30:00Z",
  "os": "Windows 11",
  "cpu": "AMD Ryzen 9 7950X",
  "cpu_cores_physical": 16,
  "ram_total_gb": 64,
  "ram_available_gb": 52,
  "gpu_model": "NVIDIA RTX 4070 Ti Super",
  "gpu_vram_total_gb": 16,
  "gpu_vram_used_gb": 1.2,
  "gpu_cuda_version": "12.4",
  "disk_free_gb": 450,
  "docker_installed": true,
  "docker_version": "24.0.7",
  "ollama_installed": true,
  "ollama_version": "0.6.2",
  "ollama_existing_models": ["gemma3:12b"],
  "python_version": "3.11.5",
  "port_conflicts": [],
  "hardware_profile": "NVIDIA 12-16GB, 32GB+ RAM",
  "recommended_level": 2,
  "recommended_primary": "gemma4:27b",
  "recommended_secondary": "gemma3:12b",
  "recommended_stretch": "gemma4:31b",
  "model_digests": {
    "gemma4:27b": "sha256:abc123...",
    "gemma3:12b": "sha256:def456..."
  },
  "user_technical_level": "technical",
  "level_signals": ["mentioned CrewAI", "described multi-agent workflow"],
  "status": "success"
}
```

> **Schema note:** This example shows an NVIDIA discrete GPU profile. The schema must accommodate ALL hardware variants from the playbook's Hardware Matrix — including CPU-only (no GPU fields), Apple Silicon / AMD APU / Jetson unified memory systems (where VRAM/RAM distinction doesn't apply — use `memory_unified: true` and `memory_total_gb` instead of separate gpu_vram fields), and multi-GPU setups. The `status` field (`success`, `partial`, `failed`) enables error recovery between steps (see Error Recovery below).

```json
// Example: Apple Silicon unified memory variant
{
  "timestamp": "2026-04-07T14:30:00Z",
  "os": "macOS Sonoma",
  "cpu": "Apple M3 Pro",
  "cpu_cores_physical": 12,
  "ram_total_gb": 36,
  "ram_available_gb": 28,
  "memory_unified": true,
  "gpu_model": "Apple M3 Pro (integrated)",
  "gpu_metal_supported": true,
  "disk_free_gb": 200,
  "hardware_profile": "Apple M, 36GB",
  "recommended_primary": "gemma3:12b",
  "recommended_secondary": "gemma4:e4b",
  "recommended_stretch": "gemma4:27b",
  "status": "success"
}
```

### How Each Skill SKILL.md Should Be Structured

Each skill's SKILL.md should follow this pattern:

```markdown
---
name: qad-detect
description: "Step 1 of Quick Agent Deployer: hardware profiling and model selection."
---

# QAD Step 1: DETECT

## What This Step Does
[2-3 sentence summary]

## Pre-Conditions
- Tool availability confirmed (Desktop Commander > Windows MCP > Bash > Manual)
- No prior state files required

## Instructions
[Paste ONLY Section 3 from the playbook — ~3K tokens]

## Output
Write results to: `[agent-folder]/state/detect-report.json`
Present the hardware report to the user (Section 3.4 format).

## References Needed
If stretch/reach models are in play, read:
`references/hardware-profiles.md` for the decision matrix.
```

**Key design principle:** Each skill loads only its own section of the playbook (~2-4K tokens) plus reads only the reference files it actually needs for that step. DETECT needs hardware-profiles.md. SCAFFOLD needs agent-scaffolds.md. VERIFY needs nothing extra. This keeps context lean.

### Session Flow

```
Session 1: "Deploy a local agent"
  → Coordinator skill triggers
  → Detects no state files → routes to qad-detect
  → DETECT runs, writes detect-report.json
  → If user says "go" → routes to qad-install in same session
  → INSTALL runs, writes install-report.json
  → Session ends (natural pause while things download)

Session 2: "Continue agent setup"
  → Coordinator reads state/ directory
  → Finds detect + install reports, no scaffold yet
  → Routes to qad-scaffold
  → SCAFFOLD reads prior state, generates all files
  → Routes to qad-verify
  → VERIFY runs health checks, writes verify-report.json

Session 3: (optional) "What else can I add?"
  → Coordinator finds verify-report → routes to qad-extend
  → EXTEND presents the capability menu
```

### Coordinator Skill Logic

The coordinator SKILL.md should contain:

```markdown
## Routing Logic

1. Check for state files in [agent-folder]/state/
2. Find the latest completed step
3. Route to the next uncompleted step
4. If all steps complete, offer: re-run verify, extend, or start fresh

## State File Checklist
- [ ] detect-report.json → Step 1 complete
- [ ] install-report.json → Step 2 complete  
- [ ] scaffold-complete.json → Step 3 complete
- [ ] verify-report.json → Step 4 complete
- [ ] extend-offered.json → Step 5 complete
```

---

### Error Recovery Between Steps

Each state file includes a `status` field with one of three values:

| Status | Meaning | Next Step Behavior |
|---|---|---|
| `success` | Step completed fully | Proceed to next step normally |
| `partial` | Step partially completed (e.g., Ollama installed but Docker failed) | Re-run only the failed sub-components of that step. The state file includes a `completed_substeps` array and a `failed_substeps` array to identify what needs retrying. |
| `failed` | Step failed entirely | Route back to that step. Do not proceed. |

**Validation protocol:** Each step MUST validate the prior step's output before starting work:

1. Check that the prior state file exists
2. Check that `status` is `success` (or `partial` with acceptable substeps completed)
3. If `status` is `failed` → inform user, route back to the failed step
4. If `status` is `partial` → check if the completed substeps are sufficient for this step, or re-run the failed ones first

**Hardware delta detection:** If the coordinator detects that hardware has changed since the last DETECT run (e.g., user plugged in an eGPU, or VRAM availability changed significantly), it should re-run DETECT before proceeding. Compare current `nvidia-smi` / system info against `detect-report.json` values.

**Corrupted state files:** If a state file cannot be parsed as valid JSON, treat it as `failed` and re-run that step. Never proceed on corrupted state.

Example state file with error recovery fields:
```json
{
  "timestamp": "2026-04-07T15:00:00Z",
  "step": "install",
  "status": "partial",
  "completed_substeps": ["ollama_install", "model_pull_primary", "model_pull_secondary"],
  "failed_substeps": [
    {
      "name": "docker_install",
      "error": "Docker daemon not running — user needs to start Docker Desktop",
      "retry_command": "docker info"
    }
  ],
  "models_pulled": ["gemma4:27b", "gemma3:12b"],
  "ollama_version": "0.6.2"
}
```

---

## Approach B — Handoff File Protocol

For when you want to run the playbook manually across sessions without building skills.

### The Handoff File

At the end of each session, write a structured handoff file:

```markdown
# QAD Session Handoff — [timestamp]

## Completed Steps
- [x] DETECT (Session 1, 2026-04-07)
- [x] INSTALL (Session 1, 2026-04-07)
- [ ] SCAFFOLD
- [ ] VERIFY
- [ ] EXTEND

## Hardware Profile (from DETECT)
- OS: Windows 11
- GPU: RTX 4070 Ti Super (16GB VRAM, 1.2GB used)
- RAM: 64GB (52GB available)
- CPU: Ryzen 9 7950X (16 physical cores)
- Profile: "NVIDIA 12-16GB, 32GB+ RAM"

## Decisions Made
- Level: 2 (CrewAI) — user described multi-agent research workflow
- Primary: gemma4:27b via Ollama
- Secondary: gemma3:12b via Ollama
- Stretch: gemma4:31b via llama-server (user interested)
- Gemini: skipped (no API key)
- User profile: Technical

## Install Status
- Ollama: was already installed, v0.6.2
- Models pulled: gemma4:27b (new), gemma3:12b (existed)
- Docker: running, OpenWebUI deployed at :3000
- Python: 3.11.5, crewai + crewai-tools installed
- llama-server: not yet (stretch model not deployed yet)

## Next Step
SCAFFOLD — generate crew.py, agent-config.json, tools/, memory hub.
Reference needed: agent-scaffolds.md (Section 11).

## Open Questions / User Preferences
- User wants the crew focused on "research → analysis → report writing"
- Wants output files in D:\My Drive\AI Ecosystem\Agents\ResearchCrew\
```

### Session Start Protocol

At the start of each new session, paste or reference:

1. The handoff file from the previous session
2. Only the playbook section for the current step
3. Any reference files needed for that step

**Example prompt for Session 2:**
> "Continue Quick Agent Deployer. Here's the handoff from last session: [paste handoff]. We're on Step 3: SCAFFOLD. The playbook section and agent scaffolds reference are at [path]. Generate the crew."

### Handoff File Template

Use this template at the end of every session. Copy it, fill in the fields, save as `QAD-handoff-[date].md`:

```markdown
# QAD Session Handoff — [YYYY-MM-DD HH:MM]

## Session Number
[N]

## Completed Steps
- [ ] DETECT  (Session __, date: ____)
- [ ] INSTALL (Session __, date: ____)
- [ ] SCAFFOLD (Session __, date: ____)
- [ ] VERIFY  (Session __, date: ____)
- [ ] EXTEND  (Session __, date: ____)

## Hardware Profile (from DETECT)
- OS: ____
- GPU: ____ (____GB VRAM, ____GB used)
- RAM: ____GB (____GB available)
- CPU: ____ (____ physical cores)
- Memory type: [discrete / unified]
- Profile: "____"

## Decisions Made
- Level: [1 / 2] — reason: ____
- Primary model: ____ via [Ollama / llama-server]
- Secondary model: ____ via [Ollama]
- Stretch model: [____ / skipped] — reason: ____
- Gemini: [configured / skipped] — reason: ____
- User profile: [Technical / Semi-technical / Non-technical]

## Install Status
- Ollama: [installed / was already installed], version: ____
- Models pulled: ____
- Docker: [running / not installed / skipped]
- OpenWebUI: [deployed at :____ / skipped]
- Python: ____, packages: ____
- llama-server: [deployed / not needed / skipped]

## Next Step
[STEP NAME] — [brief description of what to do next]
Reference(s) needed: [list playbook sections and reference files]

## Open Questions / User Preferences
- [Capture any user-stated goals, constraints, or preferences here]
- [Note any decisions deferred to a future session]

## Errors or Partial Completions
- [List anything that failed or was skipped, with the error or reason]
```

### Session Capture Checklist

At the end of every session, verify the handoff file captures:
- [ ] All decisions made (model, level, ports, paths)
- [ ] Any errors encountered and their resolution status
- [ ] User preferences and goals stated during the session
- [ ] The exact next step and what references it needs
- [ ] Any deferred work or open questions

---

## Context Budget Analysis

Here's why splitting matters — token estimates per step (measured from actual skill files as of v1.1):

| Component | Tokens (Measured) | When Needed |
|-----------|-------------------|-------------|
| Full playbook | ~14,800 | Never load all at once |
| qad-detect SKILL.md | ~1,480 | Step 1 only |
| qad-install SKILL.md | ~770 | Step 2 only |
| qad-scaffold SKILL.md | ~790 | Step 3 only |
| qad-verify SKILL.md | ~760 | Step 4 only |
| qad-extend SKILL.md | ~600 | Step 5 only |
| Coordinator SKILL.md | ~850 | Session routing |
| hardware-profiles.md (reference) | ~1,380 | Steps 1, 3 |
| optimization-playbook.md (reference) | ~1,400 | Steps 3, 4 (stretch only) |
| agent-scaffolds.md (reference) | ~2,950 | Step 3 only |
| State / handoff file | ~500 | Every step after 1 |

**Per-session budget with skills:** The heaviest session is SCAFFOLD (~790 skill + ~2,950 agent-scaffolds ref + ~500 state = ~4,240 tokens). Most sessions are ~1,500–2,500 tokens of instruction + ~500 state. That leaves the vast majority of context for actual execution, tool outputs, and conversation.

**Without splitting:** 14,800+ tokens of instruction before you even start working. Hardware probe output, model selection reasoning, and user conversation quickly push you toward context limits, and the model starts dropping details from the playbook's later sections.

---

## Quality Maintenance Tips

### 1. Anchor Decisions in State Files, Not Memory
Every decision (model choice, level selection, port assignments) must be written to a state file. Never rely on the model "remembering" from a prior session. State files are ground truth.

### 2. Reference Files Load On-Demand
The three reference files (hardware-profiles.md, optimization-playbook.md, agent-scaffolds.md) should only be read by the step that needs them. DETECT reads hardware-profiles. SCAFFOLD reads agent-scaffolds. VERIFY reads neither. This prevents context bloat.

### 3. Verify Before Proceeding
Each step should validate the prior step's output before starting work. INSTALL should re-check that detect-report.json exists and makes sense. SCAFFOLD should confirm models are actually pulled. This catches stale or corrupted state.

### 4. Keep the Playbook as the Source of Truth
Don't duplicate playbook content into state files. State files capture *decisions and results*. The playbook captures *how to make decisions and what to do*. If the playbook is updated, skills automatically pick up changes on next run.

### 5. Use the Cheat Sheet as a Session Recovery Aid
The CHEATSHEET.md generated in Step 3 doubles as a quick-reference for any future session that needs to troubleshoot or extend the deployment without re-reading the full playbook.

---

## Recommended Next Steps

1. **Create the state file schema** — formalize the JSON format for each step's output
2. **Extract playbook sections into individual skill SKILL.md files** — one per step
3. **Build the coordinator skill** — reads state directory, routes to next step
4. **Test with a real deployment** — run through all 5 steps across 2-3 sessions, validate that state handoff works cleanly
5. **Iterate** — the first run will reveal which state fields are missing or which instructions need more context when isolated from the full playbook
