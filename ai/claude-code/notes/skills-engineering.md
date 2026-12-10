# Skills engineering


## Descriptions that trigger

### Core idea

The `description` line in `SKILL.md` carries more weight than any other, because it is the **only input** the agent uses to decide whether to load a skill automatically.

### Two ways a skill loads

| Way | Trigger |
|---|---|
| **Explicit** | Someone types `/name` |
| **Automatic** | The agent decides the request matches the skill's description |

The automatic path is what makes a skill library feel effortless.

### What the matcher sees

- The agent scans **descriptions, not skill bodies**.
- The body loads only after a description wins.
- So the description is a **routing surface**. It succeeds or fails on one question: *does it contain the words a real request would contain?*

```
Request arrives -> Any description matches?
    yes -> That SKILL.md loads -> Body instructions apply
    no  -> Agent works unaided
```

### Anatomy of a good description

Two jobs, in order: **what the skill does**, then **when to use it**.

```text
Bad:  Helper for releases.
Good: Draft release notes from a list of changes. Use when asked
      for release notes, a changelog, or a summary of what shipped.
```

- The good version includes phrases requests actually contain: "release notes", "changelog", "what shipped".
- The bad version matches nothing a teammate would type.
- Concrete task nouns and the user's own vocabulary beat abstract labels.

### Two failure modes

- **Too vague** ("Helper stuff", "utilities", "misc tools"): never matches a concrete request, so the skill exists but never fires.
- **Too greedy** ("use for any writing task"): fires on requests it handles badly and competes with better-suited skills. Scope it to what the body genuinely covers.

### Overlap between skills

- With many skills installed, descriptions also compete with each other.
- If two descriptions both plausibly claim a request, routing becomes a coin flip.
- **Fix:** keep trigger phrases disjoint from neighbors, e.g. one skill owns "release notes", another owns "database migrations", so no request is ambiguous.
- The lab installs two skills and proves, from an artifact, which one a request selected.

### Takeaways

1. Write the description as *what it does + when to use it*.
2. Use the words real requests contain.
3. Avoid vague and greedy wording.
4. Keep trigger phrases distinct across skills.


## Progressive disclosure and testing - Skill Body and Progressive Disclosure (Summary)

### Core idea

A skill costs nothing until it loads. Once loaded, every line of its body occupies context. Skills engineering is managing that trade:

- Description: **cheap and always visible**
- Body: **loaded on demand**
- Heavy reference material: **one step further away still**

### Three layers of disclosure

| Layer | When it loads | What belongs there |
|---|---|---|
| **Description** | Scanned for every request | A sentence or two |
| **SKILL.md body** | When the skill fires | Instructions needed on every use: steps, output format, rules |
| **Companion files** | Only when a specific run needs them | Reference material the body points to |

A skill is a folder, so companion files sit beside `SKILL.md`:

```
~/.claude/skills/release-notes-writer/
  SKILL.md          # description + core instructions
  style-guide.md    # read only when wording questions come up
  examples.md       # read only when the format is unclear
```

- The agent reads companion files with its file tools, only when needed.
- A body line like "for wording rules, read `style-guide.md`" gives a 500-line style guide a **marginal cost of zero** on runs that don't need it.
- Putting the same guide inside `SKILL.md` taxes **every** run.
- Same principle as the CLAUDE.md lesson (hour 010): always-loaded text must earn its place.

### Arguments

- Whatever the user types after the skill name arrives with the request, e.g. `/release-notes-writer just the last week`.
- Bodies that anticipate arguments ("if the request narrows the time range, honor it") feel like tools.
- Bodies that ignore them feel like canned text.

### Testing a skill like code

A skill is behavior, so test it. Make selection observable:

1. Have the body demand a **signature** the output can't otherwise contain, an exact marker line.
2. Send a matching request through a headless run.
3. `grep` the output artifact.

```bash
claude -p --model haiku "Write release notes for this week" > out.txt
grep "SKILL RELEASE ACTIVE" out.txt
```

- **Marker present:** the skill loaded and its instructions were followed.
- **Marker absent:** the description lost the routing decision and needs work.
- Rerun the same probe after every description edit to catch regressions, which is a test suite's job.
- The lab runs this proof against a competing skill.

### Commands introduced

None new. The lab uses headless runs (hour 034) as the test harness for skill selection.

### Takeaways

1. Keep descriptions short, bodies lean, and reference material in companion files.
2. Design bodies to handle arguments.
3. Add a marker line so skill selection can be tested with `grep`.


## Packaging, validating, and evaluating a skill - Shipping a Skill: Explained

### The big idea

A skill that only works in your own home folder is a **personal tool**. To **ship** it (make it dependable for others) you need three things:

1. Put it where the right sessions will find it.
2. Check that its files are valid.
3. Keep a test that fails if a future edit breaks triggering (the automatic matching of requests to the skill's description).

---

### 1. Where an installed skill lives

| Location | Scope |
|---|---|
| `/root/.claude/skills/<name>/SKILL.md` | **Personal:** every project on this machine |
| `.claude/skills/<name>/SKILL.md` | **This project only:** travels with the repo |
| Plugin `skills/<name>/SKILL.md` | **Inside a plugin:** namespaced by the plugin's name |

**Which one to choose**

- **Personal directory:** workflows you repeat across many repos.
  *Example:* a `standup-writer` skill you use on every project.
- **Project directory:** conventions specific to one codebase. Commit it to Git, and a teammate who clones the repo gets the skill for free.
  *Example:* a `migration-checklist` skill that only makes sense for this app's database.
- **Plugin:** when several skills travel together with commands or hooks, bundle them as one plugin (the next topic).

**"Namespaced by plugin"** means the plugin's name is added as a prefix, so two plugins can each have a skill called `review` without clashing. *Example:* `acme-tools:review` and `other-plugin:review`.

#### The packaging detail

> "A skills directory can itself carry a `.claude-plugin/plugin.json`, which turns the folder into a skills-directory plugin loaded as `<name>@skills-dir`."

In plain words: if you add a small file called `plugin.json` inside a `.claude-plugin/` folder next to your skills, Claude Code treats the whole folder as a plugin. That is the bridge from "just a folder of skills" to "a bundle you can distribute".

```
my-skills/
  .claude-plugin/
    plugin.json        <- this file makes the folder a plugin
  release-notes-writer/
    SKILL.md
  standup-writer/
    SKILL.md
```

It is then loaded under the name `my-skills@skills-dir`.

---

### 2. Validate before you ship

A `SKILL.md` with broken frontmatter (the `---` block at the top holding `name` and `description`) **fails quietly**: no error appears, the skill just never shows up. That is hard to notice, so let the CLI check for you:

```bash
claude plugin validate /root/.claude/skills
```

**What it does:** It scans the whole tree and reports invalid frontmatter, missing required fields, and malformed component files.

**`--strict`:** normally warnings are only shown, but with `--strict` they also make the command fail. Use it in a pre-merge script (a check that runs before code is merged), so a broken skill can't be merged.

```bash
claude plugin validate /root/.claude/skills --strict
```

*Example of what it catches:* a `SKILL.md` where you forgot the `description:` line. Without validation, the skill silently never triggers.

---

### 3. Evals turn triggering into a test suite

The **marker probe** from the previous node (printing `SKILL RELEASE ACTIVE` and grepping for it) is a manual test. **`claude plugin eval`** is the built-in version: you write test cases, it runs them against the skill, and it reports how often each case behaved as required.

```bash
claude plugin eval --case "release*" --json /root/eval.json
```

**What it does:** It runs only the cases whose names match `release*` and saves machine-readable results to `/root/eval.json`.

#### The flags, explained

| Flag | What it controls | Example |
|---|---|---|
| `--ablation with-without` | Runs each case **with and without** the plugin, so you see what the skill actually changed | Same request run twice: does the output differ? |
| `--case <glob>` / `--tag <tag>` | Selects a subset of cases (a *glob* is a name pattern with `*` as wildcard) | `--case "release*"` runs `release-basic`, `release-weekly`, etc. |
| `--runs <n>` | Repeats each case n times to expose **variance** (results that change between runs) | `--runs 5`: a case passing 3 of 5 times is flaky, not reliable |
| `--threshold <n>` | The pass rate below which the whole eval **fails**; useful as a **CI gate** (an automatic check that blocks bad changes) | `--threshold 0.8`: fail if under 80% pass |
| `--json <path>` / `--report <path>` | Machine-readable results / an HTML report | `--report out.html` |
| `--max-cost-usd <n>` | Caps what a sweep can spend | `--max-cost-usd 5` stops at $5 |

#### Why ablation matters

If a skill scores the **same with and without** it, it isn't earning its place in context. There are two likely reasons:

- Its description isn't winning the request (it never loads), or
- Its body adds nothing the base model didn't already know.

*Example:* a skill that says "write clear release notes" probably changes nothing, because the model already does that. A skill that enforces your team's exact format and wording rules will show a clear difference.

#### "This VM" note

- `validate` runs locally and is safe to try.
- `eval` consumes real model calls (and money) through the lab gateway, so read the flags here, and run a real sweep only on a machine where you control the budget.

---

### 4. Version it like code

A shipped skill should:

- live in a repository,
- change through review (pull requests),
- carry its eval cases beside it.

When someone edits a description, the eval run tells you whether routing **improved or quietly regressed** (got worse without anyone noticing).

**The loop:** edit, validate, eval.

That loop is the difference between a prompt someone pasted once and a skill a team can depend on.

---

### Commands introduced

| Command | Purpose |
|---|---|
| `claude plugin validate <path>` | Structural checks on skills (frontmatter, required fields, component files) |
| `claude plugin validate <path> --strict` | Same, but warnings also fail; use in pre-merge scripts |
| `claude plugin eval` | Run written test cases against a skill and report pass rates |

Eval flags: `--case`, `--tag`, `--ablation`, `--runs`, `--threshold`, `--json`, `--report`, `--max-cost-usd`.

