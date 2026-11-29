# Lab: A Commit-and-Changelog Bot for webhookd


```bash
Explanation

The idea: the script does the git steps, and the model writes only the commit message text.
Order matters:
Stage everything, then capture the staged diff and the file list.
Send the diff to claude -p on stdin and redirect its stdout into COMMIT_MSG.txt. No Write permission is needed, and the script controls the file.
Strip stray fence lines, then check the prefix with grep. Add any missing filenames, so “names every changed file” is guaranteed.
Insert one bullet under ## Unreleased with awk (no model needed).
Stage again, because the changelog and message file changed, then run git commit -F COMMIT_MSG.txt.
Notes:
The repo needs a baseline commit already, since “at least two commits” counts it.
bot.sh is untracked, so the first run commits it too and names it in the message. That is expected.
```



## Task

`/root/projects/webhookd` has uncommitted changes: retry logic in `sender.py` and new values in `config.json`. Write a headless script that turns a pending diff into a commit message and a changelog entry, then run it on this repo.

### The script

Create `/root/projects/webhookd/bot.sh`, executable, which:

- stages all changes and captures the staged diff
- calls `claude` headlessly to write `/root/projects/webhookd/COMMIT_MSG.txt` from that diff; the subject line must start with `feat:`, `fix:`, `chore:`, `refactor:`, or `docs:` and the message must name every changed file, with no markdown fences around it
- inserts an entry naming the changed files under the `## Unreleased` heading in `/root/projects/webhookd/CHANGELOG.md`
- commits everything using the generated message file

### After one run

The repo must show at least two commits, a clean working tree, and a HEAD subject carrying one of the conventional prefixes.

## Source files (starting state)

### `CHANGELOG.md`

```markdown
# Changelog

## Unreleased

## 0.1.0

- Initial webhook sender.
```

### `config.json`

```json
{
  "timeout_seconds": 10,
  "max_attempts": 3
}
```

### `sender.py`

```python
import json
import time
import urllib.request


def send(url, payload, timeout=10, attempts=3):
    req = urllib.request.Request(
        url,
        data=json.dumps(payload).encode(),
        headers={"Content-Type": "application/json"},
    )
    last_error = None
    for attempt in range(attempts):
        try:
            with urllib.request.urlopen(req, timeout=timeout) as resp:
                return resp.status
        except OSError as err:
            last_error = err
            time.sleep(2 ** attempt)
    raise last_error
```

## Solution

### Step 1: Check the starting state (no script)

```bash
cd /root/projects/webhookd
git log --oneline          # a baseline commit must exist (it counts as commit #1)
git status --porcelain     # should list sender.py and config.json as changed
```

If `git log` shows no commits, the repo has no baseline. Ask for help before continuing, because the check needs two commits.

### Step 2: Write the script `bot.sh` (SCRIPT TO WRITE)

Create the file `/root/projects/webhookd/bot.sh` with this content. Either paste the whole block below into the terminal, or save the content in an editor.

```bash
cat > /root/projects/webhookd/bot.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"

# Nothing pending? Nothing to do.
if [ -z "$(git status --porcelain)" ]; then
  echo "Nothing to commit."
  exit 0
fi

# Make sure git has an identity (only sets it if missing)
git config user.name  >/dev/null || git config user.name  "webhookd-bot"
git config user.email >/dev/null || git config user.email "bot@example.com"

# A. Stage everything and capture the staged diff
git add -A
FILES=$(git diff --cached --name-only)
DIFF=$(git diff --cached)
FILE_LIST=$(echo "$FILES" | paste -sd' ' -)

# B. The model writes only the message text (stdout -> file)
PROMPT="Write a git commit message for the staged diff on stdin. Rules: the subject line (max 72 chars) must start with one of feat:, fix:, chore:, refactor:, docs:. Then a blank line, then a short body that names every one of these changed files: $FILE_LIST. Output only the message text, with no markdown fences and no commentary."
printf '%s\n' "$DIFF" | claude -p "$PROMPT" > COMMIT_MSG.txt

# C. Clean up: drop fence lines and leading blank lines
sed -i '/^[`][`][`]/d' COMMIT_MSG.txt
sed -i '/./,$!d' COMMIT_MSG.txt

# D. Check the subject prefix
if ! head -n 1 COMMIT_MSG.txt | grep -Eq '^(feat|fix|chore|refactor|docs):'; then
  echo "Subject line has no conventional prefix" >&2
  exit 1
fi

# E. Guarantee every changed file is named in the message
for f in $FILES; do
  if ! grep -qF "$f" COMMIT_MSG.txt; then
    printf '\n- %s\n' "$f" >> COMMIT_MSG.txt
  fi
done

# F. Changelog entry (no model needed): one bullet under "## Unreleased"
ENTRY="- Changed: $(echo "$FILES" | paste -sd, - | sed 's/,/, /g')"
awk -v entry="$ENTRY" '
  { print }
  /^## Unreleased/ { print ""; print entry }
' CHANGELOG.md > CHANGELOG.md.tmp && mv CHANGELOG.md.tmp CHANGELOG.md

# G. Stage the changelog and message file, then commit from the file
git add -A
git commit -F COMMIT_MSG.txt
EOF
```

What the script does, in order (A to G in the comments):
1. Stages all changes and captures the staged diff and file list.
2. Sends the diff to `claude -p` on stdin; stdout is saved to `COMMIT_MSG.txt`.
3. Removes any markdown fence lines.
4. Checks the subject starts with a conventional prefix.
5. Appends any changed file the model forgot to name.
6. Inserts one bullet under `## Unreleased` (plain `awk`, no model).
7. Commits with `git commit -F COMMIT_MSG.txt`.

### Step 3: Make it executable (no script)

```bash
chmod +x /root/projects/webhookd/bot.sh
```

### Step 4: Run the script (no script to write)

```bash
cd /root/projects/webhookd
./bot.sh
```

`bot.sh` and `COMMIT_MSG.txt` are new files, so this first run commits them too and names them in the message. That is expected.

### Step 5: Verify the result (no script)

```bash
cd /root/projects/webhookd

test -x bot.sh && echo "bot.sh executable"
test "$(git rev-list --count HEAD)" -ge 2 && echo "commits ok"
git status --porcelain                                          # expect: no output
git log -1 --format=%s | grep -E '^(feat|fix|chore|refactor|docs):'
grep -F 'sender.py'   COMMIT_MSG.txt
grep -F 'config.json' COMMIT_MSG.txt
grep '[`][`][`]' COMMIT_MSG.txt                                 # expect: no output
sed -n '/^## Unreleased/,/^## 0.1.0/p' CHANGELOG.md | grep -F 'sender.py'
```

Expected `CHANGELOG.md`:

```markdown
# Changelog

## Unreleased

- Changed: CHANGELOG.md, COMMIT_MSG.txt, bot.sh, config.json, sender.py

## 0.1.0

- Initial webhook sender.
```

The exact bullet depends on which files were pending when the script ran. It must include `sender.py` and `config.json`.

### Step 6: Test that a rerun is safe (no script)

```bash
./bot.sh    # expect: "Nothing to commit." and exit code 0
```
### Verify

```bash
cd /root/projects/webhookd

# executable script
test -x bot.sh && echo "bot.sh executable"

# at least two commits
test "$(git rev-list --count HEAD)" -ge 2 && echo "commits ok"

# clean working tree (expect no output)
git status --porcelain

# HEAD subject has a conventional prefix
git log -1 --format=%s | grep -E '^(feat|fix|chore|refactor|docs):'

# message names every changed file
grep -F 'sender.py'  COMMIT_MSG.txt
grep -F 'config.json' COMMIT_MSG.txt

# no markdown fences in the message (expect no output)
grep '[`][`][`]' COMMIT_MSG.txt

# changelog entry sits under Unreleased
sed -n '/^## Unreleased/,/^## 0.1.0/p' CHANGELOG.md | grep -F 'sender.py'
```

Also test that it is safe to rerun:

```bash
./bot.sh    # expect: "Nothing to commit." and exit code 0
```