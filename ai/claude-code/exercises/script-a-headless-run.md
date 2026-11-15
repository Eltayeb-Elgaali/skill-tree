# Package a headless Claude run into a reusable script

## Task

Package a headless Claude run into a reusable script and capture every output a pipeline would need.

### The script

Create an executable script at `/root/headless-lab/triage.sh` that:

* runs one headless Claude task with JSON output; the prompt must tell the agent to reply with a single line containing exactly `HEADLESS OK`
* saves the full JSON run object to `/root/headless-lab/result.json`
* writes the run's exit code to `/root/headless-lab/status.txt` on the very next line of the script
* extracts the `result` field into `/root/headless-lab/answer.txt` using `jq`

### Run it

Execute the script once so all three output files exist. A fast model keeps the run short.

## Solution

```bash
mkdir -p /root/headless-lab

cat > /root/headless-lab/triage.sh << 'EOF'
#!/usr/bin/env bash
cd /root/headless-lab

claude -p --model haiku --max-turns 3 --output-format json "Reply with a single line containing exactly: HEADLESS OK" > /root/headless-lab/result.json
echo $? > /root/headless-lab/status.txt

jq -r '.result' /root/headless-lab/result.json > /root/headless-lab/answer.txt
EOF

chmod +x /root/headless-lab/triage.sh
/root/headless-lab/triage.sh
```

### Notes

* `echo $?` sits on the line right after the `claude` command, so no other command overwrites the exit code.
* `--model haiku` keeps the run fast and cheap; `--max-turns 3` bounds it.
* `jq -r` prints the raw `result` string without JSON quotes.

### Verify

```bash
ls -l /root/headless-lab/triage.sh      # executable (x bit set)
cat /root/headless-lab/status.txt       # -> 0
cat /root/headless-lab/answer.txt       # -> HEADLESS OK
jq '.is_error' /root/headless-lab/result.json   # -> false
```