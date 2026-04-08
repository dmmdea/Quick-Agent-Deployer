# Audit Report: Quick Agent Deployer — Post-Remediation (v1.1)

**Date:** April 7, 2026
**Scope:** Re-evaluate all 12 findings from the v1.0 audit plus the critical finding (empty skills directory). Verify remediation quality, identify new issues, and update the scorecard.

---

## Executive Summary

The v1.0 audit identified 12 substantive issues and one critical finding: the skills directory was completely empty — the project had excellent planning documents but zero executable artifacts. The remediation pass addressed all 12 findings and built out the entire skill architecture (6 SKILL.md files, 3 reference files). The project has moved from "plan on paper" to "implementable skill system."

Of the 12 original findings: **10 are fully fixed**, **2 are fixed with minor caveats**. I found **3 new issues** introduced during remediation, all low-to-medium severity. The project is now in a state where end-to-end testing on real hardware is the correct next step.

---

## Critical Finding: Re-Evaluation

### Original: No Skill Files Were Created (Grade: F)

**Current State: FIXED (Grade: A-)**

The `.claude/skills/` directory now contains the complete architecture specified by the Implementation Guide:

```
.claude/skills/
├── quick-agent-deployer/
│   ├── SKILL.md                    (coordinator — 849 tokens)
│   ├── references/
│   │   ├── hardware-profiles.md    (1,375 tokens)
│   │   ├── optimization-playbook.md (1,395 tokens)
│   │   └── agent-scaffolds.md      (2,944 tokens)
│   └── state/                      (empty — populated at runtime)
├── qad-detect/SKILL.md             (1,478 tokens)
├── qad-install/SKILL.md            (772 tokens)
├── qad-scaffold/SKILL.md           (791 tokens)
├── qad-verify/SKILL.md             (763 tokens)
└── qad-extend/SKILL.md             (602 tokens)
```

**9 files, 0 → 9. The architecture exists.** Every skill has frontmatter, pre-conditions, instructions, output format, and reference declarations. The coordinator implements the routing logic from the Implementation Guide. The reference files contain substantive extracted content, not stubs.

**Why A- and not A:** See New Issue N1 below (reference file path resolution).

---

## Category 1: Errors & Inconsistencies — Re-Evaluation

### 1.1 Technical Profile Table (Playbook §3.2)

**Status: ✅ FIXED**

The Technical row now reads: `"Full guided walkthrough + bonus: CLI alternatives, raw config access, and rationale for every decision"`. This leads with the walkthrough (consistent with the "hand-holding is never removed" philosophy) and positions CLI/config as additive bonuses. No ambiguity remains.

### 1.2 State File Schema — NVIDIA-Centric Example

**Status: ✅ FIXED**

The Implementation Guide now includes:
- A schema note explicitly calling out that all hardware variants must be accommodated
- A second JSON example for Apple Silicon unified memory with `memory_unified: true` and `gpu_metal_supported` fields
- Mention of CPU-only (no GPU fields) and multi-GPU setups
- The `status` field for error recovery is documented inline

The qad-detect SKILL.md also instructs setting `memory_unified: true` for Apple Silicon, AMD APU, Jetson, and Grace Hopper. Consistent across documents.

### 1.3 Port Collision

**Status: ✅ FIXED**

The playbook now explicitly states: "auto-remap to the next available port that is NOT in the reserved list (3000, 3001, 8080, 8888, 11434)." The logic starts from 3002. The qad-install skill and optimization-playbook reference echo this consistently.

### 1.4 SmolAgents Import Inconsistency

**Status: ✅ FIXED**

The code sample now includes a clear NOTE comment explaining it's a simplified example using `LiteLLMModel`, with a pointer to `references/agent-scaffolds.md` for the full `LiteLLMRouterModel` implementation. The bullet list above the code still correctly says "Multi-model routing via `LiteLLMRouterModel`." The tension between description and code is now explicitly acknowledged and resolved.

---

## Category 2: Gaps — Re-Evaluation

### 2.1 Reference Files Don't Exist

**Status: ✅ FIXED**

All three reference files now exist with substantive content:

| File | Tokens | Content Quality |
|---|---|---|
| `hardware-profiles.md` | ~1,375 | Full model family table, complete hardware → model decision matrix (all 25+ rows), stretch/reach rules, Gemini integration, unified memory section, model version pinning guidance |
| `optimization-playbook.md` | ~1,395 | MoE tensor splitting, VRAM budget calculator, all critical flags with documented reasons, quantization rules, context size recommendations, edge cases table |
| `agent-scaffolds.md` | ~2,944 | Complete Level 1 agent.py, complete Level 2 crew.py, all 10 tool implementations with code, memory hub template, benchmark module |

These are not stubs — they contain the full extracted content from playbook Sections 8, 9, and 11 respectively. The agent-scaffolds reference includes ready-to-run Python code for every tool.

### 2.2 No Error Recovery Between Steps

**Status: ✅ FIXED**

The Implementation Guide now has a dedicated "Error Recovery Between Steps" section with:
- Three-state status field (`success`, `partial`, `failed`)
- `completed_substeps` and `failed_substeps` arrays
- Validation protocol (4-step checklist)
- Hardware delta detection
- Corrupted state file handling
- Example partial-completion state file

The coordinator SKILL.md implements this: it checks status fields, handles `failed` (re-run step), `partial` (check substeps), and corrupt JSON (treat as failed). Every sub-skill SKILL.md includes the status field in its output schema.

### 2.3 No Windows-Native llama-server Path

**Status: ✅ FIXED**

The playbook now has two Windows paths:
- **Recommended (WSL2):** Full bash instructions inside WSL2
- **Fallback (native .exe):** PowerShell `Invoke-WebRequest` commands for the Windows CUDA release

The qad-install skill also documents both paths with the same hierarchy. The key sentence lands correctly: "never block deployment because WSL2 is absent."

### 2.4 Gemini Free Tier Assumptions May Be Stale

**Status: ✅ FIXED**

The playbook now:
- Leads with a warning that limits change and are configurable
- Labels all limits as "(configurable)" in the table
- Specifies the config fields: `gemini_rpm_limit`, `gemini_rpd_limit`, `gemini_tpm_limit`
- The `agent-config.json` template includes `gemini_tpm_limit: 250000`
- Instructs users to verify at `ai.google.dev`

The qad-extend skill also says "configurable limits (default 10 req/min, 500 req/day)" when presenting the Gemini option.

### 2.5 No Guidance on Model Version Pinning

**Status: ✅ FIXED**

Added after the model pull section in the playbook with:
- `ollama show [MODEL_TAG] --modelfile | head -1` to capture digest
- Instruction to record in `model_digests` field of detect-report.json
- Cheat sheet mention for pinning to specific quants (e.g., `gemma4:27b-q4_K_M`)

The state file schema in the Implementation Guide includes `model_digests` in both the NVIDIA and Apple Silicon examples. The hardware-profiles reference includes a "Model Version Pinning" section. Consistent across documents.

### 2.6 No Uninstall / Cleanup Path

**Status: ✅ FIXED**

New Section 13 in the playbook with 6 subsections:
1. Stop Services (Ollama, llama-server, Docker containers — Linux/macOS/Windows)
2. Remove Model Files (Ollama models + GGUF files)
3. Remove Docker Volumes & Images
4. Remove Agent Files (entire agent folder)
5. Uninstall Software (optional full removal)
6. Verify Cleanup (port checks + disk space)

The TOC was updated to include Section 13, and the old Section 13 (Out of Scope) was renumbered to Section 14. The qad-scaffold skill's cheat sheet generation instructions include "Cleanup/uninstall" as a documented topic.

---

## Category 3: Improvements — Re-Evaluation

### 3.1 Implementation Guide Could Be the Coordinator SKILL.md

**Status: ✅ FIXED**

The coordinator SKILL.md was built directly from the Guide's routing logic (lines 170-181 of the original). It includes the state file checklist, routing decision tree, error state handling, and hardware delta detection. The prose has been correctly converted from descriptive planning to imperative instructions. The coordinator correctly says "Do NOT load these yourself" about reference files — delegating to sub-skills.

### 3.2 Context Budget Could Be Tighter

**Status: ✅ FIXED (with caveat)**

Actual measured token estimates vs. the Guide's original estimates:

| Component | Guide Estimate | Actual Measured | Delta |
|---|---|---|---|
| DETECT skill | ~3,200 | ~1,478 | -54% (skills are leaner than raw playbook sections) |
| INSTALL skill | ~1,800 | ~772 | -57% |
| SCAFFOLD skill | ~3,500 | ~791 | -77% (but loads agent-scaffolds.md: +2,944) |
| VERIFY skill | ~1,500 | ~763 | -49% |
| EXTEND skill | ~800 | ~602 | -25% |
| Hardware Profiles ref | ~2,500 | ~1,375 | -45% |
| Optimization ref | ~3,000 | ~1,395 | -54% |

Skills are significantly leaner than the original playbook sections because they contain imperative instructions rather than explanatory prose. The SCAFFOLD skill is the most context-hungry when combined with agent-scaffolds.md (~791 + 2,944 = ~3,735 tokens), which is still well within budget.

**Caveat:** The Guide's context budget table still contains the original estimates. These should be updated to reflect actual token counts now that the files exist — see New Issue N3.

### 3.3 The Playbook Is Too Good to Be Just a Skill

**Status: ✅ FIXED**

The three reference files are standalone documents under `quick-agent-deployer/references/`. They're self-contained with their own headings, context, and attribution notes. They can serve as general-purpose references independent of the skill framework — the hardware profiles reference in particular is a complete GPU → model decision guide useful outside QAD.

### 3.4 Approach B Is Underspecified

**Status: ✅ FIXED**

Approach B now includes:
- A complete handoff file template with blank fields (not just the filled-in example)
- Memory type field (discrete / unified) in the template
- An "Errors or Partial Completions" section for capturing failures
- A 5-item "Session Capture Checklist" for end-of-session verification

This makes Approach B usable as a bridge while building/testing Approach A.

---

## New Issues Introduced by Remediation

### N1: Reference File Path Resolution (Medium Severity)

Sub-skills (qad-detect, qad-scaffold, qad-verify) reference files like `references/hardware-profiles.md`. But these files live under `quick-agent-deployer/references/`, not under the sub-skill directories. Each sub-skill's own directory contains only its SKILL.md.

In practice, when a Cowork skill is invoked, the skill system reads the SKILL.md and the instructions tell the model to load reference files. The model would need to know the full path to the coordinator's references directory. The skills should use a path relative to the project's skill root, e.g., `quick-agent-deployer/references/hardware-profiles.md`, or the coordinator should pass the reference path when routing.

**Impact:** A literal interpretation of `references/hardware-profiles.md` from within qad-detect would fail — there's no `references/` directory inside `qad-detect/`. The model will likely figure this out from context, but it's ambiguous.

**Recommendation:** Either (a) update sub-skill paths to use the full relative path from skills root: `../quick-agent-deployer/references/hardware-profiles.md`, or (b) add a note in the coordinator that it should provide the correct reference path when routing to a sub-skill, or (c) symlink or copy the references into each sub-skill that needs them.

### N2: agent-scaffolds.md Uses `LiteLLMModel` Not `LiteLLMRouterModel` (Low Severity)

The full Level 1 agent.py implementation in `agent-scaffolds.md` uses `LiteLLMModel` with a manual try/except fallback to the secondary model. The playbook's description says the script uses "Multi-model routing via `LiteLLMRouterModel`" and the code comment says "For full multi-model routing with primary/secondary/Gemini fallback, use LiteLLMRouterModel."

But the reference file — which IS the "full implementation" — still uses `LiteLLMModel` with manual fallback, not `LiteLLMRouterModel`. This means the playbook promises `LiteLLMRouterModel`, the code comment points to agent-scaffolds.md for it, and agent-scaffolds.md doesn't actually use it.

**Impact:** Low — the manual fallback pattern works. But the circular reference ("see the full implementation" → full implementation doesn't use the promised class) is a documentation integrity issue.

**Recommendation:** Either (a) update agent-scaffolds.md to actually use `LiteLLMRouterModel` for the primary agent script, or (b) update the playbook description to say "Multi-model routing via LiteLLM with fallback chain" and drop the specific class name promise.

### N3: Context Budget Table Not Updated (Low Severity)

The Implementation Guide's Context Budget Analysis table (lines 381-393) still contains the original estimates from before the skills were built. Now that actual files exist, the real token counts are significantly lower (see §3.2 comparison above). The table is still useful directionally but overstates per-step costs by 25-77%.

**Impact:** Low — the estimates are conservative (overestimate), so no one will underbudget. But the table's value is in precision, and it now has the data to be precise.

**Recommendation:** Update the table with actual measured token counts from the skill files.

---

## Updated Summary Scorecard

| Area | v1.0 Rating | v1.1 Rating | Notes |
|---|---|---|---|
| Playbook completeness | A | A+ | Added cleanup, model pinning, Windows native path |
| Playbook accuracy | B+ | A | Port collision, import, profile table all fixed |
| Implementation Guide quality | A- | A | Error recovery, Approach B template, schema note added |
| Actual implementation | **F** | **A-** | 9 files created. Full skill architecture. See N1 for path caveat. |
| Reference files | **F** | **A** | All 3 extracted with substantive content and ready-to-run code |
| Cross-document alignment | B | A- | Much improved; N2 (LiteLLMRouterModel) is the only remaining inconsistency |
| Production readiness | Not ready | **Ready for testing** | Needs end-to-end run on real hardware to validate |

---

## Recommended Next Steps (Updated Priority Order)

1. **Fix N1 — reference file paths in sub-skills** — quick fix, high confidence improvement. Either use relative paths from skills root or add path resolution logic to coordinator.
2. **Test end-to-end on real hardware** — run DETECT → INSTALL → SCAFFOLD → VERIFY → EXTEND across 2-3 sessions. This is the true validation.
3. **Fix N2 — LiteLLMRouterModel consistency** — update agent-scaffolds.md to use the promised class, or update the playbook to match reality.
4. **Fix N3 — update context budget table** — now that real token counts exist, update the Guide's estimates.
5. **Measure and iterate** — the first real-hardware run will expose which state fields are missing, which instructions need more context in isolation, and whether the reference files have the right granularity.

---

## Conclusion

The remediation pass was thorough and well-executed. Every v1.0 finding was addressed — most with high-quality, substantive fixes rather than superficial patches. The project moved from "two excellent planning documents and zero artifacts" to a complete, implementable skill architecture. The three new issues are all low-to-medium severity and don't block testing. The correct next step is no longer "build the thing" — it's "test the thing."
