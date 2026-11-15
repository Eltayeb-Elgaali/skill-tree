# Task: PostToolUse Hook That Logs Written Files

Configure a PostToolUse hook that records every file the agent writes, then prove it works with a headless run.

## Set up the hook

* Create the project folder `/root/hooklab`.
* Write an executable hook script at `/root/hooklab/.claude/hooks/log-writes.sh`. It must read the hook JSON from stdin and append one line per event to `/root/hooklab/.claude/write-log.txt` containing the tool name and the file path (use jq).
* Register the script in `/root/hooklab/.claude/settings.json` as a PostToolUse hook with a matcher that covers both the Write and Edit tools. Reference the script by its absolute path.

## Trigger it

From inside `/root/hooklab`, run a headless task that makes the agent create `/root/hooklab/notes.txt` whose only content is exactly this line:

```text
hello hooks
```

Remember that a headless run needs the permission mode that auto-approves edits. When it works, `/root/hooklab/.claude/write-log.txt` contains a line mentioning the new file.

---

# Solution

## 1. Create the folders

```bash
mkdir -p /root/hooklab/.claude/hooks
cd /root/hooklab
```

## 2. Write the hook script

```bash
cat > /root/hooklab/.claude/hooks/log-writes.sh << 'EOF'
#!/bin/bash
jq -r '"\(.tool_name) \(.tool_input.file_path // "unknown")"' >> /root/hooklab/.claude/write-log.txt
EOF

chmod +x /root/hooklab/.claude/hooks/log-writes.sh
```

- `jq -r` reads the hook JSON from stdin and prints raw text.
- `// "unknown"` is a fallback if `file_path` is missing.
- `>>` appends, so one line is added per event.
- Absolute paths are used because hooks may not run from the folder you expect.

## 3. Register the hook in settings.json

```bash
cat > /root/hooklab/.claude/settings.json << 'EOF'
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "/root/hooklab/.claude/hooks/log-writes.sh"
          }
        ]
      }
    ]
  }
}
EOF
```

`Write|Edit` is a regex, so it matches either tool.

## 4. Trigger it with a headless run

```bash
cd /root/hooklab
claude -p --permission-mode acceptEdits "Create /root/hooklab/notes.txt whose only content is exactly this single line: hello hooks"
```

`--permission-mode acceptEdits` is needed because a headless run cannot answer permission prompts, so file edits would be refused otherwise.

## 5. Verify

```bash
cat /root/hooklab/notes.txt                 # hello hooks
cat /root/hooklab/.claude/write-log.txt     # Write /root/hooklab/notes.txt
```

Check that `notes.txt` contains exactly `hello hooks` and nothing else:

```bash
cat -A /root/hooklab/notes.txt              # hello hooks$
```

## Troubleshooting

* **Log file missing:** check `ls -l /root/hooklab/.claude/hooks/log-writes.sh` shows the `x` bit, and that `jq` is installed (`which jq`).
* **No file created:** make sure the run used `--permission-mode acceptEdits` and was started from inside `/root/hooklab`.
* **Test the script alone:**
  ```bash
  echo '{"tool_name":"Write","tool_input":{"file_path":"/tmp/x"}}' | /root/hooklab/.claude/hooks/log-writes.sh
  cat /root/hooklab/.claude/write-log.txt
  ```
  Delete that test line afterwards if you want a clean log.