# Task: Fan Out an Exploration

The folder `/root/miniapp` holds a small Python app with three modules: `auth.py`, `storage.py`, and `report.py`. Map it with a delegated exploration and keep the merged report as a file.

```bash
:~/miniapp# cat /root/miniapp/auth.py 
"""Login helpers for the mini app."""

USERS = {"ada": "s3cret", "linus": "hunter2"}

def login(user, password):
    return USERS.get(user) == password
:~/miniapp# cat /root/miniapp/storage.py 
"""Save and load records as JSON lines."""
import json

def save(path, record):
    with open(path, "a") as f:
        f.write(json.dumps(record) + "\n")

def load(path):
    with open(path) as f:
        return [json.loads(line) for line in f]
:~/miniapp# cat /root/miniapp/report.py 
"""Print totals for stored records."""
from storage import load

def totals(path):
    records = load(path)
    print(f"records: {len(records)}")
:~/miniapp# 
```

## What to produce

`/root/miniapp/SUMMARY.md` - the stdout of one headless `claude` run, redirected into the file. The run must:

- define at least one agent inline with the `--agents` flag, using the JSON shape from the previous node;
- ask the main agent to use that helper on the three modules;
- begin its reply with the exact line `FANOUT SUMMARY`;
- include one line per module, each starting with the module's file name (`auth.py`, `storage.py`, `report.py`).

Run it from `/root/miniapp` so the agent finds the files. If the output misses a file or the marker, adjust the prompt and rerun; iterating on prompt precision is the skill here.

When `SUMMARY.md` names all three modules under the marker line, press **Submit**.

---

# Solution

## 1. Move into the app folder

```bash
cd /root/miniapp
```

## 2. Run the fan-out and redirect stdout into `SUMMARY.md`

```bash
claude -p --agents '{
  "explorer": {
    "description": "Reads one Python source file and reports what it does",
    "prompt": "You are a code explorer. Read only the file you are assigned and describe its purpose in one short sentence."
  }
}' "Use the explorer agent on each of these three files in parallel: auth.py, storage.py, report.py. Then combine the results. Your reply must begin with the exact line FANOUT SUMMARY on its own, with nothing before it (no preamble, no markdown heading, no code fence). After that line, write exactly one line per module, each starting with the file name followed by a colon, in this form: 'auth.py: <purpose>', 'storage.py: <purpose>', 'report.py: <purpose>'. Output nothing else." > SUMMARY.md
```

## 3. Verify the output

```bash
cat SUMMARY.md
head -n 1 SUMMARY.md
grep -c -E '^(auth|storage|report)\.py' SUMMARY.md
```

Expected result:

- The first line is exactly `FANOUT SUMMARY`.
- The `grep -c` count is `3`.

Example of a valid `SUMMARY.md`:

```text
FANOUT SUMMARY
auth.py: Handles user authentication and credential checks.
storage.py: Reads and writes the app's persistent data.
report.py: Builds and formats reports from stored data.
```

## 4. If the check fails, adjust the prompt and rerun

| Problem | Fix |
|---|---|
| Marker is not the first line (preamble like "Here is the summary") | Add "begin with the exact line FANOUT SUMMARY, nothing before it" |
| Output wrapped in a code fence or has a heading | Add "no markdown, no code fence, no heading" |
| A module is missing | Name all three files explicitly in the prompt |
| Lines don't start with the file name | Give the literal format `auth.py: <purpose>` |

Rerun the command from step 2 (the `>` overwrites the old file), recheck, then press **Submit**.

## Why this works

- `--agents` defines the `explorer` specialist inline with `description` and `prompt` fields.
- The main agent launches one explorer subagent per module (the fan-out), each with its own clean context.
- The merged report prints to stdout, and `> SUMMARY.md` keeps it as the artifact you review and grade.