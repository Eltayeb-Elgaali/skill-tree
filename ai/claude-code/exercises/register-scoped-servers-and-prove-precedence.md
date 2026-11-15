# Register scoped servers and prove precedence

## Task

Two folders are already in place: `/root/mcp-scopes/team-notes` holds a shared runbook, and `/root/mcp-scopes/my-notes` holds your scratch notes. Run every command from inside `/root/mcp-scopes`.

### Register three things

* A project-scope stdio server named `notes`, launched with npx and the `@modelcontextprotocol/server-filesystem` package, serving `/root/mcp-scopes/team-notes`. It must land in `/root/mcp-scopes/.mcp.json`.
* A second entry in the same project file named `docs-remote`, of type `http`, with a url that starts with `https://`. The plain add form cannot express a full remote definition, so use the raw JSON form.
* A local-scope server, also named `notes`, serving `/root/mcp-scopes/my-notes` instead. Local registrations are written to `/root/.claude.json`.

### Capture what actually wins

* `/root/mcp-scopes/get-notes.txt`: the output of the subcommand that prints one server's effective configuration, run for the name `notes`. It has to show the directory the winning registration serves.
* `/root/mcp-scopes/precedence.md`: a short write-up containing the exact line:

```text
WINNER: local
```

plus the full path of the project configuration file, and a sentence explaining the ranking.

## Solution

```bash
cd /root/mcp-scopes

# 1. Project-scope stdio server "notes" -> /root/mcp-scopes/.mcp.json
claude mcp add --scope project notes -- npx -y @modelcontextprotocol/server-filesystem /root/mcp-scopes/team-notes

# 2. Project-scope remote server "docs-remote" (raw JSON form)
claude mcp add-json --scope project docs-remote '{"type":"http","url":"https://mcp.internal.example/mcp"}'

# 3. Local-scope server "notes" -> /root/.claude.json
claude mcp add --scope local notes -- npx -y @modelcontextprotocol/server-filesystem /root/mcp-scopes/my-notes

# 4. Capture the effective configuration of "notes"
claude mcp get notes > /root/mcp-scopes/get-notes.txt

# 5. Write the precedence note
cat > /root/mcp-scopes/precedence.md << 'EOF'
# Scope precedence

WINNER: local

Project configuration file: /root/mcp-scopes/.mcp.json

Local scope ranks above project scope (local > project > user), so the local `notes` server serving `/root/mcp-scopes/my-notes` shadows the shared project `notes` server without editing the reviewed `.mcp.json`.
EOF
```

### Notes

* `--scope project` writes to `.mcp.json` in the current directory, which is why every command runs from `/root/mcp-scopes`.
* `--scope local` is the default for `claude mcp add`, but stating it keeps the intent explicit.
* `claude mcp get notes` should show `/root/mcp-scopes/my-notes`, confirming the local registration wins.

### Verify

```bash
cat /root/mcp-scopes/.mcp.json            # notes (team-notes) and docs-remote (http, https://...)
grep my-notes /root/mcp-scopes/get-notes.txt
grep -x "WINNER: local" /root/mcp-scopes/precedence.md
```