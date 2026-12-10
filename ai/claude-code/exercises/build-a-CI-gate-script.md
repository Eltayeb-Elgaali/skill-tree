# Build a CI gate script

# Task: CI pipeline script with an agent step and a test step

## Task

The repo at `/root/webapp` has a small module and a passing test file. Write the pipeline script a CI runner would call on every commit: an agent step and a test step, gated on their exit codes.

**Requirements**

Create `/root/webapp/ci.sh`, executable, that does the following in order when run from any directory:

1. Change to `/root/webapp` and empty the report file `ci-report.txt`.
2. Run one headless `claude -p` step with a tiny prompt (use the `haiku` alias), redirecting the reply to `agent-step.txt`, then append a line `agent-exit=<code>` to the report using the step's real exit code.
3. Run the tests with `python3 -m unittest` and append a line `tests-exit=<code>` the same way.
4. Append `CI PASS` and exit 0 only when both recorded codes are 0; otherwise append `CI FAIL` and exit 1.

The script must finish in about a minute and must not depend on anything outside the repo folder and the agent CLI.

---
```bash
=== TREE ===
./app.py
./test_app.py

=== ./app.py ===
def price_with_tax(amount, rate=0.2):
    return round(amount * (1 + rate), 2)

=== ./test_app.py ===
import unittest
from app import price_with_tax

class PriceTests(unittest.TestCase):
    def test_tax_applied(self):
        self.assertEqual(price_with_tax(100), 120.0)

    def test_zero_amount(self):
        self.assertEqual(price_with_tax(0), 0.0)
```


## Solution

### Design decisions

1. **`cd /root/webapp` first, with a guard.** The script works from any directory because every later path is relative to the repo. If the `cd` fails, it stops with exit 1.
2. **`: > ci-report.txt` empties the report.** It creates the file if missing and truncates it if present, so old results never leak into a new run.
3. **Read `$?` immediately.** `$?` is overwritten by every command, so each exit code is copied into a variable on the very next line after its step.
4. **No `set -e`.** With `set -e` a failing agent step would abort the script before the code was recorded and before the tests ran. The script must run both steps, record both codes, then decide.
5. **`timeout` on both steps.** The agent step is limited to 40 seconds and the tests to 15, so a hung step fails the build (exit code 124) instead of freezing it, and the worst case stays near a minute.
6. **Only stdout of the agent goes to `agent-step.txt`.** That is the "reply". Error messages stay on the terminal.
7. **Gate on both codes.** `CI PASS` and `exit 0` only if both are 0. Anything else gives `CI FAIL` and `exit 1`.
8. **Login shell shebang.** `#!/bin/bash -l` makes the script load login-shell settings, where the gateway credentials come from on this VM. If you start it as `bash ci.sh` the shebang is ignored, so use `bash -l ci.sh` or run it by path (`./ci.sh`).
9. **Tiny prompt with an exact output line.** `Reply with the single line: LINT OK` keeps the call fast and cheap and makes the reply easy to check.

### Steps

1. Create the file (source below):

```bash
# save the source below as /root/webapp/ci.sh
chmod +x /root/webapp/ci.sh
```

2. Run it from a different directory to prove it works from anywhere:

```bash
cd /tmp
/root/webapp/ci.sh
echo "script-exit=$?"
```

3. Inspect the results:

```bash
cat /root/webapp/ci-report.txt
cat /root/webapp/agent-step.txt
```

Expected report when everything works:

```
agent-exit=0
tests-exit=0
CI PASS
```

and `script-exit=0`.

4. Check that the gate really fails. Break the agent step temporarily, for example by running with a bad model alias in a copy of the script, or make a test fail, and confirm you get:

```
agent-exit=1
tests-exit=0
CI FAIL
```

with `script-exit=1` (the exact code in the first line depends on the failure).

5. Confirm the file is executable:

```bash
ls -l /root/webapp/ci.sh
```

The permissions should start with `-rwx`.

---

## Source files

### `/root/webapp/ci.sh`

```bash
#!/bin/bash -l
# CI pipeline: one agent step, one test step, gated on their exit codes.
# Deliberately no "set -e": every step must run and be recorded.

cd /root/webapp || exit 1

# 1. Start with an empty report
: > ci-report.txt

# 2. Agent step (headless, tiny prompt, haiku alias)
timeout 40 claude -p --model haiku "Reply with the single line: LINT OK" > agent-step.txt
agent_code=$?
echo "agent-exit=$agent_code" >> ci-report.txt

# 3. Test step
timeout 15 python3 -m unittest
tests_code=$?
echo "tests-exit=$tests_code" >> ci-report.txt

# 4. Gate: pass only if both recorded codes are 0
if [ "$agent_code" -eq 0 ] && [ "$tests_code" -eq 0 ]; then
  echo "CI PASS" >> ci-report.txt
  exit 0
else
  echo "CI FAIL" >> ci-report.txt
  exit 1
fi
```