# Task: Refactor with Claude Code and keep the instructions portable

`/root/report-tool/report.py` has two report functions with the same copy-pasted formatting loop. Remove the duplication with Claude Code, give the project one set of instructions either agent can read, and document the equivalent Codex job.

## Requirements

- `before.txt`: full stdout of the script, captured before any change.
- `AGENTS.md`: shared instructions (single source of truth).
  - `## Commands` section containing the literal text `python3 report.py`
  - `## Style` section with at least one rule
- `CLAUDE.md`: thin wrapper containing the line `@AGENTS.md`. Do not restate rules.
- `report.py`: refactored by driving Claude Code from that folder. The loop moves into one helper named exactly `format_entries`, and both report functions call it. Output must not change.
- `after.txt`: full stdout after the refactor, identical to `before.txt`.
- `NOTES.md`:
  - first line exactly `REFACTOR NOTES`
  - a line starting with `Prompt:` with the prompt given to Claude Code
  - a line starting with `Codex equivalent:` with the full `codex exec` command (sandbox flag included)

## Starting state

No other files exist in the folder besides `report.py`.

`report.py`:

```python
def daily_report(entries):
    lines = []
    for name, hours in entries:
        lines.append("- " + name + ": " + str(hours) + "h")
    return "\n".join(lines)

def weekly_report(entries):
    lines = []
    for name, hours in entries:
        lines.append("- " + name + ": " + str(hours) + "h")
    return "\n".join(lines)

if __name__ == "__main__":
    data = [("alice", 6), ("bob", 8)]
    print("DAILY")
    print(daily_report(data))
    print("WEEKLY")
```

`python3 /root/report-tool/report.py` output:

```
DAILY
- alice: 6h
- bob: 8h
WEEKLY
- alice: 6h
- bob: 8h
```

> Note: the pasted script ends at `print("WEEKLY")`, but the output shows the weekly lines too. I assume the file's last line is really `print(weekly_report(data))` and the paste was cut off. Check with `tail -3 report.py`.

---

# Solution

## 1. Capture "before" output

```bash
cd /root/report-tool
python3 report.py > before.txt
```

## 2. Create the shared instructions

```bash
cat > AGENTS.md << 'EOF'
# Report Tool

## Commands
- Run: `python3 report.py`

## Style
- Never copy-paste logic; extract shared code into a single helper function.
- Keep script output byte-for-byte unchanged when refactoring.
EOF

cat > CLAUDE.md << 'EOF'
@AGENTS.md
EOF
```

## 3. Refactor by driving Claude Code from the folder

```bash
cd /root/report-tool
claude -p "Refactor report.py: move the duplicated formatting loop in daily_report and weekly_report into a single helper named format_entries, and make both functions call it. Do not change the script's output." --permission-mode acceptEdits
```

Expected result in `report.py`:

```python
def format_entries(entries):
    lines = []
    for name, hours in entries:
        lines.append("- " + name + ": " + str(hours) + "h")
    return "\n".join(lines)

def daily_report(entries):
    return format_entries(entries)

def weekly_report(entries):
    return format_entries(entries)

if __name__ == "__main__":
    data = [("alice", 6), ("bob", 8)]
    print("DAILY")
    print(daily_report(data))
    print("WEEKLY")
    print(weekly_report(data))
```

## 4. Capture "after" output and verify

```bash
python3 report.py > after.txt
diff before.txt after.txt && echo IDENTICAL
grep -c "format_entries" report.py   # expect 3 (definition + 2 calls)
```

## 5. Write the notes

```bash
cat > NOTES.md << 'EOF'
REFACTOR NOTES

Prompt: Refactor report.py: move the duplicated formatting loop in daily_report and weekly_report into a single helper named format_entries, and make both functions call it. Do not change the script's output.

Codex equivalent: codex exec --sandbox workspace-write "Refactor report.py: move the duplicated formatting loop in daily_report and weekly_report into a single helper named format_entries, and make both functions call it. Do not change the script's output."

Comparison:
- Both agents read the same rules: Codex reads AGENTS.md natively; Claude Code reads CLAUDE.md, which imports AGENTS.md via `@AGENTS.md`.
- Claude Code: `claude -p ... --permission-mode acceptEdits`. Codex: `codex exec --sandbox workspace-write` (can edit files in the workspace only).
- Output verified unchanged: before.txt and after.txt are identical.
EOF
```

## Final folder

```
/root/report-tool/
├── AGENTS.md
├── CLAUDE.md
├── NOTES.md
├── after.txt
├── before.txt
└── report.py
```


## Q: A platform team must guarantee that agents never run database-dropping commands, in both Claude Code and Codex, even when a developer is careless. Which implementation actually guarantees it?

A Claude Code PreToolUse hook plus deny rules on that command, and restrictive sandbox modes for every Codex run, with each tool's mechanism documented as team policy

This uses each tool's enforcing seam. Hooks and deny rules block the call inside Claude Code regardless of what the model wants, and the Codex sandbox constrains what any command can reach at the OS level. Policy backed by mechanism survives careless days.