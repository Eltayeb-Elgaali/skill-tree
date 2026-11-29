# Build an audited headless pipeline


## Task explained

Build a small automated pipeline in `/root/review-lab` with three parts:

1. **Settings (`settings.json`)**
   - **Block** the dangerous command `rm -rf` (deny rule).
   - **Register a hook** that runs after every file Write or Edit.
2. **Audit hook (`audit.sh`)**
   - Runs automatically after each write.
   - Appends the tool name and file path to `activity.log`, so every change is recorded.
3. **Headless run (`run-audit.sh`)**
   - Runs Claude without the interface, with JSON output.
   - Claude creates `poem.txt` containing exactly `PHASE TWO DONE`, then replies `AUDIT COMPLETE`.
   - The full JSON is saved to `audit.json`, and the `result` field is extracted to `audit.txt` with `jq`.

**Done when** these files exist: `poem.txt`, `audit.json`, `audit.txt`, and a non-empty `activity.log`.


## Before Start: Pre-Setup Check

Confirm that nothing from the setup exists yet, so we know the files are created by the pipeline.

### 1. Check the folders

```bash
ls -la /root/review-lab 2>&1
ls -la /root/review-lab/.claude 2>&1
```

**Expected:** `No such file or directory` for both.

### 2. Check each required file

```bash
for f in \
  /root/review-lab/.claude/settings.json \
  /root/review-lab/.claude/hooks/audit.sh \
  /root/review-lab/.claude/activity.log \
  /root/review-lab/run-audit.sh \
  /root/review-lab/poem.txt \
  /root/review-lab/audit.json \
  /root/review-lab/audit.txt
do
  [ -e "$f" ] && echo "EXISTS:  $f" || echo "MISSING: $f"
done
```

**Expected (before setup):** every line says `MISSING`.

### 3. Check prerequisites

```bash
claude --version   # Claude Code is installed
jq --version       # jq is installed
```

**Expected:** both commands print a version number.

### 4. If something already exists

Remove it first, or compare timestamps to see what is new:

```bash
ls -l --time-style=full-iso /root/review-lab
```

### After setup (for comparison)

Run the same loop from step 2 again after running the pipeline once.

**Expected:** every line says `EXISTS`.

Then confirm the scripts are executable and the log is populated:

```bash
[ -x /root/review-lab/.claude/hooks/audit.sh ] && echo "audit.sh executable" || echo "audit.sh NOT executable"
[ -x /root/review-lab/run-audit.sh ] && echo "run-audit.sh executable" || echo "run-audit.sh NOT executable"
[ -s /root/review-lab/.claude/activity.log ] && echo "activity.log populated" || echo "activity.log empty"
```


## Solution

### 1. Create folders

```bash
mkdir -p /root/review-lab/.claude/hooks
cd /root/review-lab
```

### 2. `/root/review-lab/.claude/settings.json`

```json
{
  "permissions": {
    "deny": ["Bash(rm -rf:*)"]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "/root/review-lab/.claude/hooks/audit.sh"
          }
        ]
      }
    ]
  }
}
```

### 3. `/root/review-lab/.claude/hooks/audit.sh`

The hook receives JSON on stdin. It contains `tool_name` and `tool_input.file_path`.

```bash
#!/bin/bash
input=$(cat)
tool=$(echo "$input" | jq -r '.tool_name')
file=$(echo "$input" | jq -r '.tool_input.file_path')
echo "$tool $file" >> /root/review-lab/.claude/activity.log
exit 0
```

```bash
chmod +x /root/review-lab/.claude/hooks/audit.sh
```

### 4. `/root/review-lab/run-audit.sh`

```bash
#!/bin/bash
cd /root/review-lab || exit 1

claude -p "Create the file /root/review-lab/poem.txt containing exactly the line PHASE TWO DONE. Then reply with the single line AUDIT COMPLETE." \
  --output-format json \
  --allowedTools "Write" "Edit" \
  > audit.json

jq -r '.result' audit.json > audit.txt
```

```bash
chmod +x /root/review-lab/run-audit.sh
```

### 5. Run once and verify

```bash
./run-audit.sh

cat poem.txt                  # PHASE TWO DONE
cat audit.txt                 # AUDIT COMPLETE
cat .claude/activity.log      # e.g. Write /root/review-lab/poem.txt
ls audit.json
```

## Why it is built this way

- **Deny rule** guarantees `rm -rf` is blocked, instead of only asking Claude not to use it.
- **Hook** guarantees every write is logged, whatever Claude says.
- **`--allowedTools`** lets the headless run write files without waiting for approval.
- **Output files** (`audit.json`, `audit.txt`, `activity.log`) are the proof the pipeline worked.





# Audited Headless Pipeline: Execution and Hook Explained

## Step-by-step execution

1. You run `./run-audit.sh`. This is the entry point.
2. The script moves into `/root/review-lab` (`cd`). This matters because Claude Code loads `.claude/settings.json` from the project folder it starts in.
3. `claude -p ...` starts headless. Claude loads `settings.json`, which activates the deny rule and registers the hook.
4. The agent receives the task: create `poem.txt` with `PHASE TWO DONE`, then reply `AUDIT COMPLETE`.
5. The agent calls the Write tool. Permissions are checked: `rm -rf` is blocked, and Write is allowed through `--allowedTools`.
6. `poem.txt` is created.
7. The PostToolUse hook fires. The matcher `Write|Edit` matches, so Claude runs `audit.sh` and passes it JSON about the write.
8. `audit.sh` appends one line to `activity.log` (tool name and file path).
9. The agent replies `AUDIT COMPLETE`.
10. The full JSON output is saved to `audit.json` (the `>` redirect in the script).
11. `jq` extracts the `result` field into `audit.txt`.

## Core vs. additional

**Core (the pipeline breaks without these):**

- `run-audit.sh`: the entry point that runs everything.
- The headless `claude -p` call with `--output-format json`: it does the actual work.
- `poem.txt`: the proof the agent completed the task.
- `audit.json`: the raw record of the run. Everything after it depends on it.
- `settings.json` + `audit.sh`: the pair that makes the audit work. Without either one, the hook never logs anything.

**Additional (the pipeline still runs without them):**

- The deny rule `Bash(rm -rf:*)`: a safety guard. It doesn't affect the flow unless something tries to delete files.
- `audit.txt`: a convenience copy of the result. `audit.json` already holds the same data.
- `activity.log`: an output rather than an input. It is created automatically by the hook on the first write.

**Note:** for the challenge itself, every item is required to pass. The split above only describes what is needed for the pipeline to function.

## The idea in one sentence

A **hook** is a rule that says: "When *this event* happens, automatically run *this script*." Claude Code does the triggering, not the AI model, so it happens every time.

## Breaking down the sentence

**"The PostToolUse hook fires"**

- Claude Code uses tools to act: Write, Edit, Bash, Read, and others.
- **PostToolUse** is the event "a tool has just finished running."
- "Fires" means Claude Code noticed that event and checked whether any hook is registered for it.

**"The matcher `Write|Edit` matches"**

- Many tools run, so the matcher filters which ones you care about.
- `Write|Edit` is a pattern meaning "Write **or** Edit."
- If the tool that


## Quick test of the hook alone
You can check the script without Claude by feeding it fake input:

```bash
echo '{"tool_name":"Write","tool_input":{"file_path":"/tmp/test.txt"}}' | /root/review-lab/.claude/hooks/audit.sh
cat /root/review-lab/.claude/activity.log
```
