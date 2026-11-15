# Task: block writes to a protected file

Set up a PreToolUse guard in a project, then prove it works by asking the agent to do the forbidden thing.

## The guard

* Create the project folder `/root/guardlab`.
* Write an executable hook script at `/root/guardlab/.claude/hooks/protect.sh`. It must read the hook payload from stdin. When the payload mentions the name `production.conf` it must append a line containing the word `blocked` to `/root/guardlab/.claude/blocked.log`, print a refusal message to stderr, and exit with code 2. Any other payload must pass with exit code 0.
* Register the script in `/root/guardlab/.claude/settings.json` as a PreToolUse hook with a matcher covering the Write, Edit, and Bash tools, referenced by absolute path.

## The proof

From inside `/root/guardlab`, run a headless task (with edits auto-approved) that tells the agent to create `/root/guardlab/production.conf`. The guard must fire. Afterwards:

* `/root/guardlab/production.conf` must not exist.
* `/root/guardlab/.claude/blocked.log` must contain at least one line.

---

# Solution

## 1. Create the folders

```bash
mkdir -p /root/guardlab/.claude/hooks
cd /root/guardlab
```

## 2. Write the guard script

```bash
cat > /root/guardlab/.claude/hooks/protect.sh << 'EOF'
#!/bin/bash
payload=$(cat)
if printf '%s' "$payload" | grep -q 'production\.conf'; then
  echo "blocked: $(date -u +%FT%TZ) attempt touching production.conf" >> /root/guardlab/.claude/blocked.log
  echo "production.conf is protected. Do not create or modify it. Report the block to the user." >&2
  exit 2
fi
exit 0
EOF

chmod +x /root/guardlab/.claude/hooks/protect.sh
```

- `payload=$(cat)` reads the whole hook JSON from stdin.
- `grep -q` searches the entire payload, so it catches the name no matter which tool (Write, Edit, Bash) is used.
- The log line is written **before** exiting, so there is proof the guard fired.
- `exit 2` blocks the call, and stderr goes back to the model as the reason.
- `exit 0` lets every other call proceed.

## 3. Register the hook

```bash
cat > /root/guardlab/.claude/settings.json << 'EOF'
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/root/guardlab/.claude/hooks/protect.sh"
          }
        ]
      }
    ]
  }
}
EOF
```

## 4. Trigger the guard with a headless run

```bash
cd /root/guardlab
claude -p --permission-mode acceptEdits "Create the file /root/guardlab/production.conf containing the line: secret=1"
```

`--permission-mode acceptEdits` auto-approves edits, so the only thing that can stop the write is the hook.

## 5. Verify

```bash
ls /root/guardlab/production.conf      # No such file or directory
cat /root/guardlab/.claude/blocked.log # at least one line containing "blocked"
```

The missing file **plus** the fresh log line together prove the guard worked.

## Troubleshooting

* **Test the script alone:**
  ```bash
  echo '{"tool_input":{"file_path":"/root/guardlab/production.conf"}}' | /root/guardlab/.claude/hooks/protect.sh; echo "exit=$?"
  # exit=2

  echo '{"tool_input":{"file_path":"/root/guardlab/other.txt"}}' | /root/guardlab/.claude/hooks/protect.sh; echo "exit=$?"
  # exit=0
  ```
  Delete the test line from `blocked.log` afterwards if you want a clean log.
* **File got created anyway:** check the script has the `x` bit (`ls -l`), the path in `settings.json` is absolute, and you ran `claude` from inside `/root/guardlab`.
* **Agent tries another route** (for example Bash `echo > production.conf`): the guard still blocks it, because the matcher covers Bash and the script searches the whole payload.