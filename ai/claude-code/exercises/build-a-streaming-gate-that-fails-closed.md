# Build a streaming gate that fails closed


cat /root/stream-lab/bad-sample.json 
{"status":"maybe"}
cat /root/stream-lab/good-sample.json 
{"status":"ok","summary":"nothing to report"}


## Task

Wrap one streaming headless run in the kind of gate a nightly pipeline needs. Two sample payloads are already in place: `/root/stream-lab/good-sample.json` is valid and `/root/stream-lab/bad-sample.json` is not.

### The contract

* `/root/stream-lab/schema.json`: a JSON Schema for an object with two required properties: `status`, a string restricted to `ok` and `fail`, and `summary`, a string. No other properties allowed.
* `/root/stream-lab/validate.sh`: executable. It takes one file path as its first argument, checks that payload against those same two rules with `jq`, prints `VALID` or `INVALID`, and exits 0 for a valid payload and nonzero for anything else.

### The runner

`/root/stream-lab/run.sh`, executable, doing four things:

* running one headless task on the fast model, with minimal startup, the streaming output format and the flag that format requires in print mode, partial messages included, a turn cap, an empty built-in tool list, and the contents of `schema.json` passed to the structured-output flag
* writing every event line to `/root/stream-lab/stream.jsonl`
* extracting the final result event's reply into `/root/stream-lab/verdict.json`
* calling `validate.sh` on that file and exiting with its status

The prompt must ask for a single JSON object with those two keys and nothing else, no code fences. Keep the prompt immediately after the print flag, because the tool flags swallow anything that follows them.

### The evidence

`/root/stream-lab/exit-codes.txt` with exactly two lines:

```text
run 0
bad 1
```

The first records the exit status of one clean `run.sh` execution. The second records the exit status of `validate.sh` run against `/root/stream-lab/bad-sample.json`, which must be nonzero.

## Solution

```bash
cd /root/stream-lab

# 1. Schema
cat > schema.json << 'EOF'
{
  "type": "object",
  "properties": {
    "status": { "type": "string", "enum": ["ok", "fail"] },
    "summary": { "type": "string" }
  },
  "required": ["status", "summary"],
  "additionalProperties": false
}
EOF

# 2. Validator (jq -e fails closed)
cat > validate.sh << 'EOF'
#!/usr/bin/env bash
if jq -e '
  type == "object"
  and (keys | sort) == ["status","summary"]
  and (.status | type) == "string"
  and (.status == "ok" or .status == "fail")
  and (.summary | type) == "string"
' "$1" > /dev/null 2>&1; then
  echo VALID
  exit 0
fi
echo INVALID
exit 1
EOF

# 3. Runner
cat > run.sh << 'EOF'
#!/usr/bin/env bash
cd /root/stream-lab
rm -f verdict.json

claude -p "Reply with a single JSON object with exactly two keys: status (ok or fail) and summary (a short string). Output only the JSON object, no code fences, no other text." \
  --model haiku --bare \
  --output-format stream-json --verbose --include-partial-messages \
  --max-turns 3 \
  --tools "" \
  --json-schema "$(cat schema.json)" > stream.jsonl

# Final result event -> verdict.json (structured output if present, else the reply text)
jq -r 'select(.type=="result") | (.structured_output // .result) | if type=="string" then . else tojson end' \
  stream.jsonl | tail -n 1 > verdict.json

./validate.sh verdict.json
exit $?
EOF

chmod +x validate.sh run.sh

# 4. Evidence
./run.sh;                      r=$?
./validate.sh bad-sample.json; b=$?
printf 'run %s\nbad %s\n' "$r" "$b" > exit-codes.txt
```

### Notes

* The prompt sits directly after `-p`; `--tools ""` is variadic and would otherwise swallow a trailing prompt.
* `--verbose` is mandatory with `stream-json` in print mode; `--include-partial-messages` also needs the streaming format.
* `rm -f verdict.json` plus `tail -n 1` means a missing or empty `result` event leaves an empty file, which `jq -e` rejects, so the gate **fails closed**.
* `--bare` skips keychain reads, so authentication must come from the environment (for example `ANTHROPIC_API_KEY`).
* The `structured_output` fallback is a hedge: with `--json-schema` the payload may be there rather than in `.result`.

### Verify

```bash
cat /root/stream-lab/exit-codes.txt                  # run 0 / bad 1
/root/stream-lab/validate.sh /root/stream-lab/good-sample.json   # VALID, exit 0
/root/stream-lab/validate.sh /root/stream-lab/bad-sample.json    # INVALID, exit 1
cat /root/stream-lab/verdict.json
jq -c 'select(.type=="result")' /root/stream-lab/stream.jsonl
```