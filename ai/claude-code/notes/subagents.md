# Subagents and context isolation

A **subagent** is a separate agent instance with its own context window, its own tool access, and a single job. The main agent launches it via the Task tool; the subagent works independently and only its final report returns to the main conversation.

## Why isolation matters
- A subagent spends its **own** context budget, not the main conversation's.
- It may read dozens of files and run many searches, but only a few paragraphs of findings come back.
- Three subagents can each exhaust a full context window while the main conversation grows by just three short reports.

## Parallelism
Independent subagents run at the same time, so three explorations take roughly as long as one.

## Forking
- A forked subagent (`subagent_type` = `fork`) inherits the parent's full conversation instead of starting blank, and runs in the background by default.
- Use a **fork** when the helper needs everything discussed so far.
- Use a **normal subagent** when a clean context is the point.

## When Claude Code uses them
- Built-in types include a general-purpose worker and an exploration-focused searcher.
- Claude Code delegates on its own for broad searches, or you can ask explicitly, e.g. "use three subagents in parallel, one per module."

## Limits
- Subagents do **not** share memory with each other; the main agent must pass findings along.
- Results come back as **text reports**, not live conversations; steering happens through the main agent.

## When to delegate
- Exploration would flood the main context
- Subtasks are independent
- Different instructions are needed per subtask

For a single small question, a subagent is overhead; ask directly.

## Recent shifts
- Subagents now run **in the background** by default; the main session keeps working and collects results as they arrive.
- **Fork mode** is the default spawn: the subagent inherits the full conversation context (and prompt cache), so it doesn't re-discover what the session already knows.

# Defining agents inline for headless runs

# Custom Subagents via `--agents`

Built-in subagent types are generalists. You can hand a run your own agent definitions, shaped for the task, in two ways:
- Files under a `.claude/agents/` directory (covered next hour)
- Inline JSON on the command line, which suits headless runs and one-off experiments

## The `--agents` flag
Headless mode accepts `--agents` with a JSON object. Each key is an agent name; each value describes that agent.

```bash
cd /root/miniapp
claude -p --agents '{
  "explorer": {
    "description": "Reads one source file and reports what it does",
    "prompt": "You are a code explorer. Read the file you are assigned and report its purpose in two sentences."
  }
}' "Use the explorer agent on each Python file here, then combine the reports."
```

- `description`: tells the main agent when this helper is the right pick.
- `prompt`: becomes the subagent's system prompt, i.e. its standing instructions, independent of the main conversation.
- A definition can also restrict which tools the agent may use (graded properly next hour with file-based definitions).

## Fan-out pattern
- Name a specialist once, then ask the main agent to apply it to every item in a list.
- The main agent launches one subagent per item, each with its own clean context, and merges the reports.
- A headless run prints its final answer to stdout, so the merge lands wherever you redirect it:

```bash
claude -p --agents '{...}' "your fan-out prompt" > SUMMARY.md
```

- This is the artifact discipline from hour 001: subagent activity is ephemeral; the merged report in the file is what you keep, review, and grade.

## Caution
JSON inside single quotes on a command line is easy to break. Keep inline definitions to a few short fields, and once a definition earns reuse, promote it to a file.

## Commands introduced
- `--agents`: flag for headless runs, taking a JSON object of agent definitions with `description` and `prompt` fields.