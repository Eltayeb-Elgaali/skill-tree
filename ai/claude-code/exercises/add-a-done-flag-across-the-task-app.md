# Add a done flag across the task app

# Task: Ship a `done` feature with plan, execute, verify

## Task

`/root/taskcli` holds a small task tracker: `storage.py` (JSON persistence) and `cli.py` (commands `add` and `list`). Drive Claude Code through the full plan, execute, verify cycle to ship one feature that spans the app and its tests.

**Feature specification**

- `python3 cli.py done 1` from `/root/taskcli` marks the task with id 1 as done and persists that.
- The list command prefixes every done task with `[x] ` and every open task with `[ ] `, followed by the id, a period, and the title. A done task with id 1 must render as `[x] 1. <title>`.
- `/root/taskcli/test_done.py` is a unittest module covering the done flow (add a task, mark it done, assert the stored task is done). It must pass when run as a module with the unittest runner from `/root/taskcli`.

**Ground rules**

- Start with a plan run and check which files the agent intends to touch before letting it edit.
- Verify by running the test and the three commands yourself, not by trusting the agent's summary.

---

## Purpose (the idea this task introduces)

A feature that spans storage, a CLI and a test needs a rhythm, not one casual prompt:

| Beat | What you do | Why |
|---|---|---|
| 1. Plan | Run Claude with `--permission-mode plan` (it cannot edit) and read the file list | Fixing a wrong plan costs one sentence, fixing wrong edits costs cleanup |
| 2. Execute | Run Claude with `--permission-mode acceptEdits`, one run for the whole feature | Storage, CLI and test stay consistent with each other |
| 3. Verify | Run the test and the commands yourself | "Done" from the agent is a claim, a passing test is evidence |

---

## Solution, step by step

### Step 0: Look at the starting state

```bash
cd /root/taskcli
ls
```

Expected: `cli.py` and `storage.py` only. There is no `test_done.py` and no `tasks.json` yet (it is created by the first `add`).

### Step 1: Plan run (nothing can be edited)

```bash
cd /root/taskcli
claude -p --permission-mode plan "Add a done feature to this task app. 'python3 cli.py done 1' must mark task 1 as done and persist it. The list command must print '[x] <id>. <title>' for done tasks and '[ ] <id>. <title>' for open tasks. Also add test_done.py, a unittest module that adds a task, marks it done and asserts the stored task is done. Do not edit anything. List every file you would change or create and what changes in each."
```

**Check the file list.** Expected:

| File | Expected change |
|---|---|
| `storage.py` | New function that marks a task done by id and saves |
| `cli.py` | New `done` command, `add` stores `"done": false`, `list` prints the `[x] ` / `[ ] ` prefix |
| `test_done.py` | New file (create) |

If the plan names any other file, repeat the plan run with a correction such as "Only touch storage.py, cli.py and test_done.py." Do not continue until the list is right.

### Step 2: Execute run (edits allowed, whole feature in one run)

A headless `-p` run starts fresh and does not remember the plan run, so the prompt restates everything.

```bash
cd /root/taskcli
claude -p --permission-mode acceptEdits "Implement this feature in /root/taskcli, touching only storage.py, cli.py and the new test_done.py. (1) storage.py: add a function mark_done(task_id) that sets the task's 'done' field to true, saves, and returns True, or returns False if the id does not exist. (2) cli.py: new tasks get 'done': false; add the command 'python3 cli.py done <id>' (print 'done <id>', or an error message and exit code 1 for a missing or unknown id); change list to print '[x] <id>. <title>' for done tasks and '[ ] <id>. <title>' for open ones, treating tasks without a 'done' field as open. (3) test_done.py: a unittest module that points storage.DB at a temporary file, adds a task, marks it done, and asserts the stored task is done. Keep add and list working."
```

### Step 3: Verify yourself

**3a. Run the test module (expect `OK`):**

```bash
cd /root/taskcli
python3 -m unittest test_done
```

**3b. Run the three commands by hand:**

```bash
cd /root/taskcli
python3 cli.py add "write report"
python3 cli.py done 1
python3 cli.py list
```

Expected output, line by line:

```
added 1
done 1
[x] 1. write report
```

**3c. Check an open task and the error path:**

```bash
python3 cli.py add "second task"
python3 cli.py list
python3 cli.py done 99
echo "exit=$?"
```

Expected:

```
added 2
[x] 1. write report
[ ] 2. second task
no such task: 99
exit=1
```

**3d. Check which files changed:**

```bash
ls
```

Expected: `cli.py`, `storage.py`, `test_done.py`, `tasks.json` (created by your manual commands), and `__pycache__`.

### Step 4: If something fails

Paste the full traceback back to the agent in a new execute run, together with the restated feature, then repeat Step 3. You can also compare your files with the reference versions below.

### Design decisions

1. **Plan before edit.** `--permission-mode plan` makes edits impossible, so the file list is a safe preview.
2. **One execute run for the whole feature,** so storage, CLI and test agree on the field name `done`.
3. **The prompt restates the plan,** because each `claude -p` run is independent.
4. **The test patches `storage.DB`.** `load()` and `save()` read the module variable `DB` each time they run, so pointing it at a temporary file keeps real data untouched.
5. **Missing `done` field counts as open** (`t.get("done", False)`), so tasks saved before this feature keep working.
6. **`mark_done` returns True or False,** so the CLI can report an unknown id with exit code 1.
7. **You run the verification,** because the agent's "done" is only a claim.

---

## Source files

Reference versions. The agent writes these in Step 2. Use them to compare, or type them in directly.

### `/root/taskcli/storage.py`

```python
import json
import os

DB = os.path.join(os.path.dirname(os.path.abspath(__file__)), "tasks.json")

def load():
    if not os.path.exists(DB):
        return []
    with open(DB) as f:
        return json.load(f)

def save(tasks):
    with open(DB, "w") as f:
        json.dump(tasks, f, indent=2)

def mark_done(task_id):
    tasks = load()
    for t in tasks:
        if t["id"] == task_id:
            t["done"] = True
            save(tasks)
            return True
    return False
```

### `/root/taskcli/cli.py`

```python
import sys
from storage import load, save, mark_done

def add(title):
    tasks = load()
    tasks.append({"id": len(tasks) + 1, "title": title, "done": False})
    save(tasks)
    print(f"added {len(tasks)}")

def list_tasks():
    for t in load():
        mark = "[x] " if t.get("done", False) else "[ ] "
        print(f"{mark}{t['id']}. {t['title']}")

def done(arg):
    try:
        task_id = int(arg)
    except (TypeError, ValueError):
        print("usage: cli.py done <id>")
        sys.exit(1)
    if mark_done(task_id):
        print(f"done {task_id}")
    else:
        print(f"no such task: {task_id}")
        sys.exit(1)

if __name__ == "__main__":
    cmd = sys.argv[1] if len(sys.argv) > 1 else "list"
    if cmd == "add":
        add(" ".join(sys.argv[2:]))
    elif cmd == "list":
        list_tasks()
    elif cmd == "done":
        done(sys.argv[2] if len(sys.argv) > 2 else None)
    else:
        print("unknown command")
        sys.exit(1)
```

### `/root/taskcli/test_done.py`

```python
import contextlib
import io
import os
import tempfile
import unittest

import cli
import storage


class DoneFlowTest(unittest.TestCase):
    def setUp(self):
        self.tmp = tempfile.TemporaryDirectory()
        self._orig_db = storage.DB
        storage.DB = os.path.join(self.tmp.name, "tasks.json")

    def tearDown(self):
        storage.DB = self._orig_db
        self.tmp.cleanup()

    def test_mark_done_persists(self):
        with contextlib.redirect_stdout(io.StringIO()):
            cli.add("write report")
        self.assertFalse(storage.load()[0]["done"])
        self.assertTrue(storage.mark_done(1))
        self.assertTrue(storage.load()[0]["done"])

    def test_unknown_id_returns_false(self):
        self.assertFalse(storage.mark_done(99))

    def test_list_prefixes(self):
        with contextlib.redirect_stdout(io.StringIO()):
            cli.add("write report")
            cli.add("second task")
        storage.mark_done(1)
        out = io.StringIO()
        with contextlib.redirect_stdout(out):
            cli.list_tasks()
        self.assertEqual(
            out.getvalue().splitlines(),
            ["[x] 1. write report", "[ ] 2. second task"],
        )


if __name__ == "__main__":
    unittest.main()
```