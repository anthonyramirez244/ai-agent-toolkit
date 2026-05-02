# AI Agents — Complete Guide
> Based on Anthropic's official documentation, research, and SDK guides (April 2026)

---

## Table of Contents
1. [What Is an AI Agent?](#1-what-is-an-ai-agent)
2. [Core Mental Model](#2-core-mental-model)
3. [The 5 Workflow Patterns](#3-the-5-workflow-patterns)
4. [The Claude Agent SDK](#4-the-claude-agent-sdk)
5. [The 3 Principles of Good Agent Design](#5-the-3-principles-of-good-agent-design)
6. [Tool Design](#6-tool-design)
7. [Advanced SDK Features](#7-advanced-sdk-features)
8. [Safety & Cost Controls](#8-safety--cost-controls)
9. [The Progression — What to Build in Order](#9-the-progression--what-to-build-in-order)
10. [Choosing the Right Architecture](#10-choosing-the-right-architecture)
11. [Key Resources](#11-key-resources)

---

## 1. What Is an AI Agent?

An **AI agent** is a system where a Large Language Model (LLM) can take actions (via tools), observe results, and decide what to do next — autonomously — until a task is complete.

**Key distinction:**
- A regular LLM call: you ask → it answers → done.
- An agent: you give a goal → it plans, acts, observes, re-plans → done when *it* decides it's done.

**Three building blocks every agent has:**

| Block | What It Is |
|---|---|
| **Model** | The LLM brain (e.g., Claude Opus 4.7, Sonnet 4.6) |
| **Tools** | Functions the agent can call (search, run code, read files, write files) |
| **Memory** | Context it carries — short-term (conversation history), long-term (files, vector DBs) |

---

## 2. Core Mental Model

An agent is a **loop**:

```
Your Goal
   ↓
[Claude] → picks a tool → executes it → sees result
   ↑___________________________________|
        (repeats until task is done)
```

There are two types of agentic systems:

- **Workflows** — fixed code paths that orchestrate LLM calls (predictable, cheaper, easier to debug)
- **Agents** — LLM dynamically decides its own next step (flexible, more powerful, harder to control)

> **Rule:** Start with workflows. Only add true autonomous agents when workflows fall short.

---

## 3. The 5 Workflow Patterns

Anthropic identifies five core patterns. Learn all five — most real systems combine them.

### 3.1 Prompt Chaining
**Use when:** Task has sequential fixed steps where output of one feeds the next.

```
Input → [LLM Step 1] → result → [LLM Step 2] → result → [LLM Step 3] → Output
```

- Trade-off: higher latency, higher accuracy
- Example: Research → Summarize → Write report

---

### 3.2 Routing
**Use when:** Different types of inputs need different handlers.

```
Input → [Classifier LLM] → route to specialized handler A / B / C
```

- Enables separation of concerns
- Example: Customer query → billing handler vs. technical handler vs. general handler

---

### 3.3 Parallelization
**Use when:** Subtasks are independent and can run simultaneously.

```
Input → [Split] → [LLM A] + [LLM B] + [LLM C] → [Aggregate] → Output
```

- Speeds up execution
- Also useful for "multiple perspectives" — run same task multiple ways, pick best result
- Example: Check 5 files for security issues at the same time

---

### 3.4 Orchestrator-Workers
**Use when:** Task breakdown is unpredictable — you don't know the steps in advance.

```
Goal → [Orchestrator LLM] → decomposes into subtasks
           ↓          ↓          ↓
       [Worker A] [Worker B] [Worker C]
           ↓          ↓          ↓
       [Orchestrator aggregates results]
```

- Most powerful, most complex
- Example: "Build me a web scraper" — orchestrator figures out what files to create, workers implement each one

---

### 3.5 Evaluator-Optimizer
**Use when:** Quality matters and you can define clear success criteria.

```
Goal → [Generator LLM] → draft → [Evaluator LLM] → feedback
            ↑_______________________________________________|
                    (loop until quality threshold met)
```

- Feedback-driven improvement
- Example: Write code → test it → fix failures → retest

---

## 4. The Claude Agent SDK

The official SDK for building agents with Claude. It provides the same tools and agent loop that power Claude Code — available in Python and TypeScript.

> The Claude Code SDK has been renamed to the **Claude Agent SDK**.

### Installation

```bash
# Python
pip install claude-agent-sdk

# TypeScript
npm install @anthropic-ai/claude-agent-sdk
```

### Setup

```bash
export ANTHROPIC_API_KEY=your-api-key
```

Also supports: **Amazon Bedrock** (`CLAUDE_CODE_USE_BEDROCK=1`), **Google Vertex AI** (`CLAUDE_CODE_USE_VERTEX=1`), **Microsoft Azure** (`CLAUDE_CODE_USE_FOUNDRY=1`)

---

### Minimal Working Agent

**Python:**
```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    async for message in query(
        prompt="Find and fix the bug in auth.py",
        options=ClaudeAgentOptions(allowed_tools=["Read", "Edit", "Bash"]),
    ):
        if hasattr(message, "result"):
            print(message.result)

asyncio.run(main())
```

**TypeScript:**
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Find and fix the bug in auth.ts",
  options: { allowedTools: ["Read", "Edit", "Bash"] }
})) {
  if ("result" in message) console.log(message.result);
}
```

---

### Built-in Tools

| Tool | What It Does |
|---|---|
| `Read` | Read any file in the working directory |
| `Write` | Create new files |
| `Edit` | Make precise edits to existing files |
| `Bash` | Run terminal commands, scripts, git operations |
| `Monitor` | Watch a background script, react to each output line |
| `Glob` | Find files by pattern (`**/*.ts`, `src/**/*.py`) |
| `Grep` | Search file contents with regex |
| `WebSearch` | Search the web for current information |
| `WebFetch` | Fetch and parse web page content |
| `AskUserQuestion` | Ask the user clarifying questions with multiple choice |
| `Agent` | Spawn a subagent for specialized subtasks |

> **Bash is the most powerful tool** — it's composable (piping, chaining), can run existing software (ffmpeg, jq, git), and enables self-verification.

---

## 5. The 3 Principles of Good Agent Design

Anthropic distills everything into three things:

### 5.1 Simplicity
Keep the agent's design as simple as possible. Every added layer is a new failure point. Most applications benefit from an optimized single LLM call — not a multi-agent system.

### 5.2 Transparency
Explicitly show the agent's planning steps. Don't let it reason silently. This makes debugging possible and builds user trust.

### 5.3 ACI — Agent-Computer Interface
Your tools are the agent's hands. The quality of your tool definitions directly determines the quality of your agent. Design your ACI as carefully as you'd design a public API.

---

## 6. Tool Design

**Poorly designed tools are the #1 cause of bad agent behavior.**

### Do This

- Give tools specific, high-impact purposes — don't wrap every API endpoint
- Consolidate: implement `schedule_event` instead of separate `list_users` + `list_events` + `create_event`
- Use namespace prefixes when you have many tools: `asana_search`, `jira_search`, `asana_projects_search`
- Write descriptions like onboarding docs — make implicit context explicit, define niche terminology
- Use unambiguous parameter names: `user_id` not `user`
- Return semantic names and natural language identifiers, not cryptic UUIDs
- Use **absolute filepaths** instead of relative ones (prevents navigation errors — "poka-yoke" design)
- Write helpful, specific, actionable error messages — steer agents toward token-efficient strategies
- Implement pagination, filtering, and truncation with sensible defaults
- Add a `response_format` enum parameter (`"detailed"` vs `"concise"`) to reduce token waste

### Don't Do This

- Give the agent 50 tools when 5 will do — more tools dilutes focus
- Use vague parameter names
- Return raw technical data without context
- Write one-line tool descriptions with no examples or edge cases
- Use excessive formatting in tool return values (avoid diff headers, unnecessary escaping)

### Tool Description Template

Treat every tool description like onboarding documentation:
1. What does this tool do?
2. When should the agent use it vs. similar tools?
3. What are the inputs and what do they mean?
4. What does the output look like?
5. Edge cases and gotchas

---

## 7. Advanced SDK Features

### 7.1 Hooks
Run custom code at key points in the agent lifecycle — validate, log, block, or transform behavior.

**Available hooks:** `PreToolUse`, `PostToolUse`, `Stop`, `SessionStart`, `SessionEnd`, `UserPromptSubmit`

```python
import asyncio
from datetime import datetime
from claude_agent_sdk import query, ClaudeAgentOptions, HookMatcher

async def log_file_change(input_data, tool_use_id, context):
    file_path = input_data.get("tool_input", {}).get("file_path", "unknown")
    with open("./audit.log", "a") as f:
        f.write(f"{datetime.now()}: modified {file_path}\n")
    return {}

async def main():
    async for message in query(
        prompt="Refactor utils.py to improve readability",
        options=ClaudeAgentOptions(
            permission_mode="acceptEdits",
            hooks={
                "PostToolUse": [
                    HookMatcher(matcher="Edit|Write", hooks=[log_file_change])
                ]
            },
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)

asyncio.run(main())
```

---

### 7.2 Subagents
Spawn specialized child agents to handle focused subtasks. The main agent delegates work; subagents report back results.

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition

async def main():
    async for message in query(
        prompt="Use the code-reviewer agent to review this codebase",
        options=ClaudeAgentOptions(
            allowed_tools=["Read", "Glob", "Grep", "Agent"],
            agents={
                "code-reviewer": AgentDefinition(
                    description="Expert code reviewer for quality and security.",
                    prompt="Analyze code quality and suggest improvements.",
                    tools=["Read", "Glob", "Grep"],
                )
            },
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)

asyncio.run(main())
```

Messages from subagents include a `parent_tool_use_id` field — use it to track which messages belong to which subagent.

---

### 7.3 Sessions
Maintain context across multiple exchanges. Resume where you left off — Claude remembers files read, analysis done, conversation history.

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, SystemMessage, ResultMessage

async def main():
    session_id = None

    # First query — capture the session ID
    async for message in query(
        prompt="Read the authentication module",
        options=ClaudeAgentOptions(allowed_tools=["Read", "Glob"]),
    ):
        if isinstance(message, SystemMessage) and message.subtype == "init":
            session_id = message.data["session_id"]

    # Resume with full context from the first query
    async for message in query(
        prompt="Now find all places that call it",
        options=ClaudeAgentOptions(resume=session_id),
    ):
        if isinstance(message, ResultMessage):
            print(message.result)

asyncio.run(main())
```

---

### 7.4 MCP — Model Context Protocol
Connect agents to external systems: databases, browsers, REST APIs, and hundreds of community-built servers.

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    async for message in query(
        prompt="Open example.com and describe what you see",
        options=ClaudeAgentOptions(
            mcp_servers={
                "playwright": {"command": "npx", "args": ["@playwright/mcp@latest"]}
            }
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)

asyncio.run(main())
```

---

### 7.5 Filesystem Configuration
The SDK loads Claude Code-style configuration from `.claude/` in your working directory:

| Feature | Description | Location |
|---|---|---|
| Skills | Specialized capabilities defined in Markdown | `.claude/skills/*/SKILL.md` |
| Slash Commands | Custom commands for common tasks | `.claude/commands/*.md` |
| Memory | Project context and instructions | `CLAUDE.md` or `.claude/CLAUDE.md` |
| Plugins | Custom commands, agents, MCP servers | Programmatic via `plugins` option |

---

## 8. Safety & Cost Controls

**These are non-negotiable for any agent you run.**

| Control | Why |
|---|---|
| `max_turns` | Hard cap on loop iterations — prevents infinite loops |
| `max_budget_usd` | Hard dollar cap per run — prevents runaway costs |
| `allowed_tools` | Whitelist only the tools your agent actually needs |
| Working directory sandbox | Never give the agent root filesystem access |
| API keys via env vars | Load from environment, never hardcode in prompts |
| Bash blocklist | Block dangerous commands: `rm -rf`, `curl \| sh`, `sudo`, etc. |
| Trusted sources only | Only use Skills you created or obtained from Anthropic |

**Long-running agent pattern:**
- Use an **initializer agent** that sets up the environment on the first run
- Use a **coding agent** that makes incremental progress in every subsequent session
- This enables multi-context-window work without losing state

---

## 9. The Progression — What to Build in Order

Don't jump straight to complex multi-agent systems. Build up:

```
Step 1: Single optimized prompt
        ↓ (when one call isn't enough)
Step 2: Prompt chaining workflow
        ↓ (when steps are independent)
Step 3: Parallelization
        ↓ (when task breakdown is unpredictable)
Step 4: Orchestrator-worker pattern
        ↓ (only when you truly need autonomy)
Step 5: Full autonomous agent
```

**At each step:** measure, evaluate, confirm it's worth the added complexity before moving on.

---

## 10. Choosing the Right Architecture

| Need | Use |
|---|---|
| Simple Q&A, text generation | Single LLM call |
| Fixed multi-step pipeline | Prompt chaining workflow |
| Different input types | Routing workflow |
| Independent parallel tasks | Parallelization workflow |
| Dynamic task decomposition | Orchestrator-workers |
| Iterative quality refinement | Evaluator-optimizer |
| Open-ended autonomous task | Full agent |
| Multiple specialized roles | Multi-agent system |

**Agent SDK vs. other options:**

| | Agent SDK | Managed Agents | Raw API (Client SDK) |
|---|---|---|---|
| Runs in | Your process | Anthropic's infrastructure | Your process |
| Tool loop | Handled for you | Handled for you | You implement it |
| Best for | Local dev, custom apps, CI/CD | Production long-running async agents | Full control, learning |
| Prototype path | Start here | Move here for production | Start here to learn internals |

---

## 11. Key Resources

### Official Anthropic Docs
- [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents) — The foundational guide
- [Claude Agent SDK Overview](https://code.claude.com/docs/en/agent-sdk/overview) — Full SDK documentation
- [Agent Skills Overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — Skills system
- [Writing Effective Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents) — Tool design deep dive
- [Trustworthy Agents in Practice](https://www.anthropic.com/research/trustworthy-agents) — Safety & governance
- [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — How to measure agent quality
- [Managed Agents](https://www.anthropic.com/engineering/managed-agents) — Hosted agent infrastructure
- [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Multi-session patterns
- [Agent Skills — Engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) — Skills in production

### Code & Examples
- [Anthropic Cookbook — Agents](https://github.com/anthropics/anthropic-cookbook/tree/main/patterns/agents) — Reference implementations for every pattern
- [Claude Agent SDK Python (GitHub)](https://github.com/anthropics/claude-agent-sdk-python) — Source + changelog
- [Claude Agent SDK Demos (GitHub)](https://github.com/anthropics/claude-agent-sdk-demos) — Email assistant, research agent, and more

### Models (Current as of April 2026)
| Model | ID | Best For |
|---|---|---|
| Claude Opus 4.7 | `claude-opus-4-7` | Most capable, complex reasoning, long-horizon tasks |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Balanced performance and speed |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast, lightweight tasks |

> Default to the most capable model for agents — Opus 4.7. Downgrade only when speed or cost is a hard constraint.
