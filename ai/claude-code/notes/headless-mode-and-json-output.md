# Headless mode and JSON output

## Structured output from headless runs

### `--output-format` values

| Value | Prints |
|---|---|
| `text` | just the reply (default) |
| `json` | one JSON object describing the whole run |
| `stream-json` | one JSON event per line while the run happens |

* `text` suits humans reading stdout; `json` suits scripts.
* `stream-json` is for dashboards and long runs that need line-by-line progress.

### The `json` object

```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "result": "The reply text lives here.",
  "num_turns": 3,
  "duration_ms": 4180,
  "total_cost_usd": 0.003,
  "session_id": "abc123"
}
```

* The reply text is in `result`.
* The rest is run metadata: error status, number of agent turns, duration, cost, and a `session_id` for resuming.

### Extracting fields with `jq`

```bash
claude -p --output-format json "say hi" > run.json
jq -r '.result' run.json
jq '.total_cost_usd' run.json
```

* `-r` prints the raw string without JSON quotes, ideal for writing the reply to a file or piping to `grep`.

### Commands introduced

* `--output-format json`
* `jq` field extraction from the saved run object


## Exit codes and scripting


### Exit codes

* `claude -p` exits like any Unix command: `0` on success, nonzero on failure (bad flags, gateway trouble, an errored run).
* Scripts, cron jobs, and CI use this integer to decide what to do without parsing output.

```bash
claude -p "summarize the diff" > summary.txt
echo $?
```

Shell patterns:

```bash
claude -p "check the config" > out.txt && echo "run ok" || echo "run failed"
```

Recording the code for later:

```bash
claude -p --output-format json "review app.py" > run.json
status=$?
echo "$status" > status.txt
test "$status" -eq 0 || exit 1
```

* Capture `$?` **immediately** after the `claude` line; any command in between overwrites it.

### Bounding a run

* `--max-turns` caps how many agent turns a run may take before it stops.

```bash
claude -p --max-turns 5 "tidy the imports"
```

* Pair the cap with a model choice per job: `haiku` for cheap mechanical steps, `sonnet` or `opus` where judgment matters.
* A nightly pipeline on haiku with a turn cap has a predictable worst case for cost and time.

### Pipeline step pattern

1. Run headless with `--output-format json`.
2. Save the raw object.
3. Record the exit code.
4. Extract `result` for humans.
5. Let the exit code gate what comes next.

### Commands introduced

* `$?` for reading the last exit code
* `&&` and `||` for gating
* `--max-turns`