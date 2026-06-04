# Claude Subagents

A collection of custom subagents for [Claude Code](https://claude.ai/code). Drop any `.md` file into your `~/.claude/agents/` (user-level) or `.claude/agents/` (project-level) directory to activate it.

---

## What is a Subagent?

Claude Code lets you define specialized agents as Markdown files. Each agent has its own system prompt, model selection, and tool restrictions. Claude spawns them automatically when the task matches the agent's description, or you can invoke them explicitly.

**File format:**

```markdown
---
name: agent-name
description: When Claude should use this agent.
model: sonnet | opus | haiku | inherit
tools:
  - Read
  - Grep
  - Glob
  - Bash
  - Edit
  - Write
---

System prompt here.
```

---

## Installation

**User-level** (available in all projects):
```bash
cp agents/<agent>.md ~/.claude/agents/
```

**Project-level** (available in one project):
```bash
cp agents/<agent>.md .claude/agents/
```

---

## Agents

### `code-reviewer`
**Model:** Sonnet  
**Tools:** Read, Grep, Glob, Bash

Strict senior code reviewer. Finds real bugs, security holes, logic errors, and bad edge cases. Output is one finding per line with severity emoji (`🔴` critical / `🟠` major / `🟡` minor / `🔵` info). No praise, no filler.

**When it triggers:** When asked to review a file, function, PR diff, or any code snippet.

---

### `summary-generator`
**Model:** Sonnet  
**Tools:** Read, Grep, Glob

Concise technical summarizer for code files, modules, experiments, or results. Produces structured output: Purpose, Key components, Inputs/Outputs, Dependencies, Notes. One section per file, under 15 lines each.

**When it triggers:** When asked to summarize a file, explain what a module does, or produce a high-level overview.

---

## Contributing

1. Fork the repo
2. Add your agent to `agents/`
3. Document it in this README under **Agents**
4. Open a PR

Agent files must follow the frontmatter format above. Keep system prompts focused — one job per agent.
