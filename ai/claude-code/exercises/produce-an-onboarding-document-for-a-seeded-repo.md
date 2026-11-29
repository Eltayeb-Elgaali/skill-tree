# Task: produce an onboarding document for a seeded repo

```bash
cd /root/projects/inventory && { echo "=== TREE ==="; find . -type f -not -path './.git/*' -not -name '*.pyc' | sort; for f in $(find . -type f \( -name '*.py' -o -name '*.md' -o -name '*.txt' -o -name '*.toml' \) -not -path './.git/*' | sort); do echo; echo "=== $f ==="; cat "$f"; done; for f in $(find . -name '*.csv' -not -path './.git/*' | sort); do echo; echo "=== $f (first 5 lines) ==="; head -5 "$f"; done; }
```

```bash
cd /root/projects/inventory && claude -p "List every file in this folder, then print the full contents of every .py file and the first 5 lines of every CSV. Use only read-only tools. Output raw text, no commentary."
```

```bash
=== TREE ===
./cli.py
./data/items.csv
./report.py
./store.py

=== ./cli.py ===
import argparse

import report
import store

DATA = "data/items.csv"


def main():
    parser = argparse.ArgumentParser(prog="inventory")
    parser.add_argument("command", choices=["list", "low-stock", "value"])
    args = parser.parse_args()
    items = store.load_items(DATA)
    if args.command == "list":
        for i in items:
            print(f"{i['name']}: {i['qty']} @ {i['price']}")
    elif args.command == "low-stock":
        for i in report.low_stock(items):
            print(i["name"])
    else:
        print(report.total_value(items))


if __name__ == "__main__":
    main()

=== ./report.py ===
def low_stock(items, threshold=5):
    """Return items whose quantity is at or below the threshold."""
    return [i for i in items if i["qty"] <= threshold]


def total_value(items):
    """Total value of stock on hand."""
    return round(sum(i["qty"] * i["price"] for i in items), 2)

=== ./store.py ===
import csv


def load_items(path):
    """Read the CSV inventory file into a list of dicts."""
    items = []
    with open(path, newline="") as f:
        for row in csv.DictReader(f):
            row["qty"] = int(row["qty"])
            row["price"] = float(row["price"])
            items.append(row)
    return items

=== ./data/items.csv (first 5 lines) ===
name,qty,price
bolt,3,0.35
nut,40,0.10
washer,2,0.05
screw,12,0.20
```

```bash
Explanation
This lab tests the three habits from the topic:
Explore first. Claude Code reads the tree, the entry point, and the imports before writing.
Dictate the shape. The checks grep for literal strings: the title line, the two headings, the filenames store.py and report.py, and the CSV name.
Verify against the source. Every claim in the solution traces to your pasted code (e.g. cli.py sets DATA = "data/items.csv").
The final file is graded, not how you got there.
```


# Lab: Onboarding Doc for the Inventory CLI

## Task

The folder `/root/projects/inventory` holds a small Python inventory CLI you have never seen. Use Claude Code to explore it and write an onboarding document at `/root/projects/inventory/ONBOARDING.md`.

### Requirements

The document must contain:

- the exact line `# INVENTORY ONBOARDING` as its title
- a section heading `## Entry point` naming the file a user runs
- a section heading `## Modules` describing what `store.py` and `report.py` each do, by filename
- the name of the CSV file the app reads its data from

Explore first, then write. The interactive console and a headless run both work; the checks grade only the finished file.

## Solution

### Suggested prompt - without --allowedTools

```bash
cd /root/projects/inventory
claude -p "Using only read-only tools (Read, Grep, Glob), explore this project: list the tree, read the entry point, and follow its imports. Then write ONBOARDING.md with: the exact first line '# INVENTORY ONBOARDING'; a '## Entry point' section naming the file a user runs; a '## Modules' section describing store.py and report.py by filename; and the CSV filename the app reads. Only mention files that exist."
```


### Suggested prompt - with --allowedTools
```bash
cd /root/projects/inventory
claude -p "Using Read, Grep, and Glob, explore this project: list the tree, read the entry point, and follow its imports. Then write ONBOARDING.md with: the exact first line '# INVENTORY ONBOARDING'; a '## Entry point' section naming the file a user runs; a '## Modules' section describing store.py and report.py by filename; and the CSV filename the app reads. Only mention files that exist." \
  --allowedTools "Read" "Grep" "Glob" "Write"
```

### Expected `ONBOARDING.md`

```markdown
# INVENTORY ONBOARDING

A small Python CLI for viewing stock from a CSV file.

## Entry point

Run `cli.py` from the project root. It takes one command:

- `python cli.py list` prints each item as `name: qty @ price`
- `python cli.py low-stock` prints names of items with low quantity
- `python cli.py value` prints total stock value

## Modules

- `store.py`: `load_items(path)` reads the CSV into a list of dicts and converts `qty` to int and `price` to float.
- `report.py`: `low_stock(items, threshold=5)` returns items with qty at or below the threshold; `total_value(items)` returns the sum of qty * price, rounded to 2 decimals.

## Data

The app reads `data/items.csv` (columns: `name`, `qty`, `price`). The path is relative, so run commands from the project root.
```

### Verify

```bash
cd /root/projects/inventory
head -1 ONBOARDING.md | grep -Fx '# INVENTORY ONBOARDING'
grep -F '## Entry point' ONBOARDING.md
grep -F '## Modules' ONBOARDING.md
grep -F 'cli.py' ONBOARDING.md
grep -F 'store.py' ONBOARDING.md
grep -F 'report.py' ONBOARDING.md
grep -F 'items.csv' ONBOARDING.md
```

Spot-check claims against the source:

```bash
python cli.py low-stock   # expect: bolt, washer
python cli.py value       # expect: 6.15
ls data/items.csv
```