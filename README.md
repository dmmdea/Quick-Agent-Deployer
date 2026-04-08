# Quick Agent Deployer (v1.1.0)

Deploy a functional local AI agent with maximum capabilities and minimum friction. Auto-profiles hardware, selects optimal model(s) and agent framework, generates all scripts and configs, and verifies everything works.

**Time to working agent:** ~15 minutes (Level 1) / ~25 minutes (Level 2)

## What This Does

Quick Agent Deployer is a Cowork/Claude skill system that walks you through deploying a complete local AI agent stack:

- **DETECT** — Automatically profiles your hardware (GPU, RAM, CPU, existing tools) and selects optimal models
- **INSTALL** — Installs Ollama, pulls models, deploys OpenWebUI, sets up your agent framework
- **SCAFFOLD** — Generates ready-to-run agent scripts, tools, configs, and memory persistence
- **VERIFY** — Health checks everything with benchmarks and exact fix commands for any failures
- **EXTEND** — Presents one-command add-ons: web search, RAG, deep research, cloud fallback

## Stack

| Layer | Component | Purpose |
|---|---|---|
| Inference (comfortable) | **Ollama** | Runs Gemma models that fit fully in VRAM |
| Inference (stretch) | **llama-server** | Precise tensor splitting for models exceeding VRAM |
| Interface | **OpenWebUI** | Browser chat UI, connects to all backends |
| Agent (Level 1) | **SmolAgents** | Single-agent, code-generation agent |
| Agent (Level 2) | **CrewAI** | Multi-agent orchestration with role-based delegation |
| Cloud model | **Gemini 2.5 Flash** | Optional secondary/manager model (free tier) |

## Supported Hardware

Covers everything from CPU-only laptops to NVIDIA Grace Hopper:

- CPU-only (4GB–16GB+ RAM)
- NVIDIA discrete GPU (4GB–24GB+ VRAM)
- Apple Silicon (M1–M4, 8GB–48GB+ unified)
- AMD APU with RDNA 3 iGPU (16GB–32GB+ unified)
- AMD discrete GPU (8GB–16GB+)
- NVIDIA Jetson (8GB–32GB unified)
- NVIDIA Grace Hopper (141GB unified)

## Project Structure

```
Quick-Agent-Deployer/
├── Quick-Agent-Deployer-v1.1-PLAYBOOK.md    # Full deployment playbook
├── Multi-Session-Implementation-Guide.md     # How to run across sessions
├── AUDIT-Quick-Agent-Deployer-v1.0.md        # Initial audit report
├── AUDIT-v1.1-Post-Remediation.md            # Post-fix audit report
└── .claude/skills/
    ├── quick-agent-deployer/                 # Coordinator skill
    │   ├── SKILL.md
    │   └── references/
    │       ├── hardware-profiles.md          # GPU → model decision matrix
    │       ├── optimization-playbook.md      # MoE optimization & llama-server flags
    │       └── agent-scaffolds.md            # Complete agent scripts & tools
    ├── qad-detect/SKILL.md                   # Step 1: Hardware profiling
    ├── qad-install/SKILL.md                  # Step 2: Infrastructure deployment
    ├── qad-scaffold/SKILL.md                 # Step 3: Agent generation
    ├── qad-verify/SKILL.md                   # Step 4: Health checks & benchmarks
    └── qad-extend/SKILL.md                   # Step 5: Progressive capabilities
```

## Usage

### In Cowork / Claude Desktop

The skills are designed for multi-session use in Cowork. The coordinator skill automatically detects your progress and routes you to the next step:

1. Start a Cowork session with this project folder selected
2. Say "Deploy a local agent" — the coordinator routes to DETECT
3. Follow the guided walkthrough — each step writes state files for the next
4. Resume in a new session anytime — state is on disk, not in conversation memory

### Manual (Approach B)

If you prefer not to use skills, the Implementation Guide includes a handoff file protocol for running the playbook manually across sessions.

## Key Design Decisions

- **Dual-engine inference:** Ollama for models that fit in VRAM, llama-server for precise tensor splitting when they don't. This is non-negotiable — Ollama's MoE VRAM estimator is broken.
- **Hand-holding never removed:** Technical users get bonus CLI alternatives and rationale. Non-technical users get plain-language step-by-step. Everyone gets the full walkthrough.
- **State on disk, not memory:** Every decision and result is written to JSON state files. Sessions never rely on conversation memory.
- **Silently maximalist:** The skill deploys the best possible configuration for your hardware without asking unnecessary questions, then presents add-ons after everything works.

## License

MIT
