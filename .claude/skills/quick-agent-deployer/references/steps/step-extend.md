# QAD Step 5: EXTEND

## What This Step Does

Presents the full menu of add-on capabilities AFTER the agent is already verified and working. Each add-on is one command. The approach is silently maximalist — detect what CAN be added and present the menu rather than asking "do you want X?"

## Pre-Conditions

- `state/verify-report.json` exists with `status: success` and `agent_ready: true`
- If verify report shows critical failures → route back to qad-verify
- If verify report is missing → route back to appropriate prior step

## Instructions

### Present the Extension Menu

Based on what's already installed (from state files) and what the hardware supports, present only the relevant options. The skill auto-selects the **best recommended option** for the user's tier and highlights it — the user just says "yes" to the top recommendation.

```
Your agent is running. Here's what you can add — each is one command:

☁️ CLOUD OVERFLOW (recommended for your hardware)
   → I'll help you get a free API key from [recommended provider].
   → Your agent automatically routes complex tasks to the cloud.
   → [Provider-specific pitch: Groq = "fastest free inference", Gemini = "smartest free model", OpenAI = "best tool calling"]

🔍 WEB SEARCH
   docker run -d --name searxng -p 8888:8888 searxng/searxng
   → Your agent's web_search tool auto-detects it on next start.

📚 RAG INDEXING
   pip install chromadb && python agent.py --index
   → Drop docs in sources/ folder first, then index. Enables semantic search.

🧠 DEEP RESEARCH
   docker compose -f perplexica-compose.yml up -d
   → AI-synthesized research (needs SearXNG running first).

☁️ ADD MORE CLOUD PROVIDERS
   → Add additional cloud APIs alongside [current provider].
   → Available: [list unconfigured providers with free tiers]
   → Each provider auto-integrates — just provide the API key.

⬆️  UPGRADE TO LEVEL 2 (MULTI-AGENT)
   pip install crewai crewai-tools && python upgrade-to-l2.py
   → Multi-agent workflows with role-based delegation. Needs 12B+ model.

⚡ STRETCH MODEL (if hardware supports)
   bash launch-stretch-model.sh
   → Run [model] with optimized VRAM/RAM splitting. See CHEATSHEET.md.

🔄 LLAMAFILE RUNTIME (alternative to Ollama)
   → Single-file, zero-install inference. Good for portable/locked-down machines.

🚀 SPECULATIVE DECODING (llama-server only)
   → Use a tiny draft model to speed up generation 1.5-2x.
   → Requires llama-server (not Ollama). Best on potato/low tier.
```

### Filtering Rules

- **Skip options already installed.** If SearXNG is running (from verify check), don't show web search. If cloud providers are already configured, don't show the initial cloud overflow option.
- **Cloud overflow is first for potato/low tier.** If `hardware_tier` is `potato` or `low` and no cloud provider is configured, cloud overflow is the #1 recommendation — show it at the top with emphasis.
- **Cloud overflow moves to "add more" for standard+ tier.** If a cloud provider is already configured, only show the "ADD MORE CLOUD PROVIDERS" option (for users who want redundancy/variety).
- **Skip Level 2 upgrade** if already at Level 2 or if hardware only supports ≤4B models.
- **Skip stretch model** if no stretch model in the hardware profile or if already deployed.
- **Show llamafile** only if Ollama is not installed or user is on a locked-down machine.
- **Show speculative decoding** only if llama-server is deployed and hardware is potato/low tier (where the speed gain matters most).
- Each add-on auto-detects on agent restart. No manual reconfiguration needed.

### Smart Provider Recommendation

When the user selects cloud overflow, recommend **one provider** — don't present the full list and ask them to choose:

| Hardware Tier | User Profile | Recommend | Why |
|---|---|---|---|
| Potato/Low | Any | Groq | Fastest — compensates for slow local hardware |
| Standard | Code focus | OpenAI (gpt-4o-mini) | Best tool calling, great code |
| Standard | General | Groq | Fast + free + good quality |
| High | Quality focus | Gemini (2.5 Flash) | Smartest free model for complex reasoning |
| Any | Already has a paid account | Their paid provider | Paid always wins |

After setting up the recommended provider, mention: "You can add more providers later — see CHEATSHEET.md." Don't overwhelm with choices upfront.

### After Presenting

Ask the user: "Want to set up any of these? I'll walk you through it." If the user says yes without specifying, start with the top recommendation for their tier.

If the user picks an option, execute the commands with the same hand-holding approach used throughout (expected output for each command, verification after).

## Output

Write results to: `[agent-folder]/state/extend-offered.json`

```json
{
  "timestamp": "ISO8601",
  "status": "success",
  "hardware_tier": "low",
  "options_presented": ["cloud_overflow", "web_search", "rag", "deep_research", "add_cloud_providers", "level2_upgrade", "stretch_model", "llamafile", "speculative_decoding"],
  "options_installed": ["cloud_overflow"],
  "cloud_provider_added": "groq",
  "deployment_complete": true
}
```

Update `options_installed` array as the user adds capabilities during this session. Track which cloud provider was added if applicable.

## References Needed

None — this step uses state file data only. If the user chooses stretch model setup, the launch script was already generated by qad-scaffold.
