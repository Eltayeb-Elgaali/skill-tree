# Task: Run a Two-Task Fleet


```bash
cat /root/fleet/app.py 
"""A tiny inventory app for the fleet lab."""

STOCK = {"widget": 4, "gadget": 9}

def in_stock(name):
    return STOCK.get(name, 0) > 0

if __name__ == "__main__":
    print(in_stock("widget"))
```



The repository at `/root/fleet` holds a small inventory app. Run two agent tasks against it in parallel, fully isolated, and land each result on its own branch.

## Steps to complete

* Create two worktrees of `/root/fleet`: one at `/root/fleet-docs` checking out a new branch `task-docs`, one at `/root/fleet-tests` checking out a new branch `task-tests`.
* From inside `/root/fleet-docs`, run a headless claude prompt that reads `app.py` and describes it. The reply's first line must be exactly `FLEET DOCS`; redirect it into `/root/fleet-docs/DOCS.md`.
* From inside `/root/fleet-tests`, run a headless prompt that proposes a test for the app. First line exactly `FLEET TESTS`; redirect into `/root/fleet-tests/TESTS.md`. Launch both runs in parallel with the shell job control from the fleet concept node if you want the fleet experience.
* Stage and commit each file inside its own worktree, so each commit lands on its task branch.

When you finish, `/root/fleet` must contain neither `DOCS.md` nor `TESTS.md`; only the branches carry them. That isolation is what the fleet exists for.

## Given: `/root/fleet/app.py`

```python
"""A tiny inventory app for the fleet lab."""

STOCK = {"widget": 4, "gadget": 9}

def in_stock(name):
    return STOCK.get(name, 0) > 0

if __name__ == "__main__":
    print(in_stock("widget"))
```

---

# Solution

## 1. Create the two worktrees

```bash
cd /root/fleet
git worktree add -b task-docs  /root/fleet-docs
git worktree add -b task-tests /root/fleet-tests
```

Verify:

```bash
git worktree list
```

## 2. Run both headless claude prompts in parallel

Headless mode is `claude -p "<prompt>"`. Each subshell `cd`s into its own worktree and is backgrounded with `&`; `wait` blocks until both finish.

```bash
( cd /root/fleet-docs && claude -p \
  "Read app.py and describe what it does. Your reply's first line must be exactly: FLEET DOCS. Output only the reply text, no code fences around the whole reply." \
  > /root/fleet-docs/DOCS.md ) &

( cd /root/fleet-tests && claude -p \
  "Read app.py and propose a test for it. Your reply's first line must be exactly: FLEET TESTS. Output only the reply text, no code fences around the whole reply." \
  > /root/fleet-tests/TESTS.md ) &

wait
```

Check the first lines (must be exact):

```bash
head -n1 /root/fleet-docs/DOCS.md     # FLEET DOCS
head -n1 /root/fleet-tests/TESTS.md   # FLEET TESTS
```

If the model added any preamble or wrapped the reply in a fence, fix the file so line 1 is exactly the required string (e.g. `sed -i '1{/^FLEET DOCS$/!d}' ...` is not safe; re-run the prompt instead).

## 3. Stage and commit inside each worktree

```bash
cd /root/fleet-docs  && git add DOCS.md  && git commit -m "Add DOCS.md describing app.py"
cd /root/fleet-tests && git add TESTS.md && git commit -m "Add TESTS.md proposing a test for app.py"
```

## 4. Verify isolation

```bash
cd /root/fleet
ls DOCS.md TESTS.md 2>&1          # both: No such file or directory
git status --short                # clean
git log --oneline task-docs  -1
git log --oneline task-tests -1
git show task-docs:DOCS.md   | head -n1   # FLEET DOCS
git show task-tests:TESTS.md | head -n1   # FLEET TESTS
```

## Why it works

* `git worktree add -b <branch> <path>` creates a new branch and checks it out in a separate directory sharing the same object store, so each task has its own working tree and index.
* Output files are written with absolute paths into each worktree, never into `/root/fleet`.
* Commits made inside a worktree land on that worktree's checked-out branch (`task-docs` / `task-tests`), leaving the main checkout untouched.