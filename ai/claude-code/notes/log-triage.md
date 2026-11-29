# Log triage

## Reading production logs


### 1. Start from error markers

Search for strings that only appear when something broke:

```bash
grep -n ERROR /var/log/shopd/app.log
grep -n Traceback /var/log/shopd/app.log
```

- `-n` prints line numbers, showing where in the stream the failure sits.

Add context around a hit:

```bash
grep -A 5 Traceback /var/log/shopd/app.log   # 5 lines after
grep -B 3 ERROR /var/log/shopd/app.log       # 3 lines before
```

### 2. Read a traceback from the bottom

```
Traceback (most recent call last):
  File "worker.py", line 88, in run_job
    handle_charge(job)
  File "charge.py", line 31, in handle_charge
    amount = normalize(job["amount"], job["currency"])
KeyError: 'currency'
```

- **Last line:** exception type and message.
- **Frame just above it:** the code that raised it.
- **Frames higher up:** how execution got there.
- **Here:** a job dict had no `currency` key, and `handle_charge` assumed it always would.

### 3. Where the agent fits (Claude Code)

- Give it the **log path**, not a pasted log. It can grep the file, pull the traceback, and correlate INFO lines before the crash (often showing the bad input arriving).
- Demand a **specific output**: which service, which exception, what the fix is.
- Vague prompts get vague summaries; a required format gets a triage document.

### Commands introduced

| Command | Purpose |
|---|---|
| `grep -n` | Print matches with line numbers |
| `grep -A N` | Print N lines after each match |
| `grep -B N` | Print N lines before each match |