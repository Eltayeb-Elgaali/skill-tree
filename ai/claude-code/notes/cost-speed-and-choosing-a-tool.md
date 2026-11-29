# Cost speed and choosing a tool - Agent Run Costs: Time, Tokens, and Model Tiers

## What an agent task costs
 

Every agent run spends two budgets: **wall-clock time** and **tokens**. Input tokens cover everything sent to the model (prompt, file contents, tool results); output tokens cover everything it generates. Bigger models cost more per token and are usually slower, so model choice moves both budgets.

### Model tiers

| Tier   | Claude Code alias | Codex model    | Character                                   |
|--------|-------------------|----------------|---------------------------------------------|
| Small  | `haiku`           | `gpt-5.6-luna` | Cheapest and fastest, fine for routine work |
| Middle | `sonnet`          | `gpt-5.6-terra`| Balanced default                            |
| Large  | `opus`            | `gpt-5.6-sol`  | Most capable, slowest, priciest             |

- Tiers matter more than brand names. Both vendors have roughly a **10x price spread** between small and large.
- Common overspend: sending routine work to a large model.
- Reverse mistake: a small model that fails and retries three times can cost more than a large model that succeeds once.

### Where the numbers come from

- In the Claude Code console, `/cost` shows what the current session has consumed and `/usage` shows your usage standing.
- These are interactive only; they can't be piped into a script.
- For scriptable numbers, use the **headless JSON output** of both tools, which exposes machine-readable usage (covered in the next node and this topic's graded exercise).

### Compare like an engineer

- A cost claim without a measurement is a guess.
- Pattern: pick one real task, run it at two tiers, record time and tokens for each.
- Two runs aren't a benchmark suite, but they reflect your task on your stack.
- The same discipline decides which tool a piece of work belongs in: measurements answer speed and cost, the previous topic's comparison answers safety and tooling. Both go into one short written rubric.


## Measuring runs with time and JSON usage fields - Measuring Agent Runs: `time` and the JSON Envelope

Two instruments cover this topic: the shell's `time` keyword and the JSON envelope from a headless run.

### Wall clock with `time`

Prefix any command with `time`; the `real` line is the wall-clock duration, the number a waiting human cares about.

```bash
time claude -p --model haiku "Reply with one word: ready"
```

### The JSON envelope

With `--output-format json`, the reply arrives inside an envelope that also carries measurement fields.

```bash
claude -p --model haiku --output-format json "Reply with one word: ready" > run.json
```

| Field                  | Meaning                          |
|------------------------|----------------------------------|
| `.result`              | The agent's final reply text     |
| `.duration_ms`         | Total run duration (milliseconds)|
| `.usage.input_tokens`  | Tokens sent to the model         |
| `.usage.output_tokens` | Tokens the model generated       |
| `.total_cost_usd`      | Estimated cost of the run        |

Extract values with `jq`:

```bash
jq -r '.duration_ms' run.json
```

- `-r` prints raw values without quotes.
- `-e` makes jq's exit code reflect whether the filter found anything, so "this file has a usage block" becomes a scriptable test.

### Comparing fairly

- Use a **byte-identical prompt** on both runs, from the **same working directory**. Otherwise you measure your prompt, not the models.
- Keep the task small enough to finish in seconds.
- Repeat the run if the two durations are close.

### The Codex side

- `codex exec --json` streams events, including token counts for the run.
- `time` works on any command.
- This VM drives Claude Code, so the exercise uses `claude -p`; on a Codex machine, swap the command and keep the method.

### Commands introduced

The shell `time` keyword, the duration and usage fields of the headless JSON envelope, and the `jq -r` and `jq -e` flags.

## From numbers to a decision rubric - Choosing Between Claude Code and Codex: Decision Rubric

A handful of dimensions actually separate the tools. Everything else is preference.

### Deciding dimensions

| Dimension          | Points toward Claude Code                  | Points toward Codex                      |
|--------------------|--------------------------------------------|------------------------------------------|
| Input trust        | Trusted team code                          | Untrusted or unknown code                |
| Containment need   | Tool-level gates and review are enough     | Coarse OS enforcement required           |
| Extension needs    | Skills, hooks, subagents, memory           | Config profiles and shell composition    |
| Session style      | Long interactive collaboration             | Scripted one-shot runs                   |
| Fine-grained rules | Deny rules and hooks per command           | Sandbox modes                            |
| Existing investment| Team `CLAUDE.md`, skills, MCP setup        | Team `AGENTS.md`, CI wrappers            |

- Cost and speed matter less than expected: **model tier moves cost far more than tool choice**, so measurements usually pick the model, not the tool.

### Using both is valid

- No single winner is required. Many engineers keep both and route by task: interactive, memory-heavy, hook-guarded work in one; sandboxed batch or CI work in the other.
- The cost of keeping both sharp is the portable-instruction layout (`AGENTS.md` + `CLAUDE.md`) already built.

### Anatomy of a rubric

A rubric answers "which tool do I reach for?" before anyone has to argue.

1. **A default**: one named tool that wins unless an exception applies. This kills most debates.
2. **Override conditions**: concrete, observable situations where the other tool wins ("code from outside the org", not "when it makes sense").
3. **Escalation rules**: what changes as stakes rise (sandbox mode for untrusted input, when a human supervises, when to use a throwaway VM).
4. **A revisit trigger**: tools ship monthly; without an expiry habit the rubric hardens into folklore.

### Keep it to one page, with testable conditions

- Long rubrics get skimmed once and forgotten; one-pagers get pinned and used.
- If a section exceeds a handful of bullets, link out to a detail doc.

```text
weak:   Use Codex for risky stuff.
strong: Use Codex read-only for any code that did not originate in our org.
```

The strong rule names the tool, the mode, and an observable trigger, so two engineers apply it identically.

### Where it lives

- A markdown file in the repo, reviewed in pull requests when changed.
- Optionally linked from `AGENTS.md` so agents can read the policy they operate under.
- The graded exercise produces both halves, measurements and rubric, in one folder.