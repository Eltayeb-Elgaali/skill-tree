# Automation review

## Automation recap


- **Terminal quality of life:** Small conveniences, like seeing your usage, custom keyboard shortcuts, and a status line.
- **Repetition:** Run a task repeatedly or on a schedule.
- **Parallelism:** Several agents (subagents, specialists, background runs) work at the same time.
- **Isolation:** Git worktrees give each task its own copy of the code, so work doesn't collide.
- **Automation on events:** PostToolUse hooks run automatically after Claude uses a tool (for example, run a formatter after each edit).
- **Enforcement:** PreToolUse hooks (exit code 2) and deny rules block actions before they happen.
- **Configuration:** settings.json at three levels: user (all projects), project (shared with the team), local (just you).
- **External capabilities:** MCP servers connect Claude to outside tools and data, with names and scopes to control access.
- **Scripting:** Run Claude without the interface (headless), get JSON output, and process results with jq and exit codes.

**The three ideas:**
1. **Determinism beats instructions:** CLAUDE.md only asks Claude to behave a certain way. Hooks and permission rules guarantee it. If something must always happen, enforce it in the system, not in written guidance.
2. **Artifacts are the interface:** Judge automation by what it leaves behind (logs, saved JSON, files), not by what the chat says it did.
3. **Grants should be narrow and auditable:** Give the minimum access needed, such as an MCP server limited to one folder or a rule limited to one command.

**One-line summary:** Don't rely on Claude remembering instructions. Build rules into the setup, check the output files, and give only the permissions required.