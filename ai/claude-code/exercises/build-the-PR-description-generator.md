# Lab: Generate a PR Description with `prdesc.sh`

## Task

The repo `/root/projects/imgtool` has a branch `feature/resize-cache` sitting two commits ahead of `main`. There is no forge on this machine, so the PR description is produced locally, the same way a CI job would generate it before posting.

### The script

Create `/root/projects/imgtool/prdesc.sh`, executable. It must gather the branch's commits and its three-dot diff against `main` with git, then call `claude` headlessly to write `/root/projects/imgtool/PR_DESCRIPTION.md`.

### The output file

- First line starting with `# PR:`
- Sections `## Summary`, `## Changes`, and `## Labels`
- The Changes section names both changed files: `resize.py` and `cache.py`
- The Labels section carries exactly one of: `feature`, `bugfix`, `refactor`, `docs`

Run the script so the file exists.

## Solution

### `prdesc.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

cd /root/projects/imgtool

BASE=main
BRANCH=feature/resize-cache

# Facts come from git, not from the model
COMMITS=$(git log --oneline "$BASE..$BRANCH")   # two dots: the branch's own commits
FILES=$(git diff --name-only "$BASE...$BRANCH") # three dots: changes since the merge base
DIFF=$(git diff "$BASE...$BRANCH")

PROMPT="Write a pull request description in markdown, using exactly this structure:
- First line: '# PR: ' followed by a short title
- '## Summary': a few sentences on what changed and why
- '## Changes': one line per changed file, naming each file
- '## Labels': exactly one word from: feature, bugfix, refactor, docs

Output only the markdown, with no code fences or extra commentary.

Commits:
$COMMITS

Changed files:
$FILES

Diff:
$DIFF"

claude -p "$PROMPT" > PR_DESCRIPTION.md
```

### Make it executable and run it

```bash
cd /root/projects/imgtool
chmod +x prdesc.sh
./prdesc.sh
```

### Spot-check

```bash
head -1 PR_DESCRIPTION.md                         # must start with: # PR:
grep -c -E "^## (Summary|Changes|Labels)" PR_DESCRIPTION.md   # expect 3
grep -q "resize.py" PR_DESCRIPTION.md && echo "ok resize.py"
grep -q "cache.py"  PR_DESCRIPTION.md && echo "ok cache.py"
sed -n '/^## Labels/,$p' PR_DESCRIPTION.md        # exactly one label
```

### Why it works

- `git log --oneline main..feature/resize-cache` (two dots) lists only the branch's commits.
- `git diff main...feature/resize-cache` (three dots) shows only the branch's changes since the merge base, which is the diff a PR shows.
- The script supplies the commits, file list, diff, and structure markers; the model only writes the prose.

### Expected `PR_DESCRIPTION.md` (example)

```md
# PR: Add result cache to resize computations

## Summary

Adds a small in-memory cache so repeated resize calls with the same
dimensions return instantly instead of recomputing. The cache is capped at
128 entries and evicts the oldest entry when full.

## Changes

- `cache.py`: new module with `get` and `put` backed by a dict, capped at 128 entries.
- `resize.py`: `resize()` now checks the cache first and stores each result.

## Labels

feature
```

## Source files

### `cache.py`

```python
"""Result cache for expensive resize computations."""

_CACHE = {}
_MAX_ENTRIES = 128


def get(key):
    return _CACHE.get(key)


def put(key, value):
    if len(_CACHE) >= _MAX_ENTRIES:
        _CACHE.pop(next(iter(_CACHE)))
    _CACHE[key] = value
    return value
```

### `resize.py`

```python
import cache


def resize(width, height, max_side):
    """Return new (width, height) fitting max_side, keeping aspect ratio."""
    key = (width, height, max_side)
    hit = cache.get(key)
    if hit is not None:
        return hit
    scale = max_side / max(width, height)
    if scale >= 1:
        result = (width, height)
    else:
        result = (int(width * scale), int(height * scale))
    return cache.put(key, result)
```


```bash
Your generator runs a git diff between main and the feature branch using the three-dot spelling. What does that diff contain?


Only the changes the feature branch made since it diverged from main ✓

The list of commits unique to the feature branch

The changes main accumulated while the branch was in progress

Every difference between the two branch tips, in both directions




Correct
Three dots diff from the merge base to the feature tip, which is precisely the branch's own work and precisely what a PR describes. Tip-to-tip comparison is the two-dot diff, and it would pollute the description with unrelated changes that landed on main. Listing the branch's commits is the job of a two-dot log range, not a diff.

Only the changes the feature branch made since it diverged from main.
Three dots in git diff main...feature/resize-cache compare the merge base (the commit where the branch diverged) against the feature tip. Anything that landed on main afterward is excluded, which is why this is the diff a PR shows.
The other options are wrong because:
List of commits unique to the branch: that is git log --oneline main..feature/resize-cache (two dots, in git log), not a diff.
Changes main accumulated: those would show up in the reverse direction, git diff feature/resize-cache...main.
Every difference between the two tips: that is the two-dot git diff main feature/resize-cache, which drags in unrelated main-side changes.
```