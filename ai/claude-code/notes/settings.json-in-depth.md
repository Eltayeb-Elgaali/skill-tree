# Settings.JSON in depth



## Settings files and their layers

Claude Code reads configuration from layered `settings.json` files:

| File | Scope | Typically holds |
|------|-------|-----------------|
| `~/.claude/settings.json` | You, every project | Personal defaults |
| `.claude/settings.json` | The project, checked into git | Team rules, hooks |
| `.claude/settings.local.json` | You, this project only, gitignored | Private overrides |

**Precedence:** more specific layers override broader ones (local > project > user).

**Key exception:** a `deny` rule wins over any `allow` rule, wherever each one lives. You cannot allow your way around a deny.

### What a settings file can carry

```json
{
  "permissions": { "allow": [], "ask": [], "deny": [] },
  "env": { "KEY": "value" },
  "hooks": {},
  "statusLine": {}
}
```

- `permissions`: which tool calls run without asking, which always ask, and which are refused outright.
- `env`: adds environment variables to every session in scope.
- `hooks`: covered in the previous section.
- `statusLine`: draws a custom line at the bottom of the console.

### Team use

The project file is the key one for teams. Commit it and every clone gets the same guardrails, hooks, and environment, including headless runs in CI.

## Permission rules, env, and statusLine


Each entry in `allow`, `ask`, or `deny` names a tool, optionally narrowed by the part in parentheses:

| Rule | Meaning |
|------|---------|
| `Bash(git status:*)` | `git status` with any arguments |
| `Bash(rm -rf:*)` | any command starting with `rm -rf` |
| `Read(/root/lab/private/**)` | reading anything under that folder |
| `WebFetch` | the whole tool, any input |

- `Bash` rules match the command by prefix; the `:*` suffix means "any continuation".
- File tools take a path glob, where `**` crosses folder boundaries.

Sort each rule by risk:

- `allow`: calls you're happy to stop approving
- `ask`: force a prompt
- `deny`: calls that must never run

Deny beats allow everywhere.

### `env`

Key-value pairs exported into every session the file governs:

```json
"env": { "APP_ENV": "staging" }
```

Good for project conventions the agent's shell commands should see. Bad for secrets, because the project file is usually committed.

### `statusLine`

Runs a command and shows its output at the bottom of the console. Session data arrives on stdin as JSON, but a fixed command works too:

```json
"statusLine": { "type": "command", "command": "echo [staging]" }
```

### Validate your edits

A settings file with a JSON syntax error is silently worth nothing. After editing, parse it:

```bash
jq . .claude/settings.json
```

If `jq` prints the file back, the JSON is valid. If it errors, fix the file before trusting any rule in it.

### Commands introduced

- Permission rule patterns like `Bash(git status:*)` and `Read` with a path glob
- The `env` and `statusLine` blocks
- `jq` as a JSON validity check