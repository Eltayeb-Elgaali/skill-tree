# CI with Claude Code

## Headless Claude Code in a pipeline - Claude Code in CI: exit codes decide everything


### The big idea

A CI system is not smart. It does not understand AI agents. It only runs scripts and looks at one number at the end of each: the **exit code**. If the number is 0, the step passed and the pipeline continues. If it is anything else, the pipeline stops. So to use Claude Code in CI, you run it without a person present (headlessly) and let its exit code decide whether the next step runs, exactly like a compiler or a test runner.

**Technical terms, defined once:**
- **Exit code:** a number a program returns when it finishes. By convention, 0 means success and any other number means failure.
- **Pipeline:** the ordered list of automated steps CI runs (build, test, and so on).
- **Headless:** running without a human at the keyboard, so no prompts or interactive screens.
- **Gate:** a checkpoint that lets the pipeline move on only if a condition is met.
- **Gateway:** the service your machine calls to reach the AI model.
- **Login shell:** a terminal session that loads your profile files, where environment settings (such as credentials) are set up.

---

### CI knows nothing about agents

> "CI systems know nothing about agents. They run scripts, and a script's exit code decides whether the pipeline continues: 0 means the step passed, anything else stops the build."

CI does not read what Claude says or judge whether its answer is good. It only runs your commands and checks the number each one returns. 0 means "continue", any other number means "stop, the build failed".

> "Putting Claude Code into CI therefore means one thing: run it headlessly and let its exit code gate the next step, exactly like a compiler or a test runner."

A compiler returns 0 when the code compiles and nonzero when it doesn't. A test runner returns 0 when tests pass. Claude Code should behave the same way: you call it like any other tool, and its exit code decides whether the next step happens.

---

### `claude -p` follows these rules

> "`claude -p` plays by these rules. A run that completes returns 0; a run that fails (bad flags, gateway unreachable, model error) returns nonzero."

`claude -p` is the non-interactive mode: it takes a prompt, prints the answer, and exits. If it finishes normally, the exit code is 0. If something breaks (you typed a wrong option, the model service can't be reached, the model returned an error), the exit code is not 0.

Note that "completes" means the *run* worked, not that the answer was *correct*. This matters again in the habits section below.

> "The special variable `$?` holds the exit code of the last command:"

In Bash, `$?` is a built-in variable that always contains the exit code of the command that ran just before.

```bash
claude -p --model haiku "Reply with the single line: LINT OK" > agent-step.txt
echo "agent-exit=$?"
```

Reading it:
- Line 1 runs Claude Code with the small `haiku` model and asks for one exact line. `>` saves the answer into the file `agent-step.txt`.
- Line 2 prints the exit code of line 1. You might see `agent-exit=0` on success.

Careful: `$?` is overwritten by *every* command. You must read it right after the command you care about, as the example does.

---

### The gate pattern

The text shows a flowchart. In words, the flow is:

1. `ci.sh` starts
2. **Agent step** runs, and its exit code is recorded as `agent-exit`
3. **Test step** runs, and its exit code is recorded as `tests-exit`
4. Check: **are all recorded codes zero?**
   - **Yes:** print "CI PASS" and exit 0
   - **No:** print "CI FAIL" and exit 1

> "A pipeline script runs each step, records its exit code, and refuses to report success unless every recorded code is 0:"

The script does not stop at the first problem by itself. It runs each step, writes down each result, and only at the end decides: all zeros means success, anything else means failure.

> "Recording the codes into a report file does two jobs at once: the file is the human-readable build summary, and its lines are what later steps or humans grep to see which stage broke."

A *report file* is a small text file the script writes, for example:

```
agent-exit=0
tests-exit=1
```

A person can read it as a summary. Later steps (or a person) can use `grep` to find a line and see which stage failed, here the tests.

> "The script's own final `exit` makes the whole thing composable: a CI runner, a cron job, or another script can gate on it without reading anything."

*Composable* means you can plug it into something bigger. Because `ci.sh` itself ends with `exit 0` or `exit 1`, anything that calls it (a CI system, a scheduled `cron` job, another script) only needs that one number. Nobody has to open the report file or parse any text.

A minimal sketch of such a script:

```bash
#!/bin/bash
: > report.txt                      # start with an empty report

timeout 60 claude -p --model haiku "Reply with the single line: LINT OK" > agent-step.txt
echo "agent-exit=$?" >> report.txt

./run-tests.sh
echo "tests-exit=$?" >> report.txt

if grep -q -v '=0$' report.txt; then
  echo "CI FAIL"; exit 1
else
  echo "CI PASS"; exit 0
fi
```

---

### Habits that keep pipeline scripts honest

> "Make the script executable with `chmod +x` so it runs by path."

A new file is not allowed to run as a program by default. `chmod +x ci.sh` gives it that permission, so you can start it by typing `./ci.sh`.

> "Wrap slow steps in `timeout` with a sane bound; a hung agent call should fail the build, not freeze it."

If the model call hangs, the pipeline would wait forever. `timeout 60 <command>` kills the command after 60 seconds and returns a nonzero code (124). The build then fails cleanly instead of freezing. "Sane bound" means a limit that is generous enough for normal runs but not unlimited.

> "Keep agent prompts in CI tiny and demand an exact output line, so a drifting reply cannot silently pass."

*Drifting* means the model's wording changes from run to run. Because exit code 0 only says "the run completed", a vague answer would still pass. So you ask for one exact line (like `LINT OK`) and then check that the file contains exactly that line. If the reply drifts, your check fails and the build stops.

```bash
grep -qx "LINT OK" agent-step.txt   # -x = whole line must match
echo "agent-check=$?" >> report.txt
```

> "On this VM the gateway credentials come from login shells; run pipeline scripts from a login shell. A real CI system injects keys as secret environment variables instead."

On this practice machine, the credentials needed to reach the model are set up when you open a login shell. If you run the script from a plain shell, they may be missing and `claude -p` would fail (nonzero code). A *login shell* can be started with `bash -l ./ci.sh`. On a real CI system, you store the key as a *secret* (a protected value) and the system passes it to the job as an *environment variable* (a named setting available to the program).

---

### Takeaways

- CI only understands exit codes: 0 passes, anything else stops the build.
- `claude -p` runs Claude Code headlessly and returns 0 if the run completed, nonzero if it failed.
- Exit code 0 does not mean the answer was right, so demand an exact output line and check it.
- Record each step's exit code (read `$?` immediately), then fail unless all are 0.
- End the script with `exit 0` or `exit 1` so anything can gate on it.
- Use `timeout` so a hung call fails the build, `chmod +x` so the script runs by path, and a login shell (or secret environment variables in real CI) for credentials.

### Commands introduced

| Command | What it does |
|---|---|
| `$?` | Holds the exit code of the last command (read it right away) |
| `exit <n>` | Ends a script with its own exit code (0 = pass, nonzero = fail) |
| `timeout <seconds> <command>` | Stops a command that runs too long and returns a nonzero code |
| `claude -p "<prompt>"` | Runs Claude Code headlessly: one prompt, one answer, then exit |
| `chmod +x <file>` | Makes a script executable so it runs by path |