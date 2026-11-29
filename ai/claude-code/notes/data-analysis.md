# Data analysis

## Agents and data analysis


Language models predict text. That's a strength over a paragraph and a liability over 400 rows of numbers: a model "reading" a column gives a plausible-looking total you can't spot as wrong by eye.

**Reliable pattern:** the model writes the analysis code, the code computes the answer, the model reports what the code printed.

```
Question about data -> Agent writes a script -> Script runs on the CSV -> Exact output -> Agent reports the number
```

Claude Code does this naturally (running code is just a tool call). Insist on it in the prompt when the answer will be graded or acted on: *"compute this with a script, do not estimate."*

### 1. Look at the data first

Print the header and a few rows so column names and types are facts, not guesses:

```bash
head -n 5 /root/sales/sales-2026-q2.csv
```

### 2. Compute without any agent

`csv.DictReader` reads rows as dicts keyed by the header:

```bash
python3 - <<'EOF'
import csv
total = 0
with open('/root/sales/sales-2026-q2.csv') as f:
    for row in csv.DictReader(f):
        total += int(row['units'])
print(total)
EOF
```

- Grouping uses the same shape: accumulate into a dict keyed by a column, then print totals or the max.
- An agent's script should look much like this, and you should be able to read and rerun it.
- **Reviewability is the point:** an answer with a script is verifiable; an answer alone is a claim.

### Commands introduced

| Command | Purpose |
|---|---|
| `head -n 5` | Preview a file's first lines |
| `python3 - <<'EOF'` | Run a short throwaway script without saving a file |