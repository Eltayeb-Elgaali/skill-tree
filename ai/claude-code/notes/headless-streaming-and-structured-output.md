# Headless streaming and structured output

## Streaming a run as JSON events

### Why stream

* `json` output arrives only at the end of a run. `stream-json` prints one JSON object per line as the run happens.

```bash
claude -p "audit the config" --output-format stream-json --verbose
```

* `--verbose` is **required** with `stream-json` in print mode, otherwise it errors:
  `Error: When using --print, --output-format=stream-json requires --verbose`

### Line types

| Line type | Carries |
|---|---|
| `system` (subtype `init`) | session id, model, permission mode, tool list, loaded MCP servers and plugins, CLI version |
| `system` (other subtypes) | status changes, API retry notices |
| `assistant` | a model turn, including tool calls |
| `user` | tool results fed back into the loop |
| `result` | terminal record for the whole run |

* The **init** line names every MCP server and plugin that actually loaded, so CI can fail early if a required server is missing.
* The **result** line carries `is_error`, `subtype`, `num_turns`, `duration_ms`, `total_cost_usd`, `permission_denials`, and the session id.
* A stream that ends **without a result line** did not finish. Treat that and a badly finished run as failures.

### Extra detail flags

Each works only with print mode plus `stream-json`:

* `--include-partial-messages`: emits chunks as they arrive (live progress display).
* `--include-hook-events`: adds hook lifecycle records (which guard fired and when).
* `--forward-subagent-text`: surfaces subagent output, with the parent tool call recorded on each message.

### Reading with `jq`

Every line is a complete JSON object:

```bash
jq -c 'select(.type=="result")' stream.jsonl
jq -r 'select(.type=="assistant") | .message.content[]?.text // empty' stream.jsonl
```

* Save the whole stream to a file and query it afterwards. It is the run's transcript, useful for bug reports.

### Streaming input

* `--input-format stream-json` lets a driver program feed several user turns into one live session instead of one process per turn.
* `--replay-user-messages` echoes each user message back on stdout so the driver can confirm receipt.

### Commands introduced

* `--output-format stream-json` and its `--verbose` requirement
* `--include-partial-messages`, `--include-hook-events`, `--forward-subagent-text`
* `--input-format`


## Constrained output, bounded runs, and failing closed

### `--json-schema`

* Asking politely for JSON works most of the time, but that is not a contract. `--json-schema` holds the final answer to a JSON Schema.

```bash
claude -p "classify this diff" --json-schema '{"type":"object","properties":{"risk":{"type":"string"}},"required":["risk"]}' --verbose --output-format stream-json
```

* The init event shows a built-in `StructuredOutput` tool. The model answers through it, and mismatches are retried a bounded number of times.
* This is a strong constraint, **not a guarantee**: the run can end early or retries can run out. Validate the payload yourself before acting on it.
* `jq -e` returns a nonzero status when its expression is false, which is all a shell gate needs.

### Bounding the run

| Flag | Bounds |
|---|---|
| `--max-turns` | agent turns before the run stops |
| `--max-budget-usd` | API spend the run may incur |
| `--tools` | which built-in tools exist at all |
| `--allowedTools` / `--disallowedTools` | which calls are pre-approved or blocked |

* `--tools ""` disables the built-in set, right for classify-or-summarise jobs that should never touch the disk. Structured output still works because the schema tool is not part of that set.

#### Variadic flags warning

* `--tools`, `--allowedTools`, and `--disallowedTools` keep swallowing arguments until the next flag.
* A bare prompt placed after one is read as another tool name and the run dies with "Input must be provided".
* Put the prompt straight after `-p`.

### `--bare`

* Strips startup to the minimum: no hooks, LSP, plugin sync, attribution, auto memory, background prefetches, keychain reads, or automatic project instruction discovery.
* Gives CI a faster, more predictable start.
* Trade-off: `CLAUDE.md` is not loaded, so the prompt must carry every instruction. Use only for jobs whose input is fully specified.

### Failing closed

A gate must treat all of these as failure:

* a nonzero exit status
* a `result` event with `is_error` true, or subtype `error_during_execution`
* no `result` event at all (the run never finished)
* a payload that does not validate against the schema

Checking only the exit code can pass a truncated answer to the next step.

### Commands introduced

* `--json-schema`, `--max-turns`, `--max-budget-usd`, `--tools`, `--bare`
* `jq -e` as a shell-friendly validator