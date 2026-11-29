# Generate a verified README - Document `taskq` with Claude Code

## Task

`/root/projects/taskq` is a small task queue module with no documentation. Use Claude Code to read `taskq.py` and `cli.py` and generate `/root/projects/taskq/README.md`.

### Requirements

- First line exactly `# TASKQ`.
- A `## Usage` section showing how the CLI is invoked.
- A `## API` section documenting each public function by name: `add_task`, `list_tasks`, `complete_task`, and `stats`.
- The document must state which file tasks are persisted in. The answer is in the source, so the agent has to read it.

Spot-check the finished document against the code before submitting. A claim the source contradicts means the doc needs another pass.

## Solution

### Command

```bash
cd /root/projects/taskq
claude -p "Read taskq.py and cli.py first. Then write a README.md for this project. \
Requirements: the first line must be exactly '# TASKQ'; include a '## Usage' section \
showing how the CLI is invoked; include a '## API' section documenting add_task, \
list_tasks, complete_task and stats by name; state which file tasks are persisted in. \
Only document what the source actually contains." \
  --allowedTools "Read,Glob,Grep" > README.md
```

### Spot-check

```bash
head -1 README.md                       # must be: # TASKQ
grep -c "## Usage" README.md
grep -c "## API" README.md
for f in add_task list_tasks complete_task stats; do grep -q "$f" README.md && echo "ok $f"; done
grep -n "tasks.json" README.md taskq.py # persistence file appears in both
```

### Expected `README.md`

```md
# TASKQ

A small task queue module with a command-line interface.

## Usage

Run the CLI from the project directory:

    python cli.py add Write the report   # add a task
    python cli.py                        # list open tasks (default)
    python cli.py done 1                 # mark task #1 done
    python cli.py stats                  # show counts

## API

Import with `import taskq`.

### `add_task(title, priority="normal")`

Adds a task and returns it as a dict with `id`, `title`, `priority`, and `done`. `priority` is `low`, `normal`, or `high`.

### `list_tasks(include_done=False)`

Returns open tasks, or every task when `include_done` is `True`.

### `complete_task(task_id)`

Marks a task done. Returns `True` on success, `False` if the id is unknown.

### `stats()`

Returns a dict of counts: `total`, `done`, `open`.

## Storage

Tasks are persisted as JSON in `tasks.json`, located in the same directory as `taskq.py`.
```

## Source files

### `cli.py`

```python
import sys

import taskq


def main():
    cmd = sys.argv[1] if len(sys.argv) > 1 else "list"
    if cmd == "add":
        task = taskq.add_task(" ".join(sys.argv[2:]) or "untitled")
        print(f"added #{task['id']}")
    elif cmd == "done":
        ok = taskq.complete_task(int(sys.argv[2]))
        print("ok" if ok else "no such task")
    elif cmd == "stats":
        print(taskq.stats())
    else:
        for t in taskq.list_tasks():
            print(f"#{t['id']} [{t['priority']}] {t['title']}")


if __name__ == "__main__":
    main()
```

### `taskq.py`

```python
import json
import os

DB_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "tasks.json")


def _load():
    if not os.path.exists(DB_PATH):
        return []
    with open(DB_PATH) as f:
        return json.load(f)


def _save(tasks):
    with open(DB_PATH, "w") as f:
        json.dump(tasks, f, indent=2)


def add_task(title, priority="normal"):
    """Add a task and return it. priority is low, normal, or high."""
    tasks = _load()
    task = {"id": len(tasks) + 1, "title": title, "priority": priority, "done": False}
    tasks.append(task)
    _save(tasks)
    return task


def list_tasks(include_done=False):
    """Return open tasks, or every task when include_done is True."""
    tasks = _load()
    if include_done:
        return tasks
    return [t for t in tasks if not t["done"]]


def complete_task(task_id):
    """Mark a task done. Returns False when the id is unknown."""
    tasks = _load()
    for t in tasks:
        if t["id"] == task_id:
            t["done"] = True
            _save(tasks)
            return True
    return False


def stats():
    """Return counts: total, done, open."""
    tasks = _load()
    done = sum(1 for t in tasks if t["done"])
    return {"total": len(tasks), "done": done, "open": len(tasks) - done}
```