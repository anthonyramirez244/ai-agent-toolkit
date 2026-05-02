# Agent Setup Guide
> Reference this every time you start a new agent project.

---

## Step 1 — Define the Agent Before Writing Any Code

Answer these questions first. If you can't answer them clearly, your agent will fail.

| Question | Answer Before Coding |
|---|---|
| What is the single goal of this agent? | |
| What are the inputs? | |
| What does "done" look like? | |
| What can go wrong? | |
| Does this need a full agent, or will a simple workflow do? | |

> If a single LLM call or a fixed workflow can solve it — do that first.

---

## Step 2 — Choose Your Architecture

```
Single prompt           → one call, one answer
Prompt chaining         → fixed sequential steps
Routing                 → classify input → specialized handler
Parallelization         → independent tasks running at once
Orchestrator-workers    → dynamic task breakdown
Evaluator-optimizer     → generate → critique → improve loop
Full autonomous agent   → open-ended, unpredictable steps
```

Start at the top. Only move down when you have a reason.

---

## Step 3 — Environment Setup

```bash
# 1. Create project folder
mkdir my-agent && cd my-agent

# 2. Install the SDK
pip install claude-agent-sdk          # Python
npm install @anthropic-ai/claude-agent-sdk  # TypeScript

# 3. Set your API key (never hardcode this)
export ANTHROPIC_API_KEY=your-api-key

# 4. Optional: create project config folder
mkdir -p .claude/skills
mkdir -p .claude/commands
touch CLAUDE.md    # project instructions the agent reads
```

---

## Step 4 — Pick Your Model

| Model | ID | Use When |
|---|---|---|
| Opus 4.7 | `claude-opus-4-7` | Complex reasoning, long-horizon tasks |
| Sonnet 4.6 | `claude-sonnet-4-6` | Balanced speed and quality |
| Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast, cheap, simple tasks |

Default to **Opus 4.7** for agents. Downgrade only if speed or cost is a hard constraint.

---

## Step 5 — Choose Your Tools

Only give the agent tools it actually needs. Start minimal, add more if required.

| Tool | Include When |
|---|---|
| `Read` | Agent needs to read files |
| `Write` | Agent needs to create new files |
| `Edit` | Agent needs to modify existing files |
| `Bash` | Agent needs to run commands, scripts, or git |
| `Glob` | Agent needs to find files by pattern |
| `Grep` | Agent needs to search file contents |
| `WebSearch` | Agent needs live web information |
| `WebFetch` | Agent needs to read a specific URL |
| `AskUserQuestion` | Agent needs clarification from the user |
| `Agent` | Agent needs to spawn subagents |

**Tool design checklist:**
- [ ] Each tool has one clear, specific purpose
- [ ] Parameter names are unambiguous (`user_id` not `user`)
- [ ] Descriptions explain when to use it AND when not to
- [ ] Error messages are specific and actionable
- [ ] Uses absolute filepaths, not relative
- [ ] Returns human-readable output, not raw UUIDs

---

## Step 6 — Write the Agent (Starter Template)

**Python:**
```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

PROMPT = """
[Describe the task clearly here.]
[Include context, constraints, and what done looks like.]
"""

async def main():
    async for message in query(
        prompt=PROMPT,
        options=ClaudeAgentOptions(
            model="claude-opus-4-7",
            allowed_tools=["Read", "Edit", "Bash"],  # only what you need
            max_turns=20,                             # safety cap
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)

asyncio.run(main())
```

**TypeScript:**
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

const PROMPT = `
[Describe the task clearly here.]
[Include context, constraints, and what done looks like.]
`;

for await (const message of query({
  prompt: PROMPT,
  options: {
    model: "claude-opus-4-7",
    allowedTools: ["Read", "Edit", "Bash"],
    maxTurns: 20,
  }
})) {
  if ("result" in message) console.log(message.result);
}
```

---

## Step 7 — Write a Good Prompt

Your prompt is as important as your code.

**Prompt checklist:**
- [ ] States the goal in one clear sentence
- [ ] Gives relevant context (file paths, constraints, background)
- [ ] Defines what "done" looks like
- [ ] Lists any things the agent should NOT do
- [ ] Specifies output format if it matters

**Template:**
```
You are a [role].

Your goal: [one sentence].

Context:
- [relevant background]
- [file paths or resources to use]
- [constraints]

You are done when: [clear success condition].

Do not: [list of things to avoid].

Output: [format, if specific]
```

---

## Step 8 — Add Safety Controls

Never skip this step.

```python
options=ClaudeAgentOptions(
    allowed_tools=["Read", "Grep"],   # whitelist only what's needed
    max_turns=30,                      # hard loop cap
    # max_budget_usd=0.50,            # hard dollar cap (if supported)
    permission_mode="acceptEdits",    # or "default" for prompts
)
```

**Safety checklist:**
- [ ] `allowed_tools` set — only tools this agent needs
- [ ] `max_turns` set — prevents infinite loops
- [ ] Working directory scoped — agent cannot access root filesystem
- [ ] API key loaded from environment variable, not hardcoded
- [ ] Dangerous bash commands blocked if using `Bash` tool
- [ ] Agent tested in sandbox before running on real files

---

## Step 9 — Add Hooks (Optional but Recommended)

Add at minimum a basic audit log for any agent that writes files.

```python
from claude_agent_sdk import HookMatcher
from datetime import datetime

async def audit_log(input_data, tool_use_id, context):
    path = input_data.get("tool_input", {}).get("file_path", "unknown")
    with open("audit.log", "a") as f:
        f.write(f"{datetime.now()}: modified {path}\n")
    return {}

# Add to options:
hooks={
    "PostToolUse": [
        HookMatcher(matcher="Edit|Write", hooks=[audit_log])
    ]
}
```

---

## Step 10 — Add Subagents (If Needed)

Use subagents when different parts of the task need different specializations.

```python
from claude_agent_sdk import AgentDefinition

agents={
    "researcher": AgentDefinition(
        description="Finds and gathers relevant information.",
        prompt="Search for information and summarize findings.",
        tools=["WebSearch", "WebFetch", "Read"],
    ),
    "writer": AgentDefinition(
        description="Writes and edits content.",
        prompt="Write clearly and concisely based on provided research.",
        tools=["Read", "Write", "Edit"],
    ),
}
```

Include `"Agent"` in `allowed_tools` so the orchestrator can invoke subagents.

---

## Step 11 — Session Continuity (For Multi-Run Agents)

Use sessions when the agent needs to pick up where it left off.

```python
from claude_agent_sdk import SystemMessage, ResultMessage

session_id = None

# Run 1 — capture session ID
async for message in query(prompt="...", options=ClaudeAgentOptions(...)):
    if isinstance(message, SystemMessage) and message.subtype == "init":
        session_id = message.data["session_id"]

# Run 2 — resume with full prior context
async for message in query(
    prompt="Continue from where you left off.",
    options=ClaudeAgentOptions(resume=session_id),
):
    if isinstance(message, ResultMessage):
        print(message.result)
```

---

## Step 12 — Connect External Systems via MCP (Optional)

MCP lets your agent talk to databases, browsers, APIs, and more.

```python
mcp_servers={
    "playwright": {"command": "npx", "args": ["@playwright/mcp@latest"]},
    # "sqlite": {"command": "uvx", "args": ["mcp-server-sqlite", "--db-path", "data.db"]},
}
```

---

## Step 13 — Test Before You Trust

- [ ] Run on a small, isolated test case first
- [ ] Inspect audit logs for unexpected file changes
- [ ] Check that the agent stops when it should
- [ ] Verify output matches the success condition you defined in Step 1
- [ ] Test what happens when a tool fails or returns unexpected data

---

## Step 14 — Evaluate Quality

Ask these questions after every run:

| Question | What to Look For |
|---|---|
| Did it complete the goal? | Does output match the success condition? |
| Did it take unnecessary steps? | Fewer steps = better design |
| Did it use the right tools? | Wrong tool use = bad prompt or tool descriptions |
| Did it handle errors gracefully? | Crashes = missing error handling in tools |
| Was it too slow or too expensive? | Consider a smaller model or simpler architecture |

---

## Quick Reference Checklist

```
[ ] Goal defined clearly
[ ] Architecture chosen (simplest that works)
[ ] Environment set up, API key in env var
[ ] Model selected
[ ] Tools whitelisted (minimal set)
[ ] Tool descriptions written clearly
[ ] Prompt written with goal, context, done-condition
[ ] Safety controls set (max_turns, allowed_tools)
[ ] Audit hook added (if agent writes files)
[ ] Tested in sandbox
[ ] Output verified against success condition
```

---

## Key Resources

- [AI-Agents.md](./AI-Agents.md) — Full concepts and patterns reference
- [Claude Agent SDK Docs](https://code.claude.com/docs/en/agent-sdk/overview)
- [Anthropic Cookbook — Agents](https://github.com/anthropics/anthropic-cookbook/tree/main/patterns/agents)
- [Claude Agent SDK Demos](https://github.com/anthropics/claude-agent-sdk-demos)
- [Writing Effective Tools](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
