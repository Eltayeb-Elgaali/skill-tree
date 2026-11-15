# Worktrees and worktree fleets

## Git worktrees

A normal repository has one working directory. A **worktree** adds more working directories attached to the same repository. Each has its own checked-out branch and files on disk, but all share one commit history and one object store.

### Core Commands

```bash
# Create a new worktree with a new branch (run from inside the repo)
git worktree add -b feature-notes /root/app-feature

# Show all worktrees and their checked-out branches
git worktree list

# Remove a worktree when done (branch and commits survive)
git worktree remove /root/app-feature
```

### Example Layout

```
/root/app/            # main worktree, branch main
  app.py
  .git/               # the one real repository
/root/app-feature/    # linked worktree, branch feature-notes
  app.py
  NOTES.md            # edits here touch only this checkout
```

### Rules

- A branch can be checked out in only one worktree at a time.
- A commit made in any worktree is instantly visible to all of them, because commits belong to the repository, not to a directory.

### Worktree vs. Clone

| | Worktree | Clone |
|---|---|---|
| Repository | Shared | Separate |
| Object store | Shared | Full copy |
| Creation | Near-instant | Slower |
| Disk usage | Cheap | Larger |
| Moving work | Branches immediately available | Requires push/fetch |

### Commands Introduced

`git worktree` with `add`, `list`, and `remove`, plus `-b` to create the branch during `add`.


## An agent per worktree - Worktrees for Parallel Agent Work

Claude Code works from the directory it starts in. That makes a worktree the natural isolation unit: start one agent per worktree, and each sees, edits, and commits only its own checkout, on its own branch.

### The Workflow

1. Create a worktree with a fresh branch for the task.
2. Run the agent from inside that directory, interactively or headless with `-p`. Everything it touches stays in the worktree.
3. Commit the result on the worktree's branch.
4. From the main checkout, review and merge the branch, or discard it and remove the worktree. The main directory never holds half-finished agent output.

```
One repository
├── /root/app           # branch main
└── /root/app-feature   # agent works here, commits on its own branch
```

### Why It Matters

Three background agents, three worktrees, three branches: none can overwrite another's work, and each result arrives as a branch you review on your own terms. Without isolation, parallel agents editing one checkout is a race, and whichever writes a file last wins.

### What Is and Is Not Isolated

- **Files are isolated.** An agent in a worktree cannot modify the main checkout's files.
- **History is shared.** Its commits land in the one repository immediately.
  - Upside: the branch is ready to merge with no transfer step.
  - Caution: a confused agent running git commands against the wrong branch still reaches shared state. Keep each agent pointed at its own directory and branch.

### Built-in Shorthand

`-w` (`--worktree`) creates or reuses a worktree for the session and starts the agent inside it:

```bash
claude -w feature-notes
```

Isolation is enforced: a worktree session and its subagents are blocked from editing files or running destructive git commands against the main checkout, using real path checks.

Learn the manual form first anyway. It works everywhere git does, and it is what `-w` does for you.

### Commands Introduced

The `-w` (`--worktree`) flag on `claude`. The rest combines the worktree workflow with headless runs and local commits from earlier topics.

## Worktree sources and settings - `claude -w`: Arguments, Location, and Setup

The argument to `-w` decides where the branch comes from.

### Arguments

| Argument | What you get |
|---|---|
| A name (`-w feature-notes`) | A worktree on a new or reused branch of that name |
| A PR number (`-w #123`) | The remote is fetched and the worktree branches from that pull request |
| A GitHub PR URL | Same, when the number alone is ambiguous |
| A GitLab MR URL | Recognized since 2.1.233, shown as `!N` in the session |
| Nothing | A generated name for a throwaway branch |

Reviewing a colleague's PR costs one command and leaves your own checkout untouched.

### Choosing the Base

- `--ref` sets the starting branch or commit for one session.
- `worktree.baseRef` sets the project default, useful when work branches from `develop` instead of the default branch.

### Where Worktrees Live

- Created under `.claude/worktrees/<name>` inside the repository, so they are easy to find and clean up.
- On exit, the worktree is removed when that is safe.
- The transcript can be resumed in the worktree it belongs to.

### Making the Checkout a Working Environment

A fresh checkout often lacks git-ignored files such as `.env`, local certificates, or a seeded database. Three settings help:

```json
{
  "worktree": {
    "symlinkDirectories": ["node_modules"],
    "sparsePaths": ["services/api", "libs/shared"],
    "bgIsolation": true
  }
}
```

- `symlinkDirectories`: link heavy directories to the main checkout instead of copying them.
- `sparsePaths`: check out only the parts of a large monorepo the task needs.
- `bgIsolation`: controls whether background sessions get their own worktrees.

#### `.worktreeinclude`

Ignored files that must be **copied** (not linked) go in a `.worktreeinclude` file at the repo root, listed like `.gitignore` paths. Every new worktree gets a copy, which is how a `.env` reaches a session that would otherwise have no configuration.

### When Git Is Not the Tool

- **`WorktreeCreate`** hook: replaces the creation step and returns the path it made.
- **`WorktreeRemove`** hook: runs the cleanup.
- **`EnterWorktree` / `ExitWorktree`** tools: let Claude move itself into a worktree mid-task instead of being launched into one.

### Introduced in This Node

`-w` (name, `#PR`, or PR/MR URL), `--ref`, `worktree.baseRef`, `worktree.symlinkDirectories`, `worktree.sparsePaths`, `worktree.bgIsolation`, `.worktreeinclude`, and the `WorktreeCreate` and `WorktreeRemove` hooks.

## Fleets and collecting their results

# Running a Fleet of Agents

A fleet is several agent tasks running at the same time, each in its own working directory, each committing to its own branch, all sharing one repository.

```
One repository
├── /root/repo-docs    # branch task-docs
└── /root/repo-tests   # branch task-tests
```

## Why Not One Checkout?

A single checkout has one copy of each file, so concurrent agents race. Whichever writes last wins, and one task's commit can bundle in the other's half-finished edits. There is no error message, just quietly wrong results.

## Launching

- **By hand:** two terminals and two `-w` sessions.
- **Headless:** use the manual form, since scripts want explicit paths.

```bash
git -C /root/repo worktree add -b task-docs /root/repo-docs
```

Then start the run from inside the new directory.

To launch several at once, use shell job control:

- End each launch line with `&`.
- Redirect each run's output to a file inside its own worktree.
- Use `wait` to hold the script until every launch returns.

Give the branch and directory the same task name, so `git worktree list` reads as a status board.

## Collecting

A fleet's output is not the files in its worktrees but the **branches** they committed. Branches survive cleanup, carry a name and an author, and merge on your terms. Collect from the main checkout:

```bash
git log --oneline --all          # every branch's commits: the arrival board
git show task-docs:DOCS.md       # read a file straight from a branch
git diff main task-docs          # compare a branch against the base
```

## Three Outcomes Per Task

| Outcome | Action |
|---|---|
| **Accept** | Merge the branch as usual |
| **Reject** | Delete the branch and remove the worktree (one command, since main never held the failed attempt) |
| **Retry** | Remove the worktree, keep or reset the branch, relaunch with a sharper prompt; the old attempt stays in history for comparison |

## Cleanup

```bash
git worktree remove /root/repo-docs
```

This never deletes the branch or its commits. Run it as soon as a task is merged or rejected. When `git worktree list` is back to one line, the fleet is done.

## Failure Isolation

The payoff: one task failing leaves one branch without its deliverable, while every other branch stays intact.

## Commands Introduced

- Colon form of `git show` (`git show <branch>:<file>`)
- `--all` flag on `git log`
- `git diff` between two branches
- Shell `&` and `wait` (from hour 025)