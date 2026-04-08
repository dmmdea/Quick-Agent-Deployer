# Quick Agent Deployer (v1.2.0)

Deploy a functional local AI agent with maximum capabilities and minimum friction. Auto-profiles hardware, selects optimal model(s) from a multi-provider catalog, installs infrastructure, generates agent scripts, and verifies everything works — from potato-tier hardware to NVIDIA Grace Hopper.

**Time to working agent:** ~15 minutes (Level 1) / ~25 minutes (Level 2)

## What's New in v1.2

- **18+ models** from Gemma, Qwen3, Phi-4, Llama 3.2, DeepSeek R1, SmolLM2, Granite — task-specific secondary selection
- **Potato & low-tier support** — sub-1B models, aggressive Ollama env var tuning, 2K–4K context windows
- **Multi-provider cloud overflow** — Groq, Gemini, OpenAI, Together, OpenRouter, Cerebras (free + paid tiers). Smart default: skill picks the best provider for your hardware, you just say "yes"
- **llamafile alternative runtime** — zero-install single-executable inference for locked-down machines
- **Low-spec optimizations** — `OLLAMA_KEEP_ALIVE`, `KV_CACHE_TYPE`, speculative decoding, context tuning
- **MoE integration plan** — DeepSeek-V2-Lite 15.7B and Qwen3 30B-A3B identified for future addition

## What This Does

Quick Agent Deployer is a Cowork/Claude skill system that walks you through deploying a complete local AI agent stack:

- **DETECT** — Profiles hardware, infers use case, selects models from multi-provider catalog, recommends a cloud overflow provider
- **INSTALL** — Installs Ollama (+ env vars for low-spec), pulls models, deploys OpenWebUI, verifies cloud APIs
- **SCAFFOLD** — Generates agent scripts, tools, configs with `cloud_providers` object, potato-tier adaptations
- **VERIFY** — Health checks with tier-aware speed thresholds, cloud overflow response test, env var verification
- **EXTEND** — Smart add-on menu: auto-recommends cloud provider first for weak hardware, plus web search, RAG, speculative decoding

## Stack

| Layer | Component | Purpose |
|---|---|---|
| Inference (comfortable) | **Ollama** | Runs models that fit fully in memory |
| Inference (stretch) | **llama-server** | Precise tensor splitting for models exceeding VRAM |
| Inference (alternative) | **llamafile** | Zero-install single-executable for locked-down machines |
| Interface | **OpenWebUI** | Browser chat UI, connects to all backends |
| Agent (Level 1) | **SmolAgents** | Single-agent, code-generation agent |
| Agent (Level 2) | **CrewAI** | Multi-agent orchestration with role-based delegation |
| Cloud overflow | **Groq / Gemini / OpenAI / +** | Optional cloud APIs (free or paid) via LiteLLM Router |

## Supported Hardware

Covers everything from 2GB RAM potato machines to NVIDIA Grace Hopper:

- **Potato tier** — CPU-only, ≤4GB RAM (sub-1B models + cloud overflow)
- **Low tier** — CPU-only or weak GPU, 8GB RAM
- **Standard tier** — 16GB+ RAM, discrete GPU 6–12GB VRAM
- **High tier** — 24GB+ VRAM or 48GB+ unified memory
- Apple Silicon (M1–M4, 8GB–48GB+ unified)
- AMD APU with RDNA 3 iGPU (16GB–32GB+ unified)
- AMD discrete GPU (8GB–16GB+)
- NVIDIA discrete GPU (4GB–24GB+ VRAM)
- NVIDIA Jetson (8GB–32GB unified)
- NVIDIA Grace Hopper (141GB unified)

## Project Structure

```
Quick-Agent-Deployer/
├── README.md
├── LICENSE
├── docs/
│   ├── playbook.md                           # Full deployment playbook
│   ├── multi-session-guide.md                # How to run across sessions
│   └── audits/
│       ├── v1.0-initial-audit.md             # Initial audit report
│       └── v1.1-post-remediation.md          # Post-fix audit report
└── .claude/skills/
    └── quick-agent-deployer/                 # Coordinator skill
        ├── SKILL.md
        └── references/
            ├── hardware-profiles.md          # Model catalog + GPU → model decision matrix
            ├── optimization-playbook.md      # MoE optimization, low-spec tuning, llama-server flags
            ├── agent-scaffolds.md            # Complete agent scripts & tools
            ├── moe-integration-plan.md       # Future: DeepSeek-V2-Lite + Qwen3 30B-A3B
            └── steps/
                ├── step-detect.md            # Step 1: Hardware profiling + cloud setup
                ├── step-install.md           # Step 2: Infrastructure deployment
                ├── step-scaffold.md          # Step 3: Agent generation
                ├── step-verify.md            # Step 4: Health checks & benchmarks
                └── step-extend.md            # Step 5: Progressive capabilities
```

## Usage

### In Cowork / Claude Desktop

The skills are designed for multi-session use in Cowork. The coordinator skill automatically detects your progress and routes you to the next step:

1. Start a Cowork session with this project folder selected
2. Say "Deploy a local agent" — the coordinator routes to DETECT
3. Follow the guided walkthrough — each step writes state files for the next
4. Resume in a new session anytime — state is on disk, not in conversation memory

### Manual

If you prefer not to use skills, the docs/ folder includes a full playbook and multi-session guide.

## Key Design Decisions

- **Dual-engine inference:** Ollama for models that fit in memory, llama-server for precise tensor splitting when they don't. Ollama's MoE VRAM estimator is broken — this is non-negotiable.
- **Smart defaults, not menus:** The skill picks the best model, cloud provider, and config for your hardware. You confirm or override — never presented with a wall of choices.
- **Hand-holding never removed:** Technical users get bonus CLI alternatives and rationale. Non-technical users get plain-language step-by-step. Everyone gets the full walkthrough.
- **State on disk, not memory:** Every decision and result is written to JSON state files. Sessions never rely on conversation memory.
- **Potato tier is a first-class citizen:** Sub-1B models + cloud overflow makes even 2GB RAM machines useful for AI agent work.

## License

MIT
