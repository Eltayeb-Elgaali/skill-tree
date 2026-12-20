# Launch Kit: a universal starter repo for Claude Code projects

## 1. Task (restated)
Create one reusable Git repo (the "launch kit") that you copy for every new project, in any language. It must have:
- **Modular structure:** small files, each with one job, as clear building blocks.
- **One-task-per-session workflow:** task, then code, then test, then push to GitHub.
- **Claude Code setup:** lean `CLAUDE.md`, skills, permission rules, hooks, scope examples (local, project, user), a reusable review prompt, a standup skill, worktrees, a plugin skeleton.
- **Automation and verification:** headless runs, a GitHub review workflow, and gates based on real test results.
- **A practice path** that covers every Claude Code concept on your list, ordered from basics to advanced.

## 2. Purpose
Project-specific code changes every time, but the working method does not. The kit separates the two:
- **Stays the same:** workflow, Claude Code configuration, safety rules, test gate, docs.
- **Changes per project:** your code, `tasks/TODO.md`, and (only if needed) `scripts/project-check.sh`.

Language neutrality comes from one script, `scripts/check.sh`. It detects the stack (Node, Python, Go, Rust, Maven) and exposes the same three commands everywhere: `test`, `lint`, `build`. Hooks, CI and Claude all call that script, so none of them need to know the language.

## 3. Solution, step by step

### Step 0: Prerequisites
- Git, a GitHub account, Claude Code installed, and `jq` (macOS: `brew install jq`).
- Check: `git --version`, `jq --version`, `claude --version` all print a version.

### Step 1: Create the repo and files
1. `mkdir launch-kit && cd launch-kit && git init -b main`
2. Create every file from section 4 at the exact path shown.
3. Files created by copy and paste are not executable. Run once:
   `chmod +x scripts/*.sh .claude/hooks/*.sh tests/*.sh`

### Step 2: Self-test the kit
Run `tests/kit-selftest.sh`.
Expected: every line starts with `PASS`, and the last line is `ALL CHECKS PASSED`.

### Step 3: First commit, tag, template
1. `git add -A && git commit -m "Launch kit v0.1.0" && git tag v0.1.0`
2. Create an empty GitHub repo named `launch-kit`, then `git remote add origin <url>`, `git push -u origin main --tags`.
3. On GitHub: **Settings > tick "Template repository"**.

### Step 4: Start a new project from the kit
1. On GitHub use **Use this template > Create a new repository**, then clone it.
2. `chmod +x scripts/*.sh .claude/hooks/*.sh tests/*.sh` (only needed if the executable bit was lost)
3. `scripts/init.sh my-project "Node 22"` replaces the placeholders in `README.md` and `CLAUDE.md`.
4. Run `tests/kit-selftest.sh` again, then commit.

### Step 5: Work in single-task sessions
Follow `docs/WORKFLOW.md`:
1. Put one task at the top of `tasks/TODO.md`, and create a branch: `git switch -c T-001-short-name`.
2. Start Claude Code and run `/task-start` (plan only, no edits).
3. Approve the plan, let Claude code it, with tests first.
4. Run `/task-finish` (runs checks, updates the TODO, asks before committing).
5. Push and open a pull request. End the session; the next task gets a fresh session.

### Step 6: Practice in order
Work through `docs/PRACTICE.md` top to bottom. Each row has an exercise and a "done when" proof.

### Step 7: Add a language or project specifics
- Common stacks need nothing.
- Anything else: create `scripts/project-check.sh` accepting `test|lint|build`. When it exists, `check.sh` hands over to it.

### Design decisions
- **Hooks enforce, `CLAUDE.md` suggests.** Non-negotiables (no editing `.env`, no finishing with failing tests) are hooks. Preferences are `CLAUDE.md` lines.
- **No Makefile.** Scripts avoid tab and platform problems, and work the same on your Mac and in CI.
- **Skills over loose prompts.** Repeated procedures live in `.claude/skills/`, and the review prompt is one file (`prompts/review.md`) shared by the skill, headless runs and CI.
- **Commit and push always ask.** `settings.json` puts `git commit` and `git push` under `ask`.
- **Per-user things stay out of the repo.** Personal skills live in `~/.claude/` (see `examples/user-level/`), local overrides in git-ignored files.

### Verified vs not verified
Checked against current Claude Code docs: settings file locations and precedence, `allow/ask/deny` rules, the hooks JSON format (`PreToolUse`, `PostToolUse`, `matcher`, exit code 2), `$CLAUDE_PROJECT_DIR`, and skills at `.claude/skills/<name>/SKILL.md` (commands merged into skills).
**Not verified, check `/help` or the docs for your version:** the plan-mode shortcut, `/compact` arguments, `/rewind`, sandbox settings, cloud scheduled tasks, goal and loop runs, the plugin manifest fields and install flag, the GitHub Action inputs, and `stop_hook_active` in the Stop hook input. These are marked "(verify)" below.

## 4. Source files

### README.md
````markdown
# {{PROJECT_NAME}}

Stack: {{STACK}}

Built from the launch kit. One task per session: task, code, test, push.

## Quick start
1. `chmod +x scripts/*.sh .claude/hooks/*.sh tests/*.sh`
2. `tests/kit-selftest.sh` (expect `ALL CHECKS PASSED`)
3. Put one task first in `tasks/TODO.md`
4. In Claude Code: `/task-start`, then `/task-finish`

## Layout
```
CLAUDE.md                 rules Claude reads every session (keep short)
.claude/settings.json     permissions + hooks (shared, committed)
.claude/hooks/            enforcement scripts
.claude/skills/           repeatable procedures (/task-start, /task-finish, /review)
prompts/review.md         the one review checklist
tasks/TODO.md             the task list (Now / Next / Done)
scripts/                  check.sh (test|lint|build), init, worktree, headless, plugin build
tests/kit-selftest.sh     proves the kit itself works
docs/                     WORKFLOW, PRACTICE, AUTOMATION
examples/user-level/      what belongs in ~/.claude (personal scope)
plugin/                   skeleton to package the skills
src/ tests/               your project code (add per project)
```

## Add a language
Common stacks work automatically. Otherwise write `scripts/project-check.sh test|lint|build`.

## Rules of the house
- Files under 200 lines, one job each.
- Every behavior change has a test.
- Never commit or push without approval.
````

### CLAUDE.md
```markdown
# {{PROJECT_NAME}}

Stack: {{STACK}} (detected by scripts/check.sh)

## Commands
- Test: scripts/check.sh test
- Lint: scripts/check.sh lint
- Build: scripts/check.sh build

## Rules
- One task per session. Start with /task-start, end with /task-finish.
- Plan first when a change touches more than 2 files.
- Keep files under 200 lines, one job per file.
- Add or update a test with every behavior change.
- Never commit or push without asking me first.
- Never edit .env, secrets, or .git (a hook blocks it).

## Where things live
- Tasks: tasks/TODO.md
- Workflow and steering: docs/WORKFLOW.md
- Review checklist: prompts/review.md

## Compaction
When compacting, keep: current task id, files changed, failing tests, decisions and why.

## Canary
If asked "kit canary", answer: BLUE-HERON-42
```

### .gitignore
```gitignore
.claude/settings.local.json
CLAUDE.local.md
.claude/logs/
.env
.env.*
node_modules/
.venv/
__pycache__/
dist/
build/
.DS_Store
```

### .claude/settings.json
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(scripts/check.sh *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)"
    ],
    "ask": [
      "Bash(git commit *)",
      "Bash(git push *)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(git push --force *)",
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh" }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/log-written-files.sh" }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/gate-tests.sh" }
        ]
      }
    ]
  }
}
```

### .claude/settings.local.json.example
```json
{
  "permissions": {
    "allow": [
      "Bash(docker *)"
    ]
  }
}
```
Copy to `.claude/settings.local.json` for personal overrides. That file is git-ignored.

### .claude/hooks/protect-files.sh
```bash
#!/usr/bin/env bash
# PreToolUse hook (Edit|Write): block edits to protected paths.
# Exit 2 = block; the stderr message goes back to Claude.
set -uo pipefail
command -v jq >/dev/null || { echo "jq missing: protect-files hook disabled" >&2; exit 0; }
file=$(jq -r '.tool_input.file_path // empty')
[ -z "$file" ] && exit 0
case "$file" in
  *.env|*.env.*|*/secrets/*|*/.git/*|*id_rsa*|*.pem)
    echo "Blocked: $file is protected. Ask the user to edit it manually." >&2
    exit 2 ;;
esac
exit 0
```

### .claude/hooks/log-written-files.sh
```bash
#!/usr/bin/env bash
# PostToolUse hook (Edit|Write): append every written file to a log.
set -uo pipefail
command -v jq >/dev/null || exit 0
file=$(jq -r '.tool_input.file_path // empty')
[ -z "$file" ] && exit 0
dir="${CLAUDE_PROJECT_DIR:-.}/.claude/logs"
mkdir -p "$dir"
printf '%s\t%s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$file" >> "$dir/written-files.log"
exit 0
```

### .claude/hooks/gate-tests.sh
```bash
#!/usr/bin/env bash
# Stop hook: Claude cannot finish while tests fail. Exit 2 = keep working.
# Opt out for a session: export KIT_SKIP_GATE=1
set -uo pipefail
input=$(cat)
[ "${KIT_SKIP_GATE:-0}" = "1" ] && exit 0
# Avoid an endless loop if the hook already forced a retry (verify field name in docs).
if command -v jq >/dev/null && [ "$(printf '%s' "$input" | jq -r '.stop_hook_active // false')" = "true" ]; then
  exit 0
fi
cd "${CLAUDE_PROJECT_DIR:-.}" || exit 0
out=$(scripts/check.sh test 2>&1); code=$?
if [ $code -ne 0 ]; then
  echo "Tests failed. Fix before finishing:" >&2
  printf '%s\n' "$out" | tail -n 30 >&2
  exit 2
fi
exit 0
```

### .claude/skills/task-start/SKILL.md
```markdown
---
name: task-start
description: Start one work session. Reads tasks/TODO.md, picks the first "Now" task and proposes a plan before any code. Use at the start of every session.
allowed-tools: Read, Bash
---
1. Read CLAUDE.md and tasks/TODO.md.
2. Take the first task under "Now". If there is none, stop and ask me.
3. Restate the task, its "Done when" test, and the files likely to change (max 5).
4. Propose numbered steps. Write the failing test first when possible.
5. Stop and wait for my approval. Do not edit files yet.
```

### .claude/skills/task-finish/SKILL.md
```markdown
---
name: task-finish
description: Finish the current task. Runs lint and tests, summarizes the diff, updates tasks/TODO.md, then asks before committing and pushing.
allowed-tools: Read, Edit, Bash
---
1. Run `scripts/check.sh lint` and `scripts/check.sh test`. If anything fails, fix it first.
2. Show `git diff --stat` and a 3-line summary of the change.
3. Move the task from "Now" to "Done" in tasks/TODO.md.
4. Ask me to approve a commit with the message "T-xxx: short summary".
5. Only after I approve: commit. Then ask again before pushing.
```

### .claude/skills/review/SKILL.md
```markdown
---
name: review
description: Review the current branch diff with the shared checklist in prompts/review.md. Use before opening a pull request.
allowed-tools: Read, Bash
---
Read prompts/review.md and follow it exactly on the diff from `git diff main...HEAD`.
If that diff is empty, use `git diff` (uncommitted changes) instead.
```

### prompts/review.md
```markdown
# Review checklist

Review the diff. Report only real problems, most severe first.

Check:
1. Correctness: does it do what the task says? Edge cases?
2. Tests: is each behavior change covered? Do tests fail without the change?
3. Security: secrets, input handling, permissions, injection.
4. Structure: files under 200 lines, one job per file, clear names.
5. Leftovers: debug code, TODOs, unused files.

Output format, one line per finding:
`[high|medium|low] path:line - problem - suggested fix`

End with one line: `Verdict: ready | needs changes`.
```

### tasks/TODO.md
```markdown
# Tasks

Rule: one task per session. Move a task to Done only after tests pass and it is pushed.

## Now
- [ ] T-001 Replace this with the first real task
  - Done when: <an observable test or output>

## Next
- [ ] T-002 <next task>

## Done
- [x] T-000 Create project from the launch kit
```

### scripts/check.sh
```bash
#!/usr/bin/env bash
# Usage: scripts/check.sh test|lint|build
# Same commands for every stack. Override per project with scripts/project-check.sh.
set -euo pipefail
cd "$(dirname "$0")/.."
action="${1:-test}"

if [ -x scripts/project-check.sh ]; then exec scripts/project-check.sh "$action"; fi

run() { echo "+ $*"; "$@"; }

if [ -f package.json ]; then
  case "$action" in
    test)  run npm run test --if-present ;;
    lint)  run npm run lint --if-present ;;
    build) run npm run build --if-present ;;
  esac
elif [ -f pyproject.toml ] || [ -f requirements.txt ]; then
  case "$action" in
    test)  run python3 -m pytest -q || [ $? -eq 5 ] ;;   # 5 = no tests collected
    lint)  if command -v ruff >/dev/null; then run ruff check .; else echo "ruff not installed: skipping lint"; fi ;;
    build) echo "no build step for Python" ;;
  esac
elif [ -f go.mod ]; then
  case "$action" in
    test)  run go test ./... ;;
    lint)  run go vet ./... ;;
    build) run go build ./... ;;
  esac
elif [ -f Cargo.toml ]; then
  case "$action" in
    test)  run cargo test ;;
    lint)  run cargo clippy ;;
    build) run cargo build ;;
  esac
elif [ -f pom.xml ]; then
  case "$action" in
    test)  run mvn -q test ;;
    lint)  echo "no lint configured for Maven" ;;
    build) run mvn -q package -DskipTests ;;
  esac
else
  echo "No stack detected: add scripts/project-check.sh (nothing to $action)"
fi
```

### scripts/init.sh
```bash
#!/usr/bin/env bash
# Usage: scripts/init.sh <project-name> [stack-label]
set -euo pipefail
cd "$(dirname "$0")/.."
name="${1:?usage: scripts/init.sh <project-name> [stack-label]}"
stack="${2:-auto}"
case "$name$stack" in
  *[!A-Za-z0-9._\ -]*) echo "Use letters, digits, . _ - and spaces only" >&2; exit 1 ;;
esac
for f in README.md CLAUDE.md; do
  PN="$name" ST="$stack" perl -pi -e 's/\{\{PROJECT_NAME\}\}/$ENV{PN}/g; s/\{\{STACK\}\}/$ENV{ST}/g' "$f"
done
echo "Initialized $name ($stack). Next: tests/kit-selftest.sh"
```

### scripts/worktree.sh
```bash
#!/usr/bin/env bash
# Usage: scripts/worktree.sh <branch-name>
# Creates a sibling folder with its own branch so a second Claude session can work in parallel.
set -euo pipefail
name="${1:?usage: scripts/worktree.sh <branch-name>}"
base="$(basename "$(git rev-parse --show-toplevel)")"
git worktree add "../$base-$name" -b "$name"
echo "Created ../$base-$name on branch $name. cd there and start a new Claude session."
echo "Remove later with: git worktree remove ../$base-$name"
```

### scripts/headless-review.sh
```bash
#!/usr/bin/env bash
# Non-interactive review of the branch diff (headless mode).
set -euo pipefail
cd "$(dirname "$0")/.."
git diff main...HEAD | claude -p "$(cat prompts/review.md)"
```

### scripts/build-plugin.sh
```bash
#!/usr/bin/env bash
# Copies the project skills into the plugin skeleton so they can be packaged.
set -euo pipefail
cd "$(dirname "$0")/.."
rm -rf plugin/skills
mkdir -p plugin/skills
cp -R .claude/skills/. plugin/skills/
echo "Plugin skills updated in plugin/skills"
```

### tests/kit-selftest.sh
```bash
#!/usr/bin/env bash
# Proves the kit itself works. Run after every change to the kit.
set -uo pipefail
cd "$(dirname "$0")/.."
fail=0
ok()  { echo "PASS $1"; }
bad() { echo "FAIL $1"; fail=1; }

for f in README.md CLAUDE.md .gitignore .claude/settings.json tasks/TODO.md prompts/review.md scripts/check.sh; do
  [ -f "$f" ] && ok "exists $f" || bad "missing $f"
done
for f in scripts/*.sh .claude/hooks/*.sh tests/*.sh; do
  [ -x "$f" ] && ok "executable $f" || bad "not executable $f"
done
for s in task-start task-finish review; do
  [ -f ".claude/skills/$s/SKILL.md" ] && ok "skill $s" || bad "skill $s missing"
done

if command -v jq >/dev/null; then
  jq empty .claude/settings.json 2>/dev/null && ok "settings.json is valid JSON" || bad "settings.json invalid"
  jq empty plugin/.claude-plugin/plugin.json 2>/dev/null && ok "plugin.json is valid JSON" || bad "plugin.json invalid"
else
  bad "jq not installed"
fi

hook() { printf '%s' "$2" | "$1" >/dev/null 2>&1; echo $?; }
[ "$(hook .claude/hooks/protect-files.sh '{"tool_input":{"file_path":"/p/.env"}}')" = "2" ] && ok "protect blocks .env" || bad "protect should block .env"
[ "$(hook .claude/hooks/protect-files.sh '{"tool_input":{"file_path":"/p/README.md"}}')" = "0" ] && ok "protect allows README" || bad "protect should allow README"
[ "$(hook .claude/hooks/gate-tests.sh '{"stop_hook_active":true}')" = "0" ] && ok "gate skips when already retrying" || bad "gate loop guard"
[ "$(KIT_SKIP_GATE=1 hook .claude/hooks/gate-tests.sh '{}')" = "0" ] && ok "gate opt-out works" || bad "gate opt-out"
scripts/check.sh test >/dev/null 2>&1 && ok "check.sh test exits 0" || bad "check.sh test failed"

[ "$fail" = "0" ] && echo "ALL CHECKS PASSED" || { echo "SOME CHECKS FAILED"; exit 1; }
```

### examples/user-level/CLAUDE.md
```markdown
# Personal preferences (copy to ~/.claude/CLAUDE.md)
- Answer in short, plain sentences.
- Explain commands before running anything destructive.
```

### examples/user-level/skills/standup/SKILL.md
```markdown
---
name: standup
description: Turn recent git activity in the current repo into a short standup report (done, doing, blockers). Use when I ask for a standup or daily update.
allowed-tools: Bash
---
Copy this folder to ~/.claude/skills/standup to make it a personal skill that works in every repo.

1. Run `git log --since="1 day ago" --author="$(git config user.name)" --no-merges --pretty=format:'%h %s'`.
   If I give a number of days, use that instead of 1.
2. Run `git status -s` and `git branch --show-current` for work in progress.
3. Write the report in this shape, max 8 lines:
   - Done: what the commits accomplished, grouped by theme (not one line per commit)
   - Doing: the current branch and uncommitted work
   - Blockers: only if the log or status suggests one, otherwise "none"
4. Do not invent work that is not in the log.
```

### docs/WORKFLOW.md
````markdown
# Workflow: one task per session

## The loop
1. **Task:** top item in `tasks/TODO.md`. `git switch -c T-001-short-name`.
2. **Plan:** start Claude Code, run `/task-start`. Review the plan. Nothing is edited yet.
3. **Code:** approve. Tests first when possible. Small steps.
4. **Test:** `scripts/check.sh lint` and `test`. The Stop hook also blocks finishing if tests fail.
5. **Push:** `/task-finish` (asks before commit), then ask before push, then open a pull request.
6. **End the session.** Next task, new session. This keeps context small and cheap.

## Steering (Claude Code features)
- **Plan mode:** scope the work before any edit. Cycle permission modes with Shift+Tab (verify in your version).
- **Compaction:** `/compact` with instructions, for example "keep task id, changed files, failing tests, decisions" (verify arguments). `CLAUDE.md` has a Compaction section as the default.
- **Rewind:** undo a bad turn with the rewind menu (Esc twice, or `/rewind`; verify). Git is the durable history, rewind is for the current session.
- **Hands-on vs autonomous:** stay hands-on for design and risky changes. Allow longer autonomous runs only for tasks with a clear test ("Done when"). Goal and loop style runs: verify the current commands in the docs.

## Parallel work
`scripts/worktree.sh T-002-name` creates a sibling folder and branch. Start a separate Claude session there. Two tasks then never edit the same files.

## Rewinding for real
Tag good versions: `git tag v0.2.0`. Go back with `git checkout v0.2.0` or revert a commit.
````

### docs/PRACTICE.md
```markdown
# Practice path (basics first, then what depends on them)

"Verify" = check the exact command in the docs for your version.

| # | Concept | Where | Exercise | Done when |
|---|---|---|---|---|
| **Level 1: foundations** | | | | |
| 1 | Lean CLAUDE.md, prove it loads | CLAUDE.md | Start a session, ask "kit canary", run /memory | Answer is BLUE-HERON-42 and /memory lists the file |
| 2 | Store a project fact, recall it | /memory | Tell Claude "remember: releases ship on Fridays". Check where it was saved. New session, ask about releases | The fresh session answers correctly |
| 3 | Local vs project vs user scope | .claude/settings.local.json.example, examples/user-level/ | Put the same rule at each level, see which applies | You can say which file won and why |
| 4 | Permission rules | .claude/settings.json | Ask Claude to read .env and to force-push | Both denied; scripts/check.sh test runs without a prompt |
| 5 | Permission modes | session | Cycle modes (verify shortcut); try plan mode | Plan mode edits nothing |
| 6 | Plan mode to scope work | /task-start | Run it on T-001 | A plan appears, no file changed |
| 7 | Commit only after approval | settings ask rules, /task-finish | Finish a task | Claude asks before commit and before push |
| 8 | Direct compaction | CLAUDE.md "Compaction" | Long session, then /compact with instructions | Summary keeps task id and failing tests |
| 9 | Rewind to course-correct | session | Let Claude make a wrong edit, rewind | File restored |
| **Level 2: skills and hooks** | | | | |
| 10 | Reusable review prompt | prompts/review.md, /review | Run on a branch with a deliberate bug | Bug reported with path:line |
| 11 | Repeated task into a command | /task-finish | Use it for 3 tasks, then tweak the skill | Behavior changes after your edit |
| 12 | Personal standup skill | examples/user-level/skills/standup | Copy to ~/.claude/skills, run in two repos | Report differs per repo |
| 13 | PostToolUse hook logs written files | log-written-files.sh | Let Claude edit a file | Path appears in .claude/logs/written-files.log |
| 14 | Hook that enforces a rule | protect-files.sh | Ask Claude to edit .env | Blocked with the message |
| 15 | Gate a turn on real test results | gate-tests.sh | Break a test, ask for a tiny edit | Claude cannot finish until tests pass |
| 16 | Permission rules plus sandbox policy | settings.json | Read the sandbox docs, enable it (verify), repeat exercise 4 | Writes outside the project are refused |
| **Level 3: parallel and automated** | | | | |
| 17 | Worktrees | scripts/worktree.sh | Two sessions, two tasks | No file collisions, two branches |
| 18 | Headless mode | scripts/headless-review.sh | Run it on a branch | Review printed with no prompts |
| 19 | Cloud scheduled tasks | docs/AUTOMATION.md | Schedule the review prompt (verify feature) | A scheduled run produces output |
| 20 | Managed review on pull requests | docs/optional/claude-review.yml | Add the secret, copy the workflow | A PR gets a review comment |
| 21 | Verify unsupervised runs | docs/AUTOMATION.md | Apply the checklist to exercise 19 or 20 | Checklist items all answered |
| 22 | Hands-on vs autonomous runs | docs/WORKFLOW.md | Run one task each way | You can say which fit and why |
| 23 | Package a plugin / install a third-party one | plugin/, scripts/build-plugin.sh | Build, install locally (verify flag), then try a third-party plugin | Skills appear from the plugin |
```

### docs/AUTOMATION.md
````markdown
# Automation and verification

## Headless
Run Claude without a chat: `scripts/headless-review.sh` pipes the diff into `claude -p` with the shared review prompt. Use it when a job must live inside your own pipeline.

## Cloud scheduled tasks
Run a prompt on a schedule on Anthropic's infrastructure (verify availability and setup in the docs). Good first job: a weekly dependency or TODO review using `prompts/review.md`.

## Pull request review
Copy `docs/optional/claude-review.yml` to `.github/workflows/`. Add the `ANTHROPIC_API_KEY` repository secret. Check the action's README for current inputs first.

## Verify in proportion to how little you watched
- Watched live: skim the diff.
- Ran while you did something else: read the full diff and run `scripts/check.sh test` yourself.
- Ran unattended (scheduled or in CI): require passing tests, a review pass, and read the output before merging. Never merge on the run's own claim of success.
- Always: secrets untouched (`git diff` shows no `.env`), and nothing pushed that you did not approve.
````

### docs/optional/claude-review.yml
```yaml
# Optional. Copy to .github/workflows/ after checking the action's README for current inputs.
name: claude-review
on:
  pull_request:
    types: [opened, synchronize]
permissions:
  contents: read
  pull-requests: write
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "Review this pull request using the checklist in prompts/review.md"
```

### .github/workflows/ci.yml
```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Add stack setup here, e.g. actions/setup-node@v4 or actions/setup-python@v5
      - run: tests/kit-selftest.sh
      - run: scripts/check.sh lint
      - run: scripts/check.sh test
      - run: scripts/check.sh build
```

### .github/PULL_REQUEST_TEMPLATE.md
```markdown
## Task
T-___

## Checks
- [ ] scripts/check.sh test passes
- [ ] /review done, findings handled
- [ ] tasks/TODO.md updated
```

### plugin/.claude-plugin/plugin.json
```json
{
  "name": "launch-kit-tools",
  "version": "0.1.0",
  "description": "Session workflow skills from the launch kit",
  "author": { "name": "YOUR NAME" }
}
```
Verify the current manifest fields in the plugin docs. Run `scripts/build-plugin.sh` to copy the skills into `plugin/skills/`.

## 5. Files I need from you
None. If a check fails, paste the failing `FAIL` line and the file it names.

## 6. Important: I could not run anything
I could not run any of these scripts or Claude Code here, so none of it is tested. Please check:
- **`tests/kit-selftest.sh`** prints `PASS` for every line and ends with `ALL CHECKS PASSED`. A `FAIL ... not executable` line means you skipped the `chmod +x` step.
- **`git tag`** shows `v0.1.0` after Step 3.
- **In Claude Code, "kit canary"** answers `BLUE-HERON-42`. If not, `CLAUDE.md` is not loading, so check that you started the session in the repo root.
- **Asking Claude to edit `.env`** is refused by the hook.
- **Hook paths on a Mac:** if a hook fails with "permission denied", the script lost its executable bit. Re-run the `chmod +x` command.
- **Items marked "verify"** (plan-mode shortcut, `/compact` arguments, rewind, sandbox, scheduled tasks, plugin install flag, GitHub Action inputs, `stop_hook_active`) need a check in the docs for your version before you rely on them.