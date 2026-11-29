# Migrate markdownlite from v1 to v2

```bash
Explanation

What changed in v2: to_html(text) was removed and replaced by convert(text, list_wrapper="ul"). Output for headings, list items, and paragraphs is unchanged, and the default wrapper "ul" matches v1 behavior.
The migration has only three edits in app.py:
Point sys.path at libs/markdownlite_v2 instead of libs/markdownlite_v1.
Replace the call markdownlite.to_html(text) with markdownlite.convert(text).
Leave no mention of to_html or markdownlite_v1 anywhere in the file (the grader greps for both).
Call-site inventory: there is exactly one use of the old API, in render_note in app.py. test_app.py only calls app.render_note, never the library, so it passes unchanged on v2. That is the “tests define done” idea from the topic.
MIGRATION.md must start with the exact line # MIGRATION NOTES and name both to_html (removed) and convert (replacement).
```


# Lab: Migrate notes to markdownlite 2.x

## Task

`/root/projects/notes` renders notes to HTML through a vendored library, markdownlite 1.2.0, pinned via a path entry in `app.py`. Version 2.0.1 is already vendored next to it under `/root/projects/notes/libs/markdownlite_v2`, along with its release notes in `CHANGES.md`. Use Claude Code to migrate the app to v2.

### Requirements

- `app.py` must resolve markdownlite 2.x and contain no references to the removed v1 API or the v1 folder.
- `/root/projects/notes/test_app.py` stays untouched and must pass after the migration.
- Write `/root/projects/notes/MIGRATION.md`, first line exactly `# MIGRATION NOTES`, naming the removed function and its replacement.

Have the agent read the release notes and list the call sites before it edits. There is no network access; both versions are already on disk.

## Source files (starting state)

### `app.py`

```python
import os
import sys

sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), "libs", "markdownlite_v1"))

import markdownlite


def render_note(text):
    return markdownlite.to_html(text)


if __name__ == "__main__":
    print(render_note(sys.stdin.read()))
```

### `libs/markdownlite_v1/markdownlite.py`

```python
__version__ = "1.2.0"


def to_html(text):
    out = []
    items = []
    for line in text.splitlines():
        if line.startswith("# "):
            out.append("<h1>%s</h1>" % line[2:])
        elif line.startswith("- "):
            items.append("<li>%s</li>" % line[2:])
        elif line.strip():
            out.append("<p>%s</p>" % line)
    if items:
        out.append("<ul>%s</ul>" % "".join(items))
    return "\n".join(out)
```

### `libs/markdownlite_v2/CHANGES.md`

```markdown
# markdownlite 2.0 release notes

- BREAKING: to_html(text) was removed. Use convert(text) instead.
- convert accepts an optional list_wrapper argument, default "ul".
- Output for headings, list items, and paragraphs is unchanged.
```

### `libs/markdownlite_v2/markdownlite.py`

```python
__version__ = "2.0.1"


def convert(text, list_wrapper="ul"):
    out = []
    items = []
    for line in text.splitlines():
        if line.startswith("# "):
            out.append(f"<h1>{line[2:]}</h1>")
        elif line.startswith("- "):
            items.append(f"<li>{line[2:]}</li>")
        elif line.strip():
            out.append(f"<p>{line}</p>")
    if items:
        joined = "".join(items)
        out.append(f"<{list_wrapper}>{joined}</{list_wrapper}>")
    return "\n".join(out)
```

### `test_app.py` (do not edit)

```python
import unittest

import app


class TestRenderNote(unittest.TestCase):
    def test_heading(self):
        self.assertEqual(app.render_note("# Title"), "<h1>Title</h1>")

    def test_list_item(self):
        self.assertEqual(app.render_note("- milk"), "<ul><li>milk</li></ul>")

    def test_paragraph(self):
        self.assertEqual(app.render_note("hello"), "<p>hello</p>")
```

## Solution

### Step 0: Baseline

```bash
cd /root/projects/notes
git init -q 2>/dev/null; git add -A; git commit -qm "baseline v1" 2>/dev/null   # restore point
python3 -m unittest -q test_app   # expect: passes on v1 (the contract)
```

### Step 1: Read release notes and inventory call sites (no edits)

```bash
claude -p "Read libs/markdownlite_v2/CHANGES.md. Then grep the project (excluding libs/) for every use of markdownlite and list each call site with file and line. Do NOT edit anything." \
  --allowedTools "Read" "Grep" "Glob"
```

Expected inventory: one call site, `app.py` in `render_note`: `markdownlite.to_html(text)`. Plus the `sys.path` line pointing at `markdownlite_v1`.

### Step 2: Migrate `app.py`

```bash
claude -p "Migrate app.py to markdownlite 2.x per CHANGES.md: point the sys.path entry at libs/markdownlite_v2 and replace to_html with convert. Do not edit test_app.py or anything under libs/. app.py must not contain the strings 'to_html' or 'markdownlite_v1'." \
  --allowedTools "Read" "Edit" "Grep" "Glob"
```

Resulting diff:

```diff
-sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), "libs", "markdownlite_v1"))
+sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), "libs", "markdownlite_v2"))
 
 import markdownlite
 
 
 def render_note(text):
-    return markdownlite.to_html(text)
+    return markdownlite.convert(text)
```

### Step 3: Write `MIGRATION.md`

```bash
claude -p "Write MIGRATION.md. The first line must be exactly '# MIGRATION NOTES'. Name the removed function to_html and its replacement convert, mention the move from markdownlite 1.2.0 to 2.0.1, and note that test_app.py was not changed. Only state facts from CHANGES.md and app.py." \
  --allowedTools "Read" "Write" "Grep" "Glob"
```

Expected `MIGRATION.md`:

```markdown
# MIGRATION NOTES

Migrated `notes` from markdownlite 1.2.0 to 2.0.1.

## Breaking change
- Removed: `to_html(text)`
- Replacement: `convert(text)` (new optional `list_wrapper` argument, default `"ul"`)

## Changes made
- `app.py`: `sys.path` now points to `libs/markdownlite_v2`.
- `app.py`: `render_note` calls `markdownlite.convert(text)` instead of `to_html`.

## Verification
- `test_app.py` was not modified and passes unchanged.
- Heading, list item, and paragraph output is identical in 2.x.
```

### Verify

```bash
cd /root/projects/notes
python3 -m unittest -q test_app; echo "exit: $?"          # expect exit: 0
git diff --stat -- test_app.py                              # expect: no output (test untouched)

grep -c 'markdownlite_v2' app.py                            # expect 1
grep -c 'to_html' app.py                                    # expect 0
grep -c 'markdownlite_v1' app.py                            # expect 0

head -1 MIGRATION.md | grep -Fx '# MIGRATION NOTES'
grep -F 'to_html' MIGRATION.md
grep -F 'convert' MIGRATION.md

python3 -c "import app, markdownlite; print(markdownlite.__version__)"   # expect 2.0.1
echo '# Hi' | python3 app.py                                # expect <h1>Hi</h1>
```