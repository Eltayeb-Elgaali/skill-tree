# Challenge: measure two models and write the rubric


`/root/decision/util.py` is a small utility module. Use it as the workload for a two-model measurement, then turn everything the chapter covered into a rubric your team could follow next week.

## Deliverables

- `haiku.json`: full JSON envelope of a headless run on the `haiku` alias, asking for a one-sentence description of `util.py`. Run from `/root/decision`. Must include the usage block.
- `sonnet.json`: identical prompt on the `sonnet` alias.
- `numbers.md`, with values pulled out by `jq`, one per line:
  - first line exactly `BENCHMARK NUMBERS`
  - `haiku_ms:` and `sonnet_ms:` (duration field)
  - `haiku_tokens:` and `sonnet_tokens:` (output token count)
  - `faster:` naming the model with the smaller duration
- `RUBRIC.md`:
  - first line `# Agent decision rubric`
  - `## Default tool` with a line starting `Default:` naming one tool
  - `## Use Claude Code when`
  - `## Use Codex when`
  - `## Escalation rules` mentioning the sandbox
  - every condition a `- ` bullet, at least six bullets in total

## Starting state

Only `util.py` exists in `/root/decision`.

```python
def dedupe(items):
    seen = set()
    result = []
    for item in items:
        if item not in seen:
            seen.add(item)
            result.append(item)
    return result


def chunk(items, size):
    return [items[i:i + size] for i in range(0, len(items), size)]
```

---

# Solution

## 1. Run both models with the identical prompt

```bash
cd /root/decision
PROMPT="Read util.py and describe it in one sentence."

time claude -p --model haiku  --output-format json "$PROMPT" > haiku.json
time claude -p --model sonnet --output-format json "$PROMPT" > sonnet.json

# confirm the usage block exists in both
jq -e '.usage.output_tokens' haiku.json sonnet.json
```

The same `$PROMPT` variable and the same working directory keep the comparison fair. If the two durations are close, repeat the runs.

## 2. Generate `numbers.md` with jq

```bash
cd /root/decision
H_MS=$(jq -r '.duration_ms' haiku.json)
S_MS=$(jq -r '.duration_ms' sonnet.json)
H_TOK=$(jq -r '.usage.output_tokens' haiku.json)
S_TOK=$(jq -r '.usage.output_tokens' sonnet.json)

if [ "$H_MS" -lt "$S_MS" ]; then FASTER=haiku; else FASTER=sonnet; fi

cat > numbers.md << EOF
BENCHMARK NUMBERS
haiku_ms: $H_MS
sonnet_ms: $S_MS
haiku_tokens: $H_TOK
sonnet_tokens: $S_TOK
faster: $FASTER
EOF

cat numbers.md
```

## 3. Write `RUBRIC.md`

```bash
cat > /root/decision/RUBRIC.md << 'EOF'
# Agent decision rubric

Review this document whenever either tool ships a major release, and at least once a quarter.

## Default tool

Default: Claude Code

It wins whenever no override below applies, because our team already maintains `CLAUDE.md`, skills, and MCP setup around it.

## Use Claude Code when

- The code originated in our org and passed normal review.
- The task is an interactive session expected to take more than three back-and-forth turns.
- The work needs hooks, skills, subagents, or project memory.
- A per-command deny rule is needed, for example blocking `rm` or `git push`.

## Use Codex when

- The code did not originate in our org, such as a cloned third-party repo or a vendor drop.
- The job is a scripted one-shot run in CI via `codex exec` with no human present.
- The run needs OS-level containment instead of tool-level gates.

## Escalation rules

- Untrusted input: run Codex with a read-only sandbox (`codex exec --sandbox read-only`).
- Any run that must write files for untrusted code goes into a throwaway VM, with the sandbox set to `workspace-write` at most.
- Any task that deletes data, pushes to a remote, or touches credentials requires a human to review the diff before it is applied.
- Model tier is chosen by measurement, not by tool: time the task on the small and middle tiers (`haiku` vs `sonnet` in `numbers.md`) and use the smaller tier unless it fails or retries.
- Both tools read the same rules from `AGENTS.md`; changes to instructions go through a pull request.
EOF
```

## 4. Verify

```bash
cd /root/decision
head -1 numbers.md                      # BENCHMARK NUMBERS
head -1 RUBRIC.md                       # # Agent decision rubric
grep -c '^- ' RUBRIC.md                 # expect >= 6 (this draft has 12)
grep -n '^Default:' RUBRIC.md
grep -ni 'sandbox' RUBRIC.md
jq -e '.usage' haiku.json sonnet.json >/dev/null && echo USAGE_OK
```

## Final folder

```
/root/decision/
├── RUBRIC.md
├── haiku.json
├── numbers.md
├── sonnet.json
└── util.py
```

> Note: I can't run the models, so the actual numbers come from your terminal. The script fills `numbers.md` from the JSON files automatically.