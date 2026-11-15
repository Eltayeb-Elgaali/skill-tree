# Enforcing rules with PreToolUse hooks

## PreToolUse and exit code 2

A **PreToolUse hook** runs after the model decides to call a tool but **before** the call executes. That position gives it **veto power**, and the veto is the exit code.

### Exit codes

| Hook exit code | Effect |
|---|---|
| `0` | The tool call proceeds |
| `2` | The call is **blocked**; stderr goes to the model as the reason |
| anything else | Non-blocking error; the call still proceeds |

### Exit code 2

- Print a reason to stderr, exit 2, and the tool call never happens.
- The model reads stderr as feedback, so write it like an instruction: say what was blocked and what the agent should do instead.

### Flow

1. Model requests a tool call
2. PreToolUse hook runs
3. Exit code decides:
   - `0` → tool call executes
   - `2` → blocked, stderr returns to the model

### Advice vs. enforcement

- `CLAUDE.md` says "never touch the production config" and the model *usually* complies. "Usually" is the problem.
- A PreToolUse hook turns the rule into code: the harness checks every tool call, and no model confusion or prompt injection gets past an exit 2.

### Hook vs. permission deny rules

- Permission deny rules also enforce, and for simple cases (e.g. banning one command prefix) they are less work.
- Use a PreToolUse hook when the decision needs logic:
  - inspecting arguments
  - checking file contents
  - consulting a list
  - logging every attempt as it happens


## Matchers and inspecting the payload


### What the matcher covers

The matcher is a regular expression tested against the tool name.

| Matcher | Fires for |
|---|---|
| `Bash` | Shell commands |
| `Write\|Edit` | File creation and file edits |
| `Write\|Edit\|Bash` | Anything that can change the machine |
| *(omitted)* | Every tool |

A guard hook usually wants the **wide net**. A file can be changed by `Write`, `Edit`, or a shell redirect, so matching only `Write` leaves two doors open.

### Reading the payload

- PreToolUse hooks receive the same stdin JSON as PostToolUse hooks.
- The field that holds the action depends on the tool:
  - `Write` / `Edit`: file path in `tool_input`
  - `Bash`: command string in `tool_input`
- To catch one target no matter which tool touches it, skip field-picking and search the whole payload:

```bash
#!/bin/bash
payload=$(cat)
if printf '%s' "$payload" | grep -q 'billing\.db'; then
  echo "billing.db is protected. Leave it alone and report the block." >&2
  exit 2
fi
exit 0
```

### Two habits for debuggable guards

- **Log every block** to a file before exiting, so you can prove later that the guard fired, and how often.
- **Keep the stderr message imperative.** The model treats it as its next instruction.

### Proving a block worked

- A blocked action leaves no artifact, and "nothing happened" is weak evidence alone.
- Pair the absence with a positive trace: the guard's own log file showing the attempt.
- Protected file missing **plus** a fresh log line together prove the guard did its job.