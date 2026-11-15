# Backgrount agent operations

## Dispatching a background agent - Background Sessions with `--bg`

Long runs (big refactors, full-suite test fixes) can be dispatched as a **background session**: keep working, collect the result when it lands.

### The dispatch command
`--bg` (long form `--background`) starts a session in the background and returns immediately, printing the session id and the commands that manage it. It **replaces `-p`** rather than combining with it, so a dispatched run is a real session, not a one-shot print.

```bash
claude --bg "Refactor the parser module and update its tests." --permission-mode acceptEdits --model haiku
```

Three parts matter:
- **Prompt = the whole brief.** Nobody can answer follow-ups, so state the task once, completely, including where results should be written.
- **Permission mode is not optional in practice.** An unattended session that hits a permission prompt neither fails nor proceeds; it sits at status `waiting` until a human attaches.
  - `acceptEdits`: usual choice for work confined to a checkout.
  - `dontAsk` (hour 006): skip anything it cannot do instead of stalling.
- **Model is a cost decision per dispatch.** Long unattended work is where a smaller model (e.g. `haiku`) earns its place.

From inside a running session, `/background` (alias `/bg`) detaches the current conversation and returns your terminal.

### Where the work happens
- In a git repository, background sessions get their **own worktree by default**, so two dispatched agents cannot overwrite each other's files (next hour's topic).
- Outside a git repository, the session asks before editing in place.
- A **supervisor** (local daemon) starts on demand, hosts the workers, reconnects clients that come and go, and exits when nothing is left to host.
- `claude daemon status` prints its pid, uptime, and worker list.

### Disabling the feature
Fleet administrators can remove the whole surface (`claude agents`, `--bg`, `/background`) with the `disableAgentView` setting or the `CLAUDE_CODE_DISABLE_AGENT_VIEW` environment variable.

### Introduced in this node
- `--bg` / `--background`
- `/background` / `/bg`
- `claude daemon status`
- `disableAgentView`
- `CLAUDE_CODE_DISABLE_AGENT_VIEW`


## The agent view and session lifecycle - Managing Background Sessions

Dispatching is the easy half. What makes background work useful is **seeing what your sessions are doing and acting on them without babysitting**.

### The agent view
```bash
claude agents
```
- Opens every interactive and background session on the machine, with its state, a one-line summary, and filters for busy lists.
- You can peek at a transcript and reply to a session **without attaching**, which is usually all an "is it stuck?" check needs.

### Scripting: `--json`
```bash
claude agents --json
```
- Prints a JSON array, no TTY required.
- Each entry carries at least `id`, `kind` (background sessions report `background`), and `status`, so `jq` can turn it into whatever automation needs.
- `--all` widens the list to include finished sessions.
- Dispatch defaults live on the same command: `--model`, `--effort`, `--permission-mode`, `--agent`, and repeatable `--add-dir`.

### Lifecycle commands
Each takes the session id from the dispatch line or the JSON list.

| Command | What it does |
|---|---|
| `claude attach` | Opens a background session in your terminal to watch or steer it |
| `claude logs` | Prints recent output without attaching |
| `claude stop` | Stops the worker but keeps the conversation |
| `claude respawn` | Restarts a stopped session's worker |
| `claude rm` | Deletes the session and its isolated worktree |

### State flow
```text
claude --bg -> running -> completed (task finished)
running -> waiting (hits a permission prompt) -> attach and approve -> running
running -> claude stop -> stopped -> claude respawn -> running
stopped / completed -> claude rm (deleted)
```

### The `waiting` state
- Not a crash and not progress: the session asked a question nobody heard.
- This is why a permission mode must be set at launch.
- When you see it: **attach, answer, then fix the dispatch line**, not just the session.

### Stop vs. delete
- `stop` keeps the conversation; `respawn` resumes with context intact. Use it when you need the machine's attention elsewhere.
- `rm` throws away the session **and** its worktree. Use it only once the result is merged or judged worthless.

### Introduced in this node
- `claude agents` with `--json` and `--all`
- `attach`, `logs`, `stop`, `respawn`, `rm`

## Artifact discipline for long runs - Background Tasks as a File Contract

A session you are not watching communicates only through the **filesystem**. A background task is a small contract designed up front: which files will exist when it is done, and what marks them as finished.

### Design the artifacts first

| Artifact | Written when | Tells you |
|---|---|---|
| Result file | at the end | what the run produced |
| Completion marker | inside the result | that the run **finished**, not just started |
| Run log | at start and at end | whether it is still going, and when it changed state |

- **The marker is the piece people leave out.** A file can exist half written, so "the file is there" and "the run is done" are different questions.
- Ask the agent for a distinctive final line (e.g. `BACKGROUND DONE`), and the second question becomes a `grep`.
- The **run log** is your own note-keeping, appended with `>>`: when you started the task, when you confirmed it finished. It reconstructs the afternoon when several long runs are in flight.

### Polling for completion
A bounded loop around `grep` (loop forms from hour 022):

```bash
for i in 1 2 3 4 5 6 7 8 9 10; do
  grep -qi "BACKGROUND DONE" /root/bg/output.txt 2>/dev/null && break
  sleep 2
done
```

- `2>/dev/null` keeps grep quiet while the file does not exist yet.
- The **fixed pass count** ends the loop even if the run died; a missing marker then means "go read the errors".
- `wait` is the blocking alternative, but it only works in the shell that launched the job, so scripts checking on runs they did not start **poll files** instead.

### The same discipline without an agent
Shell tools still apply to anything you run:
- trailing `&` detaches a command
- `nohup` makes it ignore the hangup signal sent when a terminal closes
- a redirect gives the output somewhere to go now that no terminal is attached

```bash
nohup /root/longrun/run.sh > /root/longrun/agent.log 2>&1 &
```

- Follow the growing log with `tail -f`; leave with **Ctrl+C**, which stops `tail`, not the job.
- For scheduled jobs, wrap the headless call in a script that writes a status line **before** the call and another **after** it, so one glance answers "done yet?" with no agent tooling.

### Takeaway
- Nothing here is specific to `--bg`: cron jobs (hour 022) and hosted routines work the same way: fire, forget, then read files.
- Agents you cannot watch are judged by **what they leave behind**, which is also how this course grades you.

### Introduced in this node
- Bounded polling loops with `grep` and `sleep`
- The `wait` builtin
- `nohup` with a trailing `&`
- `tail -f`