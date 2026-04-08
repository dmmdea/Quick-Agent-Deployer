# Audit Report: Quick Agent Deployer v1.0

**Date:** April 7, 2026
**Scope:** Compare the v1.0 Playbook against the Multi-Session Implementation Guide. Identify errors, inconsistencies, misalignments, gaps, and improvement opportunities.

---

## Executive Summary

The playbook is a strong, comprehensive ~14K-token document that covers end-to-end local AI agent deployment with impressive depth on hardware profiling, dual-engine inference, and MoE optimization. The Implementation Guide is a well-reasoned companion that addresses the playbook's biggest practical problem — it's too large for a single session context window.

However, the project is **incomplete**: the Implementation Guide describes a skill architecture (6 skills, state files, coordinator logic) that was never actually built. The `.claude/skills/` directory under the project is empty. No SKILL.md files, no reference files, no state schemas exist. The Guide is a *plan*, not a *deliverable*.

Beyond the missing implementation, I found **12 substantive issues** across three categories: errors/inconsistencies within and between the documents, gaps where the playbook or guide is silent on things that will break in practice, and improvement opportunities to make the system more robust.

---

## Critical Finding: No Skill Files Were Created

The Implementation Guide (Section "Approach A") specifies this target structure:

```
.claude/skills/
├── quick-agent-deployer/   (coordinator)
├── qad-detect/
├── qad-install/
├── qad-scaffold/
├── qad-verify/
└── qad-extend/
```

**Actual state of `.claude/skills/` under the project:** Empty directory. Zero files.

The Guide's "Recommended Next Steps" section (line 290-295) confirms this — it explicitly lists "Extract playbook sections into individual skill SKILL.md files" as a future task. So the Guide itself acknowledges it's a plan, not a finished product. This is the single biggest gap: the project produced two excellent planning documents but zero executable artifacts.

---

## Category 1: Errors & Inconsistencies

### 1.1 Technical Profile in User Profiling Table (Playbook §3.2)

The playbook says:

> **Technical:** Full hand-holding always + context/rationale for decisions, CLI alternatives, raw config offered

This contradicts the stated philosophy. "Technical" users get "full hand-holding always" — the same as non-technical — plus extras. But the table's framing implies the differentiation is in the *type* of help, not the *amount*. The description for Technical reads like it *removes* hand-holding ("CLI alternatives, raw config offered" sounds like a power-user shortcut mode). The intent is clear from the paragraph below the table ("Hand-holding is never removed for any profile"), but the table itself is misleading on first read.

**Recommendation:** Rewrite the Technical row to lead with "Full guided walkthrough + bonus: CLI alternatives, raw config access, and rationale for every decision."

### 1.2 Implementation Guide State File Example vs. Playbook Model Names

The Guide's example `detect-report.json` (line 97-103) uses:

```json
"recommended_primary": "gemma4:27b",
"recommended_secondary": "gemma3:12b",
"recommended_stretch": "gemma4:31b"
```

This maps to the "NVIDIA 12-16GB, 32GB+ RAM" profile in the playbook's Hardware Matrix (line 731). That's fine for an example, but the Guide doesn't mention that the state file schema needs to handle the **full range** of profiles — including CPU-only, Apple Silicon unified memory, AMD APU, and Jetson. The example implies a NVIDIA-centric default that could bias implementation.

**Recommendation:** Add a note in the Guide that the example is illustrative and the schema must accommodate all hardware profile variants, particularly unified memory systems where VRAM/RAM distinction doesn't apply.

### 1.3 Port Mapping Inconsistency

The playbook lists these port assignments (§3.1 Tier 3):

> 3000 (OpenWebUI), 8080 (llama-server), 11434 (Ollama), 8888 (SearXNG), 3001 (Perplexica)

But in §4.4 Port Conflict Handling:

> If port 3000 is already in use, auto-remap to 3001

This creates a collision with Perplexica's default port (3001). The auto-remap logic doesn't account for the full port reservation list.

**Recommendation:** The auto-remap logic should check against ALL reserved ports (3000, 3001, 8080, 8888, 11434) and pick the next truly free port. Document this explicitly.

### 1.4 SmolAgents Import Inconsistency

Playbook §5.3 shows:

```python
from smolagents import CodeAgent, LiteLLMModel
```

But the recommendation section mentions `LiteLLMRouterModel` for multi-model routing. These are different classes. The code sample uses `LiteLLMModel` (single model), while the description promises multi-model routing with fallback.

**Recommendation:** The code sample should use `LiteLLMRouterModel` or explain that the `LiteLLMModel` shown is simplified and the full implementation is in the agent scaffolds reference.

---

## Category 2: Gaps

### 2.1 Reference Files Don't Exist

The playbook repeatedly references three external files:

- `references/hardware-profiles.md` (§8)
- `references/optimization-playbook.md` (§9)
- `references/agent-scaffolds.md` (§11)

These files are not present in the project directory. The playbook contains inline summaries of what should be in them (Sections 8, 9, and 11), but the actual standalone reference files — which the skill architecture depends on for on-demand loading — were never extracted.

**Impact:** The entire skill-based architecture breaks without these. Each sub-skill (qad-detect, qad-scaffold, etc.) is designed to load only the reference it needs. Without separate files, every skill would need to load the full playbook.

### 2.2 No Error Recovery Between Steps

The Implementation Guide defines a linear state machine: DETECT → INSTALL → VERIFY → SCAFFOLD → EXTEND. But there's no defined behavior for:

- What happens if INSTALL partially fails (e.g., Ollama installs but Docker doesn't)?
- What happens if hardware changes between sessions (e.g., user plugs in an eGPU)?
- What happens if a state file is corrupted or manually edited incorrectly?

The Guide says "Each step should validate the prior step's output before starting work" (Quality Tip #3), but doesn't define what validation failure looks like or how to recover.

**Recommendation:** Define a `status` field in each state file (`success`, `partial`, `failed`) and have each step check the prior step's status. On `partial`, re-run the failed sub-components. On `failed`, route back to that step. On hardware delta detection, re-run DETECT.

### 2.3 No Windows-Native llama-server Path

The playbook says (§4.3):

> **Windows native:** Use WSL2 for llama-server.

This is a gap for users who don't have or want WSL2. Native Windows llama-server builds exist and work. The playbook acknowledges this ("Native Windows llama-server exists") but dismisses it without offering it as a fallback. For a skill that promises "minimum friction," requiring WSL2 installation is significant friction for a Windows user who doesn't already have it.

**Recommendation:** Add a Windows-native path using pre-built `.exe` releases from the llama.cpp GitHub releases page. WSL2 remains recommended, but native should be the fallback, not "not supported."

### 2.4 Gemini 2.5 Flash Free Tier Assumptions May Be Stale

The playbook hardcodes free tier limits (§8):

> 10 RPM, 500 RPD, 250K TPM

These limits change. Google has adjusted them multiple times. The playbook treats them as constants.

**Recommendation:** Make the rate limits configurable in `agent-config.json` rather than hardcoded, and add a note to verify current limits at `ai.google.dev` before deployment.

### 2.5 No Guidance on Model Version Pinning

The playbook uses tags like `gemma3:12b` and `gemma4:27b` — these are mutable Ollama tags that point to the "latest" quantization of that model. When Ollama updates a tag to point to a new version, a user's deployment could silently change behavior.

**Recommendation:** After `ollama pull`, capture the exact model digest and record it in the state file. Mention in the cheat sheet that users can pin to specific quantization versions (e.g., `gemma4:27b-q4_K_M`) for reproducibility.

### 2.6 No Uninstall / Cleanup Path

The playbook covers deployment exhaustively but has zero guidance on teardown. If a user wants to remove the agent, reclaim disk space, or start over, there's no `cleanup.sh` or documented procedure.

**Recommendation:** Add a Section 14 or include in the cheat sheet: how to stop services, remove Docker containers/volumes, delete model files, and clean up config.

---

## Category 3: Improvement Opportunities

### 3.1 Implementation Guide Could Be the Coordinator SKILL.md

The Guide describes the coordinator skill but doesn't become it. The routing logic (lines 170-181), state file checklist, and session flow are all written in a way that could be directly adapted into a SKILL.md with minimal editing. This is low-hanging fruit.

**Recommendation:** During skill creation, use the Guide's coordinator section as the skeleton for `quick-agent-deployer/SKILL.md`, adding the frontmatter and adjusting the prose to be imperative instructions rather than descriptive planning.

### 3.2 Context Budget Could Be Tighter

The Guide estimates per-step token budgets (lines 251-262) but the numbers are approximations. For a system where context budget is the core design constraint, it would be worth measuring the actual token count of each section after extraction.

**Recommendation:** When extracting playbook sections into skill files, run each through a tokenizer and record actual token counts. Adjust the context budget table with real numbers.

### 3.3 The Playbook Is Too Good to Be Just a Skill

The playbook contains genuinely valuable technical content — the MoE optimization section (§9), the hardware decision matrix (§8), and the dual-engine architecture rationale (§1) are reference-quality material independent of the skill framework. These deserve to be standalone reference documents that persist beyond any single skill implementation.

**Recommendation:** Extract Sections 8, 9, and 11 into standalone reference files as the Guide already suggests, but also consider making them available as general-purpose references in the project, not just skill-internal files.

### 3.4 Multi-Session Guide Approach B Is Underspecified Relative to Approach A

Approach A (skill-ify) gets detailed file structures, state schemas, session flows, and coordinator logic. Approach B (handoff file) gets a single example and a three-step start protocol. If Approach B is meant for "prototyping/iteration," it needs to be robust enough to actually use during the iteration phase of building Approach A.

**Recommendation:** Add a handoff file template (not just an example) and a checklist for what each session needs to capture. This makes Approach B usable as a bridge while Approach A is being built.

---

## Summary Scorecard

| Area | Rating | Notes |
|------|--------|-------|
| Playbook completeness | **A** | Exceptional depth on hardware, models, optimization |
| Playbook accuracy | **B+** | A few inconsistencies (ports, imports, profile table) |
| Implementation Guide quality | **A-** | Well-reasoned architecture, clear token budget analysis |
| Actual implementation | **F** | Nothing was built. Empty skills directory. |
| Reference files | **F** | Referenced but never created |
| Cross-document alignment | **B** | Generally aligned; example state file is narrow |
| Production readiness | **Not ready** | Plan exists, execution hasn't started |

---

## Recommended Next Steps (Priority Order)

1. **Extract the three reference files** from the playbook (hardware-profiles.md, optimization-playbook.md, agent-scaffolds.md) — these unblock everything else.
2. **Build the coordinator SKILL.md** using the Implementation Guide as a skeleton.
3. **Build qad-detect SKILL.md** — this is the natural first step and can be tested independently.
4. **Fix the port collision logic** and **SmolAgents import** before they get baked into skill files.
5. **Build remaining skills** (install, scaffold, verify, extend) in order.
6. **Test end-to-end** across 2-3 sessions on real hardware.
7. **Add error recovery, cleanup path, and model pinning** as polish passes.
