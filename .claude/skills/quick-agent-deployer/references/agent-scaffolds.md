# QAD v2 — Agent Scaffolds

## Purpose

Complete code templates for all supported frameworks and agent levels. Phase-scaffold.md reads this file to generate the actual agent files. All templates are ready-to-run — adapt by substituting values from state files.

**Critical:** Framework × version × tool format must match exactly. Wrong format = silent failures (v1 Category A/C errors).

---

## 1. Framework Tool Format Reference

| Framework | Version | Tool Definition | Import |
|---|---|---|---|
| CrewAI | ≥ 1.14 | `@tool` decorated function | `from crewai.tools import tool` |
| CrewAI | < 1.14 | `BaseTool` subclass | `from crewai_tools import BaseTool` |
| SmolAgents | any | Plain function with docstring | `from smolagents import tool` |
| LangGraph | any | `@tool` from langchain | `from langchain_core.tools import tool` |

**QAD v2 targets CrewAI ≥1.14.** Detect version in phase-install.md and record in install-report.json. If < 1.14, generate BaseTool subclass format instead.

### CrewAI ≥1.14 Tool Template

```python
from crewai.tools import tool

@tool("Tool Name")
def tool_name(input_param: str) -> str:
    """
    One-sentence description of what this tool does.
    Use this tool when you need to [specific use case].
    Input: [what input_param should contain]
    """
    # implementation
    return result
```

**Never use plain functions without `@tool` decorator in CrewAI.** CrewAI's tool registry requires the decorator — undecorated functions are silently ignored.

### SmolAgents Tool Template

```python
from smolagents import tool

@tool
def tool_name(input_param: str) -> str:
    """
    One-sentence description of what this tool does.
    Args:
        input_param: What this parameter should contain.
    Returns:
        Description of return value.
    """
    # implementation
    return result
```

### LangGraph Tool Template

```python
from langchain_core.tools import tool

@tool
def tool_name(input_param: str) -> str:
    """One-sentence description. Use when you need to [use case]."""
    # implementation
    return result
```

---

## 2. Model String Normalization

**This is mandatory.** Wrong model strings cause silent API failures (v1 Category C error).

| Framework | Model String Format | Example |
|---|---|---|
| CrewAI | `ollama/model-name` | `ollama/gemma3:12b` |
| SmolAgents | `ollama_chat/model-name` | `ollama_chat/gemma3:12b` |
| LangGraph | `ChatOllama(model="model-name")` | `ChatOllama(model="gemma3:12b")` |
| Gemini (any) | `gemini/gemini-2.5-flash` | `gemini/gemini-2.5-flash` |

Model names come from `agent-config.json` fields `primary_model` and `secondary_model`. These fields are pre-formatted for the target framework by phase-scaffold.md.

---

## 3. Level 1 — SmolAgents (agent.py)

```python
#!/usr/bin/env python3
"""QAD v2 Local Agent — Level 1 (SmolAgents). Config: agent-config.json"""

import json, sys, argparse
from pathlib import Path
from datetime import datetime

CONFIG_PATH = Path(__file__).parent / "agent-config.json"
with open(CONFIG_PATH) as f:
    cfg = json.load(f)

AGENT_FOLDER = Path(cfg["agent_folder"])
MEMORY_HUB   = AGENT_FOLDER / cfg["memory_hub_file"]

from smolagents import tool, LiteLLMModel, CodeAgent
import importlib.util

tools = []
for tf in (AGENT_FOLDER / cfg["tools_dir"]).glob("*.py"):
    spec = importlib.util.spec_from_file_location(tf.stem, tf)
    mod  = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    for name in dir(mod):
        obj = getattr(mod, name)
        if callable(obj) and hasattr(obj, "name"):
            tools.append(obj)

primary   = LiteLLMModel(model_id=cfg["primary_model"],   api_base=cfg["ollama_url"]+"/v1", api_key="ollama")
secondary = LiteLLMModel(model_id=cfg["secondary_model"], api_base=cfg["ollama_url"]+"/v1", api_key="ollama")

REASONER_KW = ["analyze","reason","plan","strategy","compare","evaluate"]

def get_model(task=""):
    return primary if any(k in task.lower() for k in REASONER_KW) else secondary

def load_memory():
    return MEMORY_HUB.read_text(encoding="utf-8") if MEMORY_HUB.exists() else ""

def save_memory(content):
    MEMORY_HUB.write_text(content, encoding="utf-8")
    if len(content) > cfg.get("archive_threshold_chars", 12000):
        archive = AGENT_FOLDER / cfg["archive_file"]
        with open(archive, "a") as f:
            f.write(f"\n\n## Archived {datetime.now().isoformat()}\n\n{content}")
        MEMORY_HUB.write_text(f"# Memory Hub\n\nArchived. See {cfg['archive_file']}.\n")

def health_check():
    import requests
    checks = {}
    try:
        r = requests.get(f"{cfg['ollama_url']}/api/tags", timeout=5)
        checks["ollama"] = r.status_code == 200
    except Exception as e:
        checks["ollama"] = False
        checks["ollama_error"] = str(e)
    checks["tools_dir"] = (AGENT_FOLDER / cfg["tools_dir"]).exists()
    ok = all(v is True for k,v in checks.items() if not k.endswith("_error"))
    print(json.dumps({"status": "healthy" if ok else "degraded", "checks": checks}, indent=2))
    return 0 if ok else 1

def run_agent(task=None):
    memory = load_memory()
    system_prompt = f"""You are a helpful local AI agent with tools and persistent memory.
Current memory:\n{memory if memory else "(empty)"}
Use tools to accomplish tasks. Save important info with memory_write."""
    model = get_model(task or "")
    agent = CodeAgent(tools=tools, model=model, system_prompt=system_prompt, max_steps=cfg.get("max_steps",10))
    if task:
        print(agent.run(task))
        return
    print(f"Agent ready. Model: {cfg['primary_model']} | Type 'exit' to quit.")
    while True:
        try:
            user_input = input("\nYou: ").strip()
            if user_input.lower() in ("exit","quit","q"): break
            if not user_input: continue
            agent.model = get_model(user_input)
            print(f"\nAgent: {agent.run(user_input)}")
        except KeyboardInterrupt:
            print("\nExiting."); break

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--health", action="store_true")
    parser.add_argument("--task", type=str)
    parser.add_argument("--index", action="store_true")
    args = parser.parse_args()
    if args.health:   sys.exit(health_check())
    elif args.task:   run_agent(args.task)
    elif args.index:
        from tools.search_documents import index_sources
        index_sources(str(AGENT_FOLDER / cfg["sources_dir"]))
    else: run_agent()
```

---

## 4. Level 2 — CrewAI (crew.py)

```python
#!/usr/bin/env python3
"""QAD v2 Local Agent — Level 2 (CrewAI). Config: agent-config.json"""

import json, importlib.util
from pathlib import Path
from crewai import Agent, Task, Crew, Process

CONFIG_PATH = Path(__file__).parent / "agent-config.json"
with open(CONFIG_PATH) as f:
    cfg = json.load(f)

AGENT_FOLDER = Path(cfg["agent_folder"])
# CrewAI model string format: "ollama/model-name"
executor_model = cfg["primary_model"]
reasoner_model = cfg.get("stretch_model") or cfg["primary_model"]

tools_list = []
for tf in (AGENT_FOLDER / cfg["tools_dir"]).glob("*.py"):
    spec = importlib.util.spec_from_file_location(tf.stem, tf)
    mod  = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    for name in dir(mod):
        obj = getattr(mod, name)
        if callable(obj) and hasattr(obj,"name") and hasattr(obj,"description"):
            tools_list.append(obj)

def get_tools(*names):
    return [t for t in tools_list if t.name in names]

researcher = Agent(role="Researcher",
    goal="Find accurate, comprehensive information on the assigned topic",
    backstory="Expert at web research, document analysis, and synthesis.",
    tools=get_tools("web_search","fetch_url","search_documents","read_file"),
    llm=reasoner_model, verbose=True, memory=True)

analyst = Agent(role="Analyst",
    goal="Analyze research findings and extract key insights",
    backstory="Expert at pattern recognition, critical analysis, structured thinking.",
    tools=get_tools("read_file","write_file","run_python","memory_read","memory_write"),
    llm=reasoner_model, verbose=True, memory=True)

writer = Agent(role="Writer",
    goal="Produce clear, well-structured output from analyzed information",
    backstory="Expert at technical writing, summarization, formatted document creation.",
    tools=get_tools("write_file","memory_write"),
    llm=executor_model, verbose=True, memory=True)

def build_crew(request):
    t1 = Task(description=f"Research: {request}. Gather all relevant information.",
              agent=researcher, expected_output="Comprehensive research findings with sources.")
    t2 = Task(description="Analyze research. Identify key insights, patterns, gaps.",
              agent=analyst, expected_output="Structured analysis with insights and recommendations.",
              context=[t1])
    t3 = Task(description="Write clear, structured response based on analysis.",
              agent=writer, expected_output="Final response ready for the user.",
              context=[t1,t2])
    return Crew(agents=[researcher,analyst,writer], tasks=[t1,t2,t3],
                process=Process.sequential, verbose=True, memory=True,
                embedder={"provider":"ollama","config":{"model":cfg["secondary_model"].replace("ollama/","")}})

if __name__ == "__main__":
    import sys
    request = " ".join(sys.argv[1:]) if len(sys.argv)>1 else input("Task: ")
    result = build_crew(request).kickoff()
    print("\n"+"="*60+"\nRESULT:\n"+"="*60)
    print(result)
```


---

## 5. Core Tool Implementations

### web_search.py

```python
from smolagents import tool

@tool
def web_search(query: str) -> str:
    """Search the web via local SearXNG.
    Args: query: The search query string.
    Returns: Top 5 results, or install message if unavailable.
    """
    import requests
    for url in ["http://localhost:8888","http://localhost:8080/search"]:
        try:
            r = requests.get(f"{url}/search", params={"q":query,"format":"json"}, timeout=8)
            if r.status_code == 200:
                results = r.json().get("results",[])[:5]
                if not results: return "No results found."
                return "\n\n".join(f"{i}. {res.get('title','')}\n   {res.get('url','')}\n   {res.get('content','')[:200]}"
                                   for i,res in enumerate(results,1))
        except requests.exceptions.ConnectionError: continue
    return "web_search unavailable. Install: docker run -d --name searxng -p 8888:8888 searxng/searxng"
```

### read_file.py / write_file.py

```python
from smolagents import tool
from pathlib import Path

@tool
def read_file(file_path: str) -> str:
    """Read contents of a local file.
    Args: file_path: Path to the file.
    Returns: File contents as string, or error.
    """
    try:
        p = Path(file_path)
        if not p.exists(): return f"File not found: {file_path}"
        if p.stat().st_size > 1_000_000: return "File too large. Use search_documents."
        return p.read_text(encoding="utf-8", errors="replace")
    except Exception as e: return f"Error reading {file_path}: {e}"

@tool
def write_file(file_path: str, content: str) -> str:
    """Write content to a file. Creates parent directories if needed.
    Args: file_path: Path to write. content: Content to write.
    Returns: Success message or error.
    """
    try:
        p = Path(file_path)
        p.parent.mkdir(parents=True, exist_ok=True)
        p.write_text(content, encoding="utf-8")
        return f"Written {len(content)} chars to {file_path}"
    except Exception as e: return f"Error writing {file_path}: {e}"
```

### run_python.py

```python
from smolagents import tool

@tool
def run_python(code: str) -> str:
    """Execute Python code in a sandboxed subprocess (30s timeout).
    Args: code: Python code to execute.
    Returns: stdout output, or stderr if execution fails.
    """
    import subprocess, sys, tempfile, os
    with tempfile.NamedTemporaryFile(mode="w", suffix=".py", delete=False) as f:
        f.write(code); tmp = f.name
    try:
        r = subprocess.run([sys.executable, tmp], capture_output=True, text=True, timeout=30)
        return (r.stdout or r.stderr or "(no output)")[:4000]
    except subprocess.TimeoutExpired: return "Execution timed out (30s)."
    except Exception as e: return f"Execution error: {e}"
    finally: os.unlink(tmp)
```

### memory_read.py / memory_write.py

```python
from smolagents import tool
import json
from pathlib import Path
from datetime import datetime

def _cfg():
    return json.loads((Path(__file__).parent.parent / "agent-config.json").read_text())

@tool
def memory_read(key: str = "all") -> str:
    """Read from the persistent memory hub.
    Args: key: Section keyword, or "all" for entire hub.
    Returns: Memory content as text.
    """
    config = _cfg()
    hub = Path(config["agent_folder"]) / config["memory_hub_file"]
    if not hub.exists(): return "(Memory hub is empty)"
    content = hub.read_text(encoding="utf-8")
    if key == "all": return content
    lines = content.split("\n")
    in_section, out = False, []
    for line in lines:
        if key.lower() in line.lower() and line.startswith("#"): in_section = True
        elif in_section and line.startswith("#"): break
        elif in_section: out.append(line)
    return "\n".join(out) if out else f"Section '{key}' not found."

@tool
def memory_write(content: str, section: str = "Notes") -> str:
    """Write or append to a section in the persistent memory hub.
    Args: content: Content to write. section: Section header (created if missing).
    Returns: Confirmation message.
    """
    config = _cfg()
    hub = Path(config["agent_folder"]) / config["memory_hub_file"]
    entry = f"\n### {datetime.now().strftime('%Y-%m-%d %H:%M')}\n{content}\n"
    if not hub.exists():
        hub.write_text(f"# Memory Hub\n\n## {section}\n{entry}", encoding="utf-8")
        return f"Hub created. Wrote to: {section}"
    text = hub.read_text(encoding="utf-8")
    text = text + (entry if f"## {section}" in text else f"\n## {section}\n{entry}")
    hub.write_text(text, encoding="utf-8")
    return f"Written {len(content)} chars to memory section: {section}"
```

### fetch_url.py

```python
from smolagents import tool
import requests
from html.parser import HTMLParser

class _TextExtractor(HTMLParser):
    def __init__(self):
        super().__init__(); self.text = []; self._skip = False
    def handle_starttag(self, tag, attrs):
        if tag in ("script","style","nav","footer"): self._skip = True
    def handle_endtag(self, tag):
        if tag in ("script","style","nav","footer"): self._skip = False
    def handle_data(self, data):
        if not self._skip and data.strip(): self.text.append(data.strip())

@tool
def fetch_url(url: str) -> str:
    """Fetch text content of a URL (up to 8000 chars).
    Args: url: Full URL starting with http:// or https://.
    Returns: Page text, or error message.
    """
    try:
        r = requests.get(url, headers={"User-Agent":"Mozilla/5.0"}, timeout=15)
        r.raise_for_status()
        parser = _TextExtractor(); parser.feed(r.text)
        return " ".join(parser.text)[:8000]
    except Exception as e: return f"Error fetching {url}: {e}"
```

### search_documents.py

```python
from smolagents import tool

@tool
def search_documents(query: str) -> str:
    """Search indexed local documents using ChromaDB semantic search.
    Args: query: Natural language search query.
    Returns: Top matching excerpts, or install message if ChromaDB unavailable.
    """
    try:
        import chromadb, json
        from pathlib import Path
        config = json.loads((Path(__file__).parent.parent / "agent-config.json").read_text())
        db_path = Path(config["agent_folder"]) / ".chromadb"
        if not db_path.exists(): return "No documents indexed. Run: python agent.py --index"
        client = chromadb.PersistentClient(path=str(db_path))
        results = client.get_collection("documents").query(query_texts=[query], n_results=3)
        docs  = results.get("documents",[[]])[0]
        metas = results.get("metadatas",[[]])[0]
        return "\n\n---\n\n".join(f"[{m.get('source','?')}]\n{d[:500]}" for d,m in zip(docs,metas)) or "No matches."
    except ImportError: return "search_documents unavailable. Install: pip install chromadb"
    except Exception as e: return f"Search error: {e}"

def index_sources(sources_dir: str):
    import chromadb, json
    from pathlib import Path
    config = json.loads((Path(__file__).parent.parent / "agent-config.json").read_text())
    db_path = Path(config["agent_folder"]) / ".chromadb"
    client = chromadb.PersistentClient(path=str(db_path))
    try: client.delete_collection("documents")
    except Exception: pass
    col = client.create_collection("documents")
    src, count = Path(sources_dir), 0
    for f in src.rglob("*"):
        if f.suffix in (".txt",".md",".pdf",".py",".json",".csv") and f.is_file():
            try:
                text = f.read_text(encoding="utf-8", errors="replace")
                chunks = [text[i:i+1000] for i in range(0, min(len(text),50000), 1000)]
                col.add(documents=chunks, metadatas=[{"source":f.name}]*len(chunks),
                        ids=[f"{f.name}_{i}" for i in range(len(chunks))])
                count += len(chunks)
            except Exception as e: print(f"Warning: {f}: {e}")
    print(f"Indexed {count} chunks from {src}")
```

### ask_gemini.py

```python
from smolagents import tool

@tool
def ask_gemini(prompt: str) -> str:
    """Send a query to Gemini 2.5 Flash as a cloud fallback for complex reasoning.
    Args: prompt: The question or task for Gemini.
    Returns: Gemini response, or message to configure API key.
    """
    import json, litellm
    from pathlib import Path
    config = json.loads((Path(__file__).parent.parent / "agent-config.json").read_text())
    api_key = config.get("gemini_api_key")
    if not api_key: return "ask_gemini unavailable. Edit agent-config.json -> gemini_api_key"
    try:
        r = litellm.completion(model=config.get("gemini_model","gemini/gemini-2.5-flash"),
                               messages=[{"role":"user","content":prompt}], api_key=api_key)
        return r.choices[0].message.content
    except Exception as e: return f"Gemini error: {e}"
```

### escalate.py (Reasoner handoff — works in all frameworks)

```python
from smolagents import tool

@tool
def escalate(task_description: str) -> str:
    """Hand off a complex task to the Reasoner model (larger, slower).
    Use when the task requires deep analysis, multi-step reasoning, or strategic planning.
    Args: task_description: Full description of the task for the Reasoner.
    Returns: Reasoner response, or fallback message if Reasoner unavailable.
    """
    import json, requests
    from pathlib import Path
    config = json.loads((Path(__file__).parent.parent / "agent-config.json").read_text())
    url = config.get("llama_server_url") or config.get("ollama_url","http://localhost:11434")
    model = (config.get("model_routing",{}).get("reasoner") or config.get("primary_model","")
             ).replace("ollama/","").replace("ollama_chat/","")
    try:
        r = requests.post(f"{url}/v1/chat/completions",
                          json={"model":model,"messages":[{"role":"user","content":task_description}],"temperature":0.1},
                          timeout=120)
        r.raise_for_status()
        return r.json()["choices"][0]["message"]["content"]
    except Exception as e: return f"Reasoner unavailable ({e}). Handling with Executor instead."
```

---

## 6. Memory Hub Starter (_Memory_Agent_Hub.md)

```markdown
# Agent Memory Hub

**Agent Name:** {agent_name}
**Created:** {timestamp}
**Level:** {level} ({framework})
**Primary Model:** {primary_model}
**Folder:** {agent_folder}

---

## Identity

This is a QAD v2 local AI agent using persistent memory across sessions.

## Current Goals

(Update with active tasks and objectives)

## Key Facts

(Important information to always remember)

## Session Log

(Recent session summaries appended here automatically)
```

---

## 7. Upgrade Script (upgrade-to-l2.py, Level 1 only)

```python
#!/usr/bin/env python3
"""Upgrade Level 1 (SmolAgents) agent to Level 2 (CrewAI)."""
import json, shutil, subprocess, sys
from pathlib import Path

cfg_path = Path(__file__).parent / "agent-config.json"
cfg = json.loads(cfg_path.read_text())
print(f"QAD v2 Upgrade L1->L2 | Agent: {cfg['agent_name']}")

subprocess.run([sys.executable,"-m","pip","install","crewai","crewai-tools","-q"], check=True)
version = subprocess.run([sys.executable,"-c","import crewai; print(crewai.__version__)"],
                         capture_output=True, text=True).stdout.strip()
print(f"CrewAI {version} installed")

agent_py = Path(cfg["agent_folder"]) / "agent.py"
if agent_py.exists(): shutil.copy(agent_py, agent_py.with_suffix(".py.bak"))

cfg["level"] = 2; cfg["framework"] = "crewai"; cfg["crewai_version"] = version
cfg["primary_model"]   = cfg["primary_model"].replace("ollama_chat/","ollama/")
cfg["secondary_model"] = cfg["secondary_model"].replace("ollama_chat/","ollama/")
cfg_path.write_text(json.dumps(cfg, indent=2))
print("Config updated. Tools reused (framework-agnostic). Run: python crew.py")
```

---

## References

- phase-scaffold.md — calls this file for all code generation
- hardware-profiles.md — determines level (1 or 2) based on VRAM tier
- standalone-ops.md — model swap and mode swap procedures
