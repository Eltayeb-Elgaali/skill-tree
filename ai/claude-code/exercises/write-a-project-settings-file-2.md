# Task: Build a Project Configuration by Hand

Build a complete project configuration for a lab project.

## Files to create

- `/root/settingslab/secrets/api.key`: any single line of placeholder text. This is the file your deny rule will protect.
- `/root/settingslab/.claude/settings.json`: the graded file. It must be valid JSON containing everything below, with these exact values.

## Required settings

- `permissions.allow` contains the rules `Bash(git status:*)` and `Bash(git log:*)`
- `permissions.deny` contains the rules `Bash(rm -rf:*)` and `Read(/root/settingslab/secrets/**)`
- `env` sets `LAB_ENV` to the value `training`
- `statusLine` has type `command`, and its command prints text containing the word `settingslab`

---

# Solution

## 1. Create the directories and the secret file

```bash
mkdir -p /root/settingslab/secrets /root/settingslab/.claude
echo "placeholder-api-key" > /root/settingslab/secrets/api.key
```

## 2. Write the settings file

```bash
cat > /root/settingslab/.claude/settings.json << 'EOF'
{
  "permissions": {
    "allow": [
      "Bash(git status:*)",
      "Bash(git log:*)"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Read(/root/settingslab/secrets/**)"
    ]
  },
  "env": {
    "LAB_ENV": "training"
  },
  "statusLine": {
    "type": "command",
    "command": "echo [settingslab]"
  }
}
EOF
```

## 3. Validate the JSON

```bash
jq . /root/settingslab/.claude/settings.json
```

If `jq` prints the file back, the JSON is valid.

## Notes

- The task text showed `Bash(git status:)` and `Bash(git log:)`. The `*` was most likely lost in formatting, so I used the `:*` form, matching the deny rule.
- The `deny` rules win over any `allow`, so the secrets folder stays protected.