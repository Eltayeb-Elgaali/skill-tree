# Task: Background Run with a File Contract

Apply the background contract from the concept nodes: artifacts decided up front, a detached run, and a polling loop that confirms completion.

## What to produce

- `/root/bg/run.log` - your run journal. Append one line containing the word `STARTED` plus the date **before** you launch, and one line containing the word `FINISHED` plus the date **after** you confirm the run completed.
- `/root/bg/report.txt` - written by a **background agent session**, not by you. Launch the task with the background flag, asking the agent to write this file with one sentence about background runs and a final line that is exactly `BACKGROUND DONE`. The session runs unattended, so it needs the permission mode that accepts edits, and the fast model keeps it quick.
- `/root/bg/agents.json` - the JSON listing of your sessions, captured with the `claude` subcommand that prints them as an array, **while the background session exists**.

Confirm completion the detached way: not by watching the command, but by polling `/root/bg/report.txt` for the marker with a bounded loop. Only then append the `FINISHED` line.

---

# Solution

## The contract (decided up front)

| Artifact | Written by | Purpose |
|---|---|---|
| `report.txt` | the background agent | the result |
| `BACKGROUND DONE` (last line of `report.txt`) | the background agent | completion marker |
| `run.log` | you | journal of start and confirmed finish |
| `agents.json` | you | snapshot of the session list |

## 1. Prepare and log the start

```bash
mkdir -p /root/bg
cd /root/bg
echo "STARTED $(date)" >> /root/bg/run.log
```

## 2. Dispatch the background session

```bash
claude --bg "Write the file /root/bg/report.txt containing exactly two lines. Line 1: one sentence about what background runs are and why they are useful. Line 2 (the final line, nothing after it): BACKGROUND DONE" --permission-mode acceptEdits --model haiku
```

- `--bg` replaces `-p` and returns immediately, printing the session id.
- The prompt is the whole brief: full path, content, and the exact final line.
- `--permission-mode acceptEdits` stops the session from stalling at `waiting`.
- `--model haiku` is the fast model.

## 3. Capture the session list while it exists

```bash
claude agents --json > /root/bg/agents.json
cat /root/bg/agents.json
```

The array should contain an entry with `"kind": "background"`. If the session already finished and is missing, capture with `--all`:

```bash
claude agents --json --all > /root/bg/agents.json
```

## 4. Poll for the marker with a bounded loop

```bash
for i in $(seq 1 30); do
  grep -qx "BACKGROUND DONE" /root/bg/report.txt 2>/dev/null && break
  sleep 2
done
```

- `2>/dev/null` keeps grep quiet while the file does not exist yet.
- The fixed pass count (30 x 2 s) ends the loop even if the run died.
- `-x` matches the whole line, so it confirms the line is exactly `BACKGROUND DONE`.

## 5. Confirm, then log the finish

```bash
if grep -qx "BACKGROUND DONE" /root/bg/report.txt 2>/dev/null; then
  echo "FINISHED $(date)" >> /root/bg/run.log
  echo "done"
else
  echo "marker missing: check the session"
fi
```

Only append `FINISHED` when the marker is confirmed.

## 6. Verify

```bash
cat /root/bg/report.txt
tail -n 1 /root/bg/report.txt     # must be: BACKGROUND DONE
cat /root/bg/run.log              # STARTED ... then FINISHED ...
python3 -m json.tool /root/bg/agents.json | head -n 20
```

Expected `run.log`:

```text
STARTED Sat Nov 14 10:00:00 UTC 2026
FINISHED Sat Nov 14 10:00:25 UTC 2026
```

## If the marker never appears

| Symptom | Cause | Fix |
|---|---|---|
| Loop ends, no `report.txt` | Session is `waiting` on a permission prompt | `claude agents` to see the state, `claude attach <id>` and approve, then fix the dispatch line (add `--permission-mode acceptEdits`) |
| `report.txt` exists but no marker | Prompt was vague about the last line | Rerun with the exact wording "final line: BACKGROUND DONE" |
| Output looks wrong or empty | Session failed | `claude logs <id>` to read recent output |
| Need to retry | Old session lingering | `claude stop <id>` to stop it, or `claude rm <id>` to delete it and its worktree |

Do not append `FINISHED` until the grep confirms the marker. If you rerun, delete the stale file first with `rm -f /root/bg/report.txt` so an old marker cannot fool the loop.

## Why this works

- The agent is unattended, so everything it must do is in the prompt and the permission mode.
- The marker line separates "the file exists" from "the run is done".
- The bounded `grep` loop confirms completion without watching the command, and always terminates.
- `run.log` records the journey, and `agents.json` proves the session existed as a `background` session.