# AI Agent Toolkit

A personal toolkit for building, running, and thinking about AI agents using Anthropic's Claude — built with Claude Code custom slash commands.

## What's in here

| File | Purpose |
|---|---|
| `AI-Agents.md` | Full concept guide — agent mental model, the 5 workflow patterns, Claude Agent SDK, tool design, safety controls |
| `Setup_Guide.md` | Step-by-step checklist for spinning up a new agent from scratch |
| `commands/` | Custom Claude Code slash commands — drop these in `~/.claude/commands/` to use them |
| `Buggy/buggy.py` | Standalone Python implementation of the Buggy diagnostic agent |

---

## Slash Commands

Ten custom agents built as Claude Code slash commands. Install by copying the `commands/` folder contents to `~/.claude/commands/`.

| Command | Agent | What it does |
|---|---|---|
| `/buggy` | Buggy | Root cause diagnosis using Five Whys — finds the real bug, not just the symptom |
| `/pitboss` | Pitboss | Code review with blocking vs non-blocking distinction, file:line citations |
| `/plan` | Blueprint | Feature planning — interface first, MoSCoW scope, phased delivery |
| `/explain` | Brainiac | Code explanation — why it's structured that way, call sites, data flow |
| `/prep` | Prep | Algorithm coaching and reference — complexity, when to use, decision tree |
| `/standup` | Watchman | Daily standup from git log — done/doing/blockers, max 5 bullets |
| `/scaffold` | Foreman | Generates folder structure and starter files matching existing patterns |
| `/jarvis` | J.A.R.V.I.S. | In-character assistant — reads memory and session context, answers as Jarvis |
| `/binny` | Binny | Full-stack financial AI coder (React / Node / Lambda / Python / C++ / Oracle / MongoDB) |
| `/save-session` | — | Saves session context to CLAUDE.md for continuity across sessions |

---

## Installation

1. Clone the repo
2. Copy command files to your global Claude Code commands directory:
   ```bash
   cp commands/*.md ~/.claude/commands/
   ```
3. Commands are immediately available in any Claude Code session as `/buggy`, `/plan`, etc.

---

## Reference Docs

- `AI-Agents.md` covers the full theory: what agents are, the 5 workflow patterns (prompt chaining, routing, parallelization, orchestrator-subagents, evaluator-optimizer), SDK usage, and safety controls.
- `Setup_Guide.md` is a practical checklist — use it every time you start a new agent build.

Both are based on Anthropic's official documentation and Claude Agent SDK guides.
