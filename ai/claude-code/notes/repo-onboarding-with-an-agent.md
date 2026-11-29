# Repo onboarding with an agent

## The repo onboarding workflow - Onboarding to an Undocumented Codebase with a Coding Agent

Treat the agent like a careful engineer, compressing a day of work into minutes:
**Explore read-only → Map entry points → Trace one flow → Write the doc → Verify facts**

### Explore before asking for prose
- Claude Code's read-only tools (Read, Grep, Glob) change nothing and need no approval.
- Have the agent list the tree, read the entry point, and follow imports *before* writing anything.
- Post-exploration summaries cite real files; summaries from folder names alone are "fiction with headings."

### Dictate the output shape
Specify the skeleton so the output is reliable and checkable:
- The exact first line (usually a fixed title heading)
- The exact section headings
- The concrete facts each section must name: entry file, modules, data files

Literal marker strings make agent output greppable (same marker discipline as hour 001; the lab greps for these).

### Verify against the source
- Every claim must be falsifiable: a runnable entry point, an existing module, a data file at the stated path.
- Spot-check 2–3 claims before circulating the doc.
- One invented file undermines trust in all the true lines.

### Commands
Nothing new: reuse the interactive console or `claude -p` with output redirection (hour 001), plus the read-only tools (hour 003).



