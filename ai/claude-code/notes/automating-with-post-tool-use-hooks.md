# Automating with PostToolUse hooks

## Hooks and hook events


A **hook** is a shell command that Claude Code runs automatically when a specific event happens in a session. The model has no say: if the event fires and the matcher matches, the command runs. Use hooks for anything that must happen every time (formatting, audit logging, blocking dangerous actions).

**Hook vs. CLAUDE.md:** an instruction in `CLAUDE.md` is advice the model usually follows. A hook is code the harness always executes.

### Main events

| Event | Fires | Typical use |
|---|---|---|
| `PreToolUse` | Before a tool call runs | Vet or block the call |
| `PostToolUse` | After a tool call finishes | Format, log, notify |
| `UserPromptSubmit` | When you send a prompt | Inject context, validate |
| `Stop` | When the agent finishes responding | Final checks |

### Where hooks live

Configured in the `hooks` block of a settings file, usually `.claude/settings.json`. Each event holds a list of matcher groups, and each group holds the commands to run:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          { "type": "command", "command": "/usr/local/bin/format-check.sh" }
        ]
      }
    ]
  }
}
```

### Matcher

- A regular expression tested against the tool name.
- `Edit` matches the Edit tool; `Write|Edit` matches either.
- Omit the matcher to run on every tool call.

### PostToolUse flow

1. Model picks a tool
2. Tool call runs
3. PostToolUse hooks run
4. Result returns to the model

### Key points

- Classic use: run a formatter after every edit so the repo never drifts from its style rules.
- Hooks also fire in headless runs, which makes them dependable in automation.


## Hook input: JSON on stdin

Claude Code pipes one JSON object into the hook command's stdin describing what happened. Example for `PostToolUse`:

```json
{
  "hook_event_name": "PostToolUse",
  "tool_name": "Write",
  "cwd": "/root/project",
  "tool_input": { "file_path": "/root/project/app.py", "content": "..." },
  "tool_response": { "success": true }
}
```

### Parsing with `jq`

The script reads the JSON from stdin, so `jq` parses it directly:

```bash
#!/bin/bash
jq -r '"\(.tool_name) \(.tool_input.file_path // "unknown")"' >> /root/project/tool-log.txt
```

- `-r` prints raw text instead of quoted JSON.
- `//` supplies a fallback when a field is missing (a Bash tool call has `command`, not `file_path`).
- Result: every time the agent writes a file, one line lands in the log.

### Practical details

- **Make the script executable:**
  ```bash
  chmod +x log-writes.sh
  ```
- **Use absolute paths** for both the log file and the script path in `settings.json`. Hooks do not necessarily run from the folder you expect.

### Triggering hooks headlessly

- Hooks fire in `-p` runs exactly as in the console.
- A headless run cannot answer permission prompts, so file edits are refused by default.
- `--permission-mode acceptEdits` approves file edits automatically:

```bash
claude -p --permission-mode acceptEdits "Create hello.txt containing the line: hi"
```

Run inside a project with a Write hook configured, the hook fires with no console needed.

### Commands introduced

| Command | Purpose |
|---|---|
| `jq` | Parse JSON from stdin inside a hook script |
| `chmod +x` | Make the hook script executable |
| `--permission-mode acceptEdits` | Auto-approve file edits in headless runs |



