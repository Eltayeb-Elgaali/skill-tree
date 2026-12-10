# Ship a multi file feature

## Plan, execute, verify

### The big idea

A small, one-file fix usually works with a quick prompt. A bigger feature that touches several files (for example storage, a command-line interface, and a test) needs more care. The text gives a three-step rhythm: first make the agent **plan** without editing anything, then let it **execute** the plan with edits allowed, then **verify** the result with a test you run yourself. The agent saying "done" is only a claim. A passing test is evidence.

**Technical terms, defined once:**
- **Agent:** Claude Code acting on its own to read files, edit files, and run commands.
- **Permission mode:** a setting that controls what the agent may do without asking you.
- **Plan mode:** a mode where the agent can read and think but cannot change any file.
- **Headless:** running without a person at the keyboard, using `claude -p`.
- **Flag:** an option added to a command, starting with `--`.
- **CLI (command-line interface):** a program you use by typing commands.
- **Traceback:** the error report Python prints when something fails, showing where it broke.
- **Unit test:** a small program that checks that one piece of code behaves as expected.

---

### Why this rhythm exists

> "A one-file fix survives a casual prompt. A feature that touches storage, a command-line interface, and a test does not: the agent needs a plan you have approved, room to edit several files, and a mechanical way to prove the result."

A short, loose request is fine when only one file changes. A feature that spans several files has many places to go wrong, so you need three things:
- **A plan you approved:** you agree on what will change before anything changes.
- **Room to edit several files:** the agent must be allowed to write to more than one file.
- **A mechanical way to prove the result:** *mechanical* means automatic and objective, such as running a test, rather than trusting the agent's word.

> "That gives multi-file work a three-beat rhythm."

A *beat* is one step in a repeating pattern. The three beats are plan, execute, verify.

---

### Beat 1: plan first

> "Start with a run that cannot edit anything. In the console that is plan mode; headless, the same thing is a flag:"

The *console* is the interactive Claude Code session, where you switch into plan mode. In a headless run, you get the same effect with a flag.

```bash
claude -p --permission-mode plan "How would you add a done flag to this task app? List the files you would change."
```

Reading it:
- `claude -p` runs one prompt headlessly and prints the answer.
- `--permission-mode plan` means the agent may read and think but may not edit.
- The prompt asks for a *plan in words*: how to add a "done" flag (a marker saying a task is finished) and which files it would change.

> "Read the proposed file list. If the agent plans to touch a file you did not expect, fix the misunderstanding now, while it is still words."

Correcting a plan costs one sentence. Correcting wrong edits costs time and cleanup. Example: you expected changes in `tasks.py`, `cli.py` and a test, but the plan also lists `config.py`. Ask why, or tell it to leave that file alone, before anything is written.

---

### Beat 2: execute with edits allowed

> "For the implementation run, let the agent write files without prompting for each one:"

```bash
claude -p --permission-mode acceptEdits "Implement the plan we discussed: ..."
```

Reading it:
- `--permission-mode acceptEdits` lets the agent edit files without asking permission for each one.
- The `...` stands for your real instructions: restate the agreed plan, including the file list.

Note that a headless `-p` run is a fresh run. It does not automatically remember the plan run, so write the plan into the prompt instead of relying on "we discussed".

> "Interactive sessions work just as well; approve the edits as they come."

In an interactive session, you can stay in the normal mode and click approve on each edit yourself.

> "Either way, one run should carry the whole feature so the changes stay consistent with each other."

Do the whole feature in one run, not one file per run. If storage, CLI and test are written in separate runs, they may disagree (for example, the storage saves a field called `done` while the CLI reads `completed`).

---

### Beat 3: verify with a test

> "The agent saying "done" is a claim, not evidence. A test is evidence, and Python ships a runner:"

Python includes a test runner called `unittest`, so you need nothing extra.

```bash
python3 -m unittest test_done
```

Reading it:
- `python3 -m unittest` runs the `unittest` module.
- `test_done` is the name of the test file, without `.py` (so it runs `test_done.py`).

> "Have the agent write the test as part of the feature, then run the test yourself."

The agent writes the test in the same run as the feature. But you run it yourself, so the result is a fact you saw, not something the agent reported.

> "When it fails, paste the failure output back to the agent: the traceback is the most useful context you can give it."

If the test fails, copy the whole error output and give it to the agent. The traceback shows which line failed and why, so the agent can fix the exact problem.

---

### The flowchart

The page shows a flow with the labels No, Yes, Fails, Passes. In words:

1. **Plan run**
2. Ask: **File list right?**
   - **No:** go back and fix the plan (repeat the plan run).
   - **Yes:** continue to the next step.
3. **Execute with acceptEdits**
4. **Run the test yourself**
   - **Fails:** go back to the execute step, with the traceback pasted in.
   - **Passes:** continue.
5. **Feature shipped**

Two loops protect you: one before any edit (the plan check) and one after (the test check).

---

### Takeaways

- For features that span several files, use three beats: plan, execute, verify.
- Plan with `--permission-mode plan`, so nothing can be edited while you check the file list.
- Fix misunderstandings at the plan stage, when they cost only words.
- Execute with `--permission-mode acceptEdits`, in one run for the whole feature, and write the plan into the prompt.
- Treat "done" as a claim. Run the test yourself with `python3 -m unittest <module>`.
- When a test fails, paste the full traceback back to the agent.

### Commands introduced

| Command | What it does |
|---|---|
| `claude -p --permission-mode plan "<prompt>"` | Headless run that may read and plan but cannot edit files |
| `claude -p --permission-mode acceptEdits "<prompt>"` | Headless run that may edit files without asking for each one |
| `python3 -m unittest <module>` | Runs the tests in the named test module (for example `test_done`) |