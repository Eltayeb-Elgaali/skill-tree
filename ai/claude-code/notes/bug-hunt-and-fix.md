# Bug hunt and fix

## Reproduce, locate, fix, verify - Debugging with an Agent: Four Steps Plus a Test

Make the agent follow a human debugger's discipline. Skipping step 1 means patching a bug nobody reproduced.

**Reproduce → Locate → Fix → Verify → Regression test**

### Reproduce first
- Run the failing command yourself.
- Pair the wrong output with the expected one, e.g. "prints total=5, should print total=10 for this input file".
- This falsifiable target doubles as your verification step.

### Locate before editing
- Ask for the cause first: which line, why it's wrong, what input triggers it.
- Tracing the value to a specific statement shows the agent read the code; jumping to a diff is pattern-matching.

### Verify on more than the original case
- A fix may be hardcoded to the original reproduction.
- Keep a second input aside and check against it (the lab grades with two log files).

### Lock it in with a regression test
- Convert the reproduction into a permanent `unittest`.
- Assert the exact full-file counts the fixed code must produce.

### Commands
Nothing new: reuse the `python3` unittest runner (hour 040) and ordinary script runs.


## Changing code safely with the agent - Safe Refactoring with an Agent: Three Nets

Fixing a bug and refactoring are different tasks, but the safety method is the same. Put three nets in **before the first edit**:

1. A behavior contract (tests)
2. A restore point (git)
3. Small steps

**Green tests → Commit baseline → Plan → Small edits → Tests green? → Commit (or restore and retry smaller)**

### The tests are the contract
*In other words: the tests define what "nothing broke" means.*

- Run the suite first. Green tests = "behavior preserved."
- If tests are already red, you are bug-fixing, not refactoring. Different task, different risks.
- **Freeze the test files during a refactor.** If the agent edits a test to match its new output, it has rewritten the contract instead of honoring it. Watch for this in the diff.
- If a bug fix truly needs a test change, make it a separate commit with its own reasoning.

### Git is the restore point
*In other words: save a known-good state so the worst case is one command away.*

- Commit the working state before the agent starts.
- `/rewind` (hour 018) undoes files and conversation. Fastest for a bad turn in the last few minutes.
- A git commit survives closed sessions, crashed terminals, and moving machines.
- Rule of thumb: rewind for minutes, git for anything longer.

### Plan first, then small steps
*In other words: decide the route before driving, and check after every turn.*

- Use plan mode (hour 017) so the agent lists which functions it will touch and in what order.
- Approve the plan, then change one piece at a time and rerun the suite between steps.
- When a step goes red, the cause is one small diff, not an afternoon of changes.
- Small diffs are easier to supervise: a 12-file diff gets skimmed, a 2-file diff gets read. Choose the small one deliberately, even if the tool would happily produce the big one.

### Applying it in this hour's lab
The lab is a bug fix, so follow this order:
1. Reproduce the wrong output
2. Commit or note the starting state
3. Ask for the cause before the patch
4. Apply one small fix
5. Write the regression test that freezes the behavior

If the fix balloons into a parser rewrite, stop, restore, and ask for a narrower change.

### Commands
Nothing new. Reuses:
- git commits (hour 019)
- plan mode (hour 017)
- rewind (hour 018)
- the unittest runner (hour 040)