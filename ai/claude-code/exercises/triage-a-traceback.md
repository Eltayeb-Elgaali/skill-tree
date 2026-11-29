# Triage a traceback


Checkout jobs are failing. The combined service log at `/var/log/shopd/app.log` is written by four services (`api-gateway`, `auth`, `inventory`, `payments-worker`) and one of them crashed. Triage it and produce:

- `/root/triage/traceback.txt`: the complete traceback block, from the line starting with `Traceback` through the exception line.
- `/root/triage/ROOT-CAUSE.md`: first line `# ROOT CAUSE`, followed by `SERVICE:`, `EXCEPTION:`, `EVIDENCE:` and `FIX:` lines. Service, exception type, and missing field must match the log.

# Solution

The crashed service is `payments-worker`. Job `charge-4451` failed with `KeyError: 'currency'`. The INFO line just before the crash shows the job arriving as `amount=560` with no `currency` field, while the healthy job `charge-4448` had `currency=EUR`. `handle_charge` (`charge.py`, line 31) assumes `job["currency"]` always exists.

## Steps to execute

### 1. Find the error markers

```bash
grep -n ERROR /var/log/shopd/app.log
grep -n Traceback /var/log/shopd/app.log
```

### 2. See the context around the crash

```bash
grep -B 3 -A 7 Traceback /var/log/shopd/app.log
```

### 3. Extract the traceback block

```bash
mkdir -p /root/triage
sed -n '/^Traceback/,/^KeyError/p' /var/log/shopd/app.log > /root/triage/traceback.txt
cat /root/triage/traceback.txt
```

### 4. Write the triage document

```bash
cat > /root/triage/ROOT-CAUSE.md << 'EOF'
# ROOT CAUSE

SERVICE: payments-worker
EXCEPTION: KeyError
EVIDENCE: The log line "job charge-4451 accepted amount=560" at 09:14:22Z has no currency field, and the ERROR line that follows is a traceback ending in KeyError: 'currency' at charge.py line 31 in handle_charge.
FIX: Validate that every job contains a currency (reject it at intake or default it explicitly) before handle_charge reads job["currency"].
EOF
```

### 5. Verify

```bash
head -1 /root/triage/ROOT-CAUSE.md
cat /root/triage/traceback.txt
```

# Source files

## `/root/triage/traceback.txt`

```
Traceback (most recent call last):
  File "/srv/payments/worker.py", line 88, in run_job
    handle_charge(job)
  File "/srv/payments/charge.py", line 31, in handle_charge
    amount = normalize(job["amount"], job["currency"])
KeyError: 'currency'
```

## `/root/triage/ROOT-CAUSE.md`

```markdown
# ROOT CAUSE

SERVICE: payments-worker
EXCEPTION: KeyError
EVIDENCE: The log line "job charge-4451 accepted amount=560" at 09:14:22Z has no currency field, and the ERROR line that follows is a traceback ending in KeyError: 'currency' at charge.py line 31 in handle_charge.
FIX: Validate that every job contains a currency (reject it at intake or default it explicitly) before handle_charge reads job["currency"].
```