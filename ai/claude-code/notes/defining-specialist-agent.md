# Agent definition files - File-Based Subagent Definitions

Inline JSON definitions die with the command that carried them. A definition worth keeping goes in a file: **one Markdown file per agent**, discovered automatically at session start.

## Locations (scope)
- `.claude/agents/` inside a project: agents that belong to that codebase and travel with its repo.
- `/root/.claude/agents/`: agents you want available in every project.

## Anatomy of a definition
A Markdown file with a YAML frontmatter block. The frontmatter is configuration; the body is the agent's **system prompt**.

```markdown
---
name: code-reviewer
description: Reviews code changes for bugs and style problems. Use after any edit that touches logic.
tools: Read, Grep, Glob
model: haiku
---

You are a careful code reviewer. Read the files you are pointed at and
report problems in order of severity. Point at exact lines. Do not
propose rewrites of code you have not read.
```

| Field | Role |
|---|---|
| `name` | Identifier used to invoke the agent |
| `description` | When to use this agent; drives automatic delegation |
| `tools` | Tool allowlist; omit to inherit the default set |
| `model` | Optional model override for this agent's runs |

## `tools` is a guardrail
- A reviewer limited to `Read, Grep, Glob` physically cannot edit files or run commands, regardless of its prompt or any malicious file it reads.
- Restricting tools turns "the prompt asks it to be read-only" into "the platform enforces read-only".
- Give each specialist the **minimum** set its job needs:
  - Reviewers and auditors: read tools
  - Test-runner: `Bash`
  - Almost nothing needs `Write`

## `model` is a cost lever
A specialist doing simple, repetitive checks can run on `haiku` while the main conversation stays on a stronger model.

## Introduced in this node
- The `.claude/agents/` directory convention
- Frontmatter fields: `name`, `description`, `tools`, `model`

# Getting specialists invoked

# Using Subagent Definitions

A definition file does nothing until a run picks it. There are two routes in.

## 1. Automatic delegation
- The main agent delegates when a subtask fits one of your definitions.
- The match is made against the `description`, so a good one states **what the agent does** and **when to reach for it**.

```text
Good: "Reviews Python changes for bugs and style problems. Use after
any edit that touches logic."
Bad:  "A helpful assistant for code stuff."
```

- The bad version never wins a delegation decision: nothing says when the agent beats just doing the work directly.
- Write descriptions as if explaining to a new teammate when to loop in a specialist.

## 2. Explicit invocation
Name the agent in your prompt. Works in the console and headlessly.

```bash
cd /root/reviewproj
claude -p "Use the code-reviewer agent to review tempconv.py and print its findings."
```

- Headless runs discover project agents from the `.claude/agents/` directory under the folder the command runs in.
- Starting from the right directory puts your specialists in scope.
- In interactive sessions, `/agents` lists available agents and lets you manage definitions. It is interactive, so scripts stick to the file layout on disk.

## Prove it, then trust it
Test a new definition once before relying on it. Ask for it explicitly on a small target and check:
- **Standing instructions followed:** a reviewer reviewed rather than rewrote.
- **Tool allowlist respected:** nothing outside it happened (e.g. no files changed during a read-only review).

File artifacts make both checks easy, which is how this hour's lab grades your reviewer.

## Introduced in this node
- Explicit invocation by agent name in a prompt
- `/agents` for listing definitions inside the console