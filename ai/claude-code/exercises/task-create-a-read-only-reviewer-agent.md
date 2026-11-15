# Task: create a read-only reviewer agent

```bash
~# cat /root/reviewproj/tempconv.py 
"""Convert celsius temperatures to fahrenheit."""

def c_to_f(celsius):
    # Convert to fahrenheit
    return celsius * 5 / 9 + 32

if __name__ == "__main__":
    for c in (0, 25, 100):
        print(f"{c}C = {c_to_f(c)}F")
```

# Task: Build a Code Reviewer Specialist

`tempconv.py` is a small converter with a bug in its formula. Build a reviewer specialist and put it to work.

```text
~# cat /root/reviewproj/tempconv.py
"""Convert celsius temperatures to fahrenheit."""

def c_to_f(celsius):
    # Convert to fahrenheit
    return celsius * 5 / 9 + 32

if __name__ == "__main__":
    for c in (0, 25, 100):
        print(f"{c}C = {c_to_f(c)}F")
```

## What to produce

- `/root/reviewproj/.claude/agents/code-reviewer.md` - the definition file, using the frontmatter anatomy from this topic's first node:
  - `name` must be exactly `code-reviewer`;
  - `description` must state what the agent does and when to use it, and contain the word **review**;
  - `tools` must allow only the read tools (`Read`, `Grep`, `Glob`), so the reviewer cannot modify anything;
  - below the frontmatter, a short system prompt telling it how to review.
- `/root/reviewproj/REVIEW.md` - the reviewer's findings on `tempconv.py`, produced by a headless run started from `/root/reviewproj` that names the agent explicitly. Tell it to begin the reply with the exact line `CODE REVIEW` and redirect the reply into the file.

---

# Solution

## The bug

The formula is wrong. Celsius to Fahrenheit is `celsius * 9 / 5 + 32`, but the code uses `5 / 9` (the inverse ratio, which is Fahrenheit-to-Celsius scaling).

| Input | Buggy output | Correct output |
|---|---|---|
| 0C | 32.0F | 32.0F |
| 25C | 46.4F | 77.0F |
| 100C | 87.8F | 212.0F |

Note that 0C looks right only because the multiplication is zero, which hides the bug.

## 1. Create the agent definition

```bash
mkdir -p /root/reviewproj/.claude/agents

cat > /root/reviewproj/.claude/agents/code-reviewer.md << 'EOF'
---
name: code-reviewer
description: Performs a code review of Python files for bugs, incorrect formulas, and style problems. Use after any edit that touches logic, or when asked to review a file.
tools: Read, Grep, Glob
---

You are a careful code reviewer. Read the files you are pointed at and
report problems in order of severity. Point at exact lines and explain
why each is wrong, including the correct fix. Check formulas against
known-correct values. Do not modify any files and do not propose
rewrites of code you have not read.
EOF
```

## 2. Run the review headlessly from the project directory

```bash
cd /root/reviewproj

claude -p "Use the code-reviewer agent to review tempconv.py. Your reply must begin with the exact line CODE REVIEW on its own, with nothing before it (no preamble, no heading, no code fence). After that line, list the findings in order of severity, pointing at exact lines and giving the corrected formula." > REVIEW.md
```

## 3. Verify

```bash
head -n 1 REVIEW.md
grep -i -E '9 ?/ ?5' REVIEW.md
cat .claude/agents/code-reviewer.md
cat tempconv.py
```

Expected results:

- The first line of `REVIEW.md` is exactly `CODE REVIEW`.
- The review identifies `celsius * 5 / 9 + 32` as wrong and gives `celsius * 9 / 5 + 32` as the fix.
- `tempconv.py` is **unchanged** (the reviewer is read-only, so the bug is reported, not fixed).

Example of a valid `REVIEW.md`:

```text
CODE REVIEW
1. [High] tempconv.py line 5: the formula `celsius * 5 / 9 + 32` is inverted.
   Celsius to Fahrenheit is `celsius * 9 / 5 + 32`.
   Example: 100C yields 87.8F instead of 212.0F; 25C yields 46.4F instead of 77.0F.
```

## 4. If the check fails

| Problem | Fix |
|---|---|
| `CODE REVIEW` is not the first line | Add "begin with the exact line CODE REVIEW, nothing before it, no code fence" |
| Agent was not used | Name it explicitly (`code-reviewer`) and run from `/root/reviewproj` so `.claude/agents/` is found |
| Review does not mention the bug | Tell it to check the formula against known values (0C=32F, 100C=212F) |
| `tempconv.py` changed | Check `tools:` is exactly `Read, Grep, Glob` (no `Write`, `Edit`, or `Bash`) |

Rerun the command from step 2 (the `>` overwrites the old file), then recheck.

## Why this works

- The file in `.claude/agents/` is discovered automatically because the run starts from `/root/reviewproj`.
- The `description` states what the agent does and when to use it, and contains the word *review*.
- `tools: Read, Grep, Glob` means the platform enforces read-only: the reviewer can report the bug but cannot fix it.
- Redirecting stdout into `REVIEW.md` keeps the findings as the artifact you review and grade.



## Issue - Correction
`claude -p` printed nothing (empty stdout, exit code 0) whenever the run needed tools: reading `tempconv.py` or launching the `code-reviewer` subagent. As a result `REVIEW.md` came out empty.

## Diagnosis
| Test | Result |
|---|---|
| `claude -p "say hello"` | Worked, so auth and setup were fine |
| Review with file contents pasted via `$(cat tempconv.py)` | Worked, because no tool was needed |
| Review where Claude had to read the file, no `--allowedTools` | Empty |
| Subagent run, no `--allowedTools` | Empty (stream-json showed `spawned: 0` and an empty `result`) |
| Same runs with `--allowedTools "Read" "Grep" "Glob"` | Worked |
| Subagent run with `--allowedTools "Task" "Read" "Grep" "Glob"` | Worked |

The agent definition file (`code-reviewer.md`) was correct the whole time.

## Root cause
Headless mode cannot ask for permission. Without the tools explicitly allowed, the Read and Task calls were silently blocked, so the model ended with an empty final reply.

## Fix
Allow the tools explicitly:

```bash
claude -p "Use the code-reviewer agent to review tempconv.py. Wait for it to finish, then begin your reply with the exact line CODE REVIEW followed by its findings." --allowedTools "Task" "Read" "Grep" "Glob" > REVIEW.md
```

The run was also occasionally flaky (one redirected run was empty even with the flag), so a retry loop solved it:

```bash
for i in 1 2 3; do claude -p "..." --allowedTools "Task" "Read" "Grep" "Glob" > REVIEW.md; [ -s REVIEW.md ] && break; done
```

## Result
`REVIEW.md` starts with `CODE REVIEW` and identifies the inverted formula (`celsius * 5 / 9 + 32` should be `celsius * 9 / 5 + 32`). `tempconv.py` stays unchanged because the reviewer is read-only.

## Lessons
- Empty output with exit code 0 means an empty final reply, not necessarily a crash.
- In headless runs, pass `--allowedTools` for every tool the task needs, including `Task` for subagents.
- Isolate problems step by step: basic run, then tool use, then subagent.
- Check the output (`head -n 1`, `[ -s file ]`) before submitting.