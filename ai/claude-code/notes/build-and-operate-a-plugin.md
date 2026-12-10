# Build and operate a plugin

## Local plugin layout

### The big idea

- A **skill** customizes **one** behavior.
- A **plugin** bundles **several** customizations (skills, commands, hooks, etc.) into **one folder** that you can install, version, update, and uninstall **as a single unit**.

**Example:** your team has a `summarize` skill and a `/standup` command. Instead of sharing them separately, you put both in one folder called `team-tools`. A teammate installs `team-tools` once and gets both. When you improve it, they update once.

#### Do you need a marketplace?

No. A **marketplace** is just a place that distributes plugins, but the format doesn't require one. A plugin is only a directory, so a directory in a shared Git repo distributes just as well. Teammates can get it by cloning the repo.

---

### The shape of a plugin

```
team-tools/
  .claude-plugin/
    plugin.json      # identity and component wiring
  skills/
    summarize/
      SKILL.md       # a skill, same format as always
  commands/
    standup.md       # a custom slash command
  agents/            # subagent definitions, namespaced by path
  workflows/         # saved dynamic workflows
  hooks/
    hooks.json       # hook definitions
  .mcp.json          # MCP servers, paths via ${CLAUDE_PLUGIN_ROOT}
  .lsp.json          # language server definitions
  output-styles/     # output style markdown
  themes/            # terminal themes (experimental)
  monitors/          # background monitor processes (experimental)
```

#### What is required

- **Only** `.claude-plugin/plugin.json` is required.
- Inside it, **only `name`** is required.
- Every other folder is optional. Include only what you need.

**Smallest possible plugin:** a folder containing `.claude-plugin/plugin.json` with just a name. It does nothing useful, but it is valid.

#### No new file formats

The files inside keep the formats you already know:

| Path in the plugin | What it is |
|---|---|
| `skills/<name>/SKILL.md` | An ordinary skill |
| `commands/<name>.md` | An ordinary custom slash command (`standup.md` becomes `/standup`) |
| `agents/*.md` | Ordinary subagent definitions |

A plugin is therefore not a new technology. It is an **agreed place to put files you already have**.

#### Quick glossary of the optional folders

- **Hooks:** commands that run automatically on events (e.g. before or after a tool runs).
- **MCP servers (`.mcp.json`):** connections to external tools and data.
- **`${CLAUDE_PLUGIN_ROOT}`:** a variable meaning "the folder where this plugin is installed", so paths still work wherever the plugin lands.
- **LSP (`.lsp.json`):** language servers, which give editors code intelligence.
- **Output styles / themes / monitors:** appearance and background extras (themes and monitors are experimental).

#### The manifest (`plugin.json`)

```json
{
  "name": "team-tools",
  "description": "Team helpers bundling a summarize skill and a standup command",
  "version": "0.1.0"
}
```

- `name`: required, the plugin's identity.
- `description` and `version`: optional but useful. The version is how updates are tracked.

---

### Where an installed plugin is enabled

Installing a plugin and **enabling** it are separate. Enabling is a **settings decision** with four scopes:

| Scope | File | Who it affects |
|---|---|---|
| **user** | `~/.claude/settings.json` | You, in every project |
| **project** | `.claude/settings.json` | Everyone who clones the repo |
| **local** | `.claude/settings.local.json` | You, in this project only |
| **managed** | Admin policy | Force-enabled by the organization |

**Examples:**

- Enable `team-tools` at **user** scope if you want it in all your projects.
- Enable it at **project** scope (committed to Git) so every teammate who clones the repo gets it.
- Enable it at **local** scope to try it out in one project without affecting anyone else.
- **Managed** is set by an admin, for something the whole company must have.

#### Two more paths

- **Local cache:** a plugin installed from a marketplace is **copied** into a local cache folder. Relative paths inside the plugin resolve inside that installed copy, **not** your current working directory. So don't write paths that assume your project folder.
- **`${CLAUDE_PLUGIN_DATA}`:** a folder where a plugin can keep **state** (e.g. saved settings or history) that **survives updates**. It can also survive an uninstall if you ask it to.

---

### Validating a manifest

A `plugin.json` with a JSON syntax error (for example, a missing comma) fails **silently**, often at the worst moment. A quick check uses `jq`:

```bash
jq -e '.name' /root/plugins/team-tools/.claude-plugin/plugin.json
```

**What it does:** `jq` reads the JSON file and extracts the `name` field. The `-e` flag makes it exit with a **nonzero status** if the query finds nothing.

| Situation | Result |
|---|---|
| Valid JSON with a `name` field | Prints `"team-tools"` and exits `0` (success) |
| Broken JSON | Error and nonzero exit |
| Valid JSON but no `name` field | Prints `null` and exits nonzero |

Scripts and CI checks can use that exit code to block a bad manifest automatically.

The CLI has a more thorough version, `claude plugin validate`, covered in the lifecycle node.

---

### Commands introduced

| Command | Purpose |
|---|---|
| `jq -e '<query>' file.json` | Query a JSON file and exit nonzero if the query fails, which turns manifest validation into a scriptable check |

---

### Takeaways

1. Skill = one behavior. Plugin = a bundle of several, handled as one unit.
2. A plugin is just a directory. Only `.claude-plugin/plugin.json` with a `name` is required.
3. Components keep their existing formats. Nothing new to learn.
4. Enabling has four scopes: user, project, local, managed.
5. Validate the manifest with `jq -e '.name'` before shipping.


## Manifest fields, user config, LSP, and monitors

### The big idea

The previous node said only `name` is required in `plugin.json`. This node covers everything else, in two parts:

1. **Metadata** that makes a plugin installable by someone who did not write it.
2. **Wiring** for two component types that run real processes on the user's machine: **LSP servers** and **monitors**.

---

### 1. Manifest fields worth knowing

| Field | What it does |
|---|---|
| `name` | The only required field, the plugin's identifier |
| `$schema` | Points at the manifest schema so editors can validate (autocomplete and red squiggles for mistakes) |
| `displayName`, `version`, `description` | Human-friendly name, semantic version (e.g. `1.2.0`), and a summary |
| `author`, `homepage`, `repository`, `license`, `keywords` | Distribution metadata: who made it, where to find it, how it's licensed |
| `defaultEnabled` | Enable the plugin automatically when it is installed |
| `skills`, `commands`, `agents`, `workflows`, `hooks`, `mcpServers`, `outputStyles`, `lspServers` | Override or add component paths when your layout is **not** the default |
| `experimental.themes`, `experimental.monitors` | Declare theme and monitor paths |
| `dependencies` | Require other plugins, with version constraints |
| `userConfig` | Declare typed settings the installer is asked to fill in |

**Examples:**

- **Custom layout:** by default skills are found in `skills/`. If your repo keeps them in `ai/my-skills/`, set `"skills": "ai/my-skills"` in the manifest so the plugin still finds them.
- **Dependencies:** `team-tools` might need a `shared-utils` plugin at version 2 or higher, so it declares that and the installer knows to require it.
- **`defaultEnabled`:** without it, a user installs the plugin and then has to enable it separately. With it, it's on right away.

---

### 2. `userConfig`: asking the installer for values

#### The problem

A plugin that talks to an internal service can't hardcode the service URL, and it must **never bake in a token** (anyone who gets the plugin would get the secret). So the plugin declares *what it needs to know*, and the **install flow asks the user**.

```json
{
  "name": "team-tools",
  "userConfig": {
    "apiUrl": {
      "type": "string",
      "title": "Service URL",
      "required": true,
      "default": "https://reports.internal"
    },
    "apiToken": {
      "type": "string",
      "title": "API token",
      "sensitive": true,
      "required": true
    }
  }
}
```

**What happens at install time:**

- The installer is asked for **Service URL** (pre-filled with the default `https://reports.internal`, and it can't be left empty).
- The installer is asked for **API token** (required, and handled as a secret).

#### The allowed properties

Each entry needs a `type`. It may also carry:

| Property | Meaning |
|---|---|
| `title` | The label shown to the user |
| `description` | Help text |
| `required` | Must be provided |
| `default` | Pre-filled value |
| `sensitive` | Treat as a secret |
| `multiple` | Allow more than one value |
| `min`, `max` | Bounds (e.g. number range or count) |

#### Why `sensitive` matters

Marking a value `sensitive` is the difference between:

- a secret the tool **handles carefully**, and
- a secret **sitting in a shared config file** where it could be committed or copied around.

Always mark tokens, passwords, and keys as `sensitive: true`.

#### Unattended installs

A company rolling the plugin out to many machines can't have a human type answers on each one. Instead, a fleet can pass the same answers as **repeated install-time config arguments** (flags on the install command), so nobody is prompted.

---

### 3. LSP servers

**LSP** = Language Server Protocol. A **language server** is a program that understands a programming language (types, errors, definitions). An `.lsp.json` entry starts one so the agent gets **real diagnostics** (actual error messages from the language tooling) instead of **guessing at type errors**.

**Example:** without an LSP, the agent edits a TypeScript file and *thinks* it compiles. With a TypeScript language server, it is told immediately: "line 12: `string` is not assignable to `number`".

#### The fields

| Field | Purpose |
|---|---|
| `command`, `args`, `env` | How to start the server (the program, its arguments, environment variables) |
| `extensionToLanguage` | Map file extensions to language IDs, e.g. `.ts` to `typescript` |
| `transport` | How Claude talks to the server: `stdio` or `socket`. The runtime currently uses `stdio` |
| `initializationOptions`, `settings`, `workspaceFolder` | Server configuration |
| `startupTimeout`, `shutdownTimeout` | Bound how long starting and stopping may take |
| `restartOnCrash`, `maxRestarts` | Crash recovery policy |
| `diagnostics` | Inject or suppress diagnostics after edits |

**Terms:**
- **stdio:** the server reads and writes through standard input/output, like a pipe.
- **Diagnostics:** the errors and warnings the server reports.

#### The two fields people get wrong

| Field | The mistake | The consequence |
|---|---|---|
| `maxRestarts` | Leaving it uncapped | A server that crashes on a malformed file **restarts forever**, wasting CPU |
| `startupTimeout` | Setting it too tight | A slow server on a large repo **looks like a broken plugin** because it gets killed before it finishes starting |

**Example:** a Rust language server on a huge repo may need 60 seconds to index. A 10-second `startupTimeout` makes it fail every time. Set a realistic timeout and a small `maxRestarts` (e.g. 3).

---

### 4. Monitors

A **monitor** is a **persistent background process** the plugin owns. Examples:

- a file watcher,
- a log tailer (continuously reading a log file),
- a test runner in watch mode (reruns tests when files change).

Each declares `name`, `command`, and `description`, plus **when it starts**:

| `when` value | Behavior |
|---|---|
| `"always"` | Starts on session start and on reload |
| `"on-skill-invoke:<skill-name>"` | Starts **once**, the first time that plugin skill runs |

#### Prefer `on-skill-invoke`

An `always` monitor spends **CPU and attention in every session**, including sessions that never touch the plugin's domain. The on-invoke form gives you the same capability **only when it's relevant**.

**Example:** a plugin has a `deploy-check` skill and a monitor that tails the deployment log.

- `"when": "always"`: the log tailer runs in every session, even when you're just editing docs.
- `"when": "on-skill-invoke:deploy-check"`: the tailer starts only the first time you actually run `deploy-check`.

---

### "This VM" note

Monitors and LSP servers run **real processes**, so on the lab machine treat their schemas as **design knowledge** (things to understand, not to run). The lab grades the **manifest and file components**, because that is where most plugin mistakes actually happen.

---

### Takeaways

1. Beyond `name`, add metadata (`version`, `description`, `author`, `license`) so strangers can install the plugin.
2. Use `userConfig` to ask for URLs and tokens at install time. **Never hardcode secrets**, and mark them `sensitive: true`.
3. LSP servers give the agent real diagnostics. Always cap `maxRestarts` and set a realistic `startupTimeout`.
4. Monitors are background processes. Prefer `on-skill-invoke:<skill-name>` over `always`.

## The plugin lifecycle on the command line


### The big idea

Everything a plugin does over its life has a CLI verb. A **verb** here is a `claude plugin <something>` subcommand. Learning them turns a directory you wrote into something a team can run.

The lifecycle:

```
init -> validate -> install (with a scope) -> update -> uninstall (or prune)
```

Plus a few extras: `list`, `details`, `enable`/`disable`, `tag`, and `eval`.

---

### 1. Scaffold and validate

#### `init`: create a starter plugin

```bash
claude plugin init team-tools --description "Team helpers" --with skills,hooks,mcp
```

**What it does:** It creates the plugin folder with a `plugin.json` manifest and the component folders you ask for.

- `plugin new` is another spelling of `plugin init`.
- `--with` picks components from: `skills`, `agents`, `hooks`, `mcp`, `lsp`, `output-style`, `channel`.
- `--force` overwrites an existing scaffold.

**Term:** *scaffold* means generate a ready-made skeleton you then fill in.

**Result of the example above:**

```
team-tools/
  .claude-plugin/plugin.json
  skills/
  hooks/
  .mcp.json
```

#### `validate`: check it before you ship

```bash
claude plugin validate /root/plugins/team-tools --strict
```

**What it does:** It reads the plugin, its marketplace entry (if it has one), and the skills, agents, and commands inside it, then reports problems.

| Mode | Behavior |
|---|---|
| Without `--strict` | Warnings are shown, but the command still **exits 0** (counts as success) |
| With `--strict` | Warnings **fail** the run |

Use `--strict` in a **pre-merge script** (a check that runs before code is merged), so a plugin with warnings can't slip through.

---

### 2. Install, inspect, update, remove

| Command | What it does |
|---|---|
| `claude plugin install <plugin>` | Install from a configured marketplace. `-s user\|project\|local` picks the **scope** (who it affects) |
| `claude plugin install --config key=value` | Supply the plugin's declared `userConfig` answers **without prompting**. Repeatable |
| `claude plugin install -y` | Accept a marketplace command source **non-interactively** (answers "yes" for you) |
| `claude plugin list [--json] [--available]` | Show installed plugins, or (with `--available`) everything the marketplaces offer |
| `claude plugin details <name>` | Show a plugin's components and its **projected token cost** |
| `claude plugin update <name>` | Pull a newer version. Components reload on restart |
| `claude plugin enable <name>` / `disable <name>` | Turn it on or off **without uninstalling**. `disable --all` silences everything |
| `claude plugin uninstall <name>` | Remove it. `--keep-data` preserves its data directory. `--prune` also drops unused auto-dependencies |
| `claude plugin prune --dry-run` | **List** auto-installed dependencies nothing needs anymore (without deleting) |
| `claude plugin tag` | Create a validated release tag named `{name}--v{version}`, with `--dry-run` and `--push` |

**Examples:**

```bash
# Install for everyone who clones this repo, with the answers supplied up front
claude plugin install team-tools -s project \
  --config apiUrl=https://reports.internal \
  --config apiToken=abc123

# Turn it off temporarily without losing it
claude plugin disable team-tools

# Uninstall but keep its saved state
claude plugin uninstall team-tools --keep-data
```

**Terms:**
- **Scope:** `user` (you, all projects), `project` (everyone who clones the repo), `local` (you, this project only).
- **Auto-dependency:** a plugin installed automatically because another plugin required it. When nothing needs it anymore, `prune` finds it.
- **`--dry-run`:** show what *would* happen without doing it.
- **Release tag:** a Git label for a version, e.g. `team-tools--v0.1.0`.

#### Build the habit: check `details`

`claude plugin details <name>` shows the **projected token cost**: what the plugin costs in context **every session**, before it does anything useful.

**Example:** a bundle that loads 6 skill descriptions and 4 command definitions is not free. If nobody triggers that plugin, it is pure overhead. Check the cost before you install it for a whole team.

### Trying a plugin without installing it

For a plugin you're still writing, two flags skip installation entirely:

| Flag | What it does |
|---|---|
| `--plugin-dir <path>` | Loads a directory or zip **for one session** |
| `--plugin-url <url>` | **Fetches** a plugin from a URL for one session |

Both are repeatable and are the right way to test a change before shipping.

```bash
claude --plugin-dir /root/plugins/team-tools
```

---

### 3. Evaluate before you ship

`claude plugin eval` runs written test cases against the plugin and reports the **pass rate**.

| Flag | Purpose |
|---|---|
| `--ablation with-without` | Adds a **baseline run with the plugin disabled**, the only honest way to show the bundle changed anything |
| `--case <glob>`, `--tag`, `--runs <n>` | Choose which cases to run, and how many times each |
| `--threshold` | Turns the eval into a **gate**: fail if the pass rate is below it |
| `--json <path>`, `--report <path>` | Machine-readable results and an HTML summary |
| `--max-cost-usd` | Caps the spend |

**Why the cap matters:** a repeated eval is **many model calls**, and each costs money. With 20 cases and `--runs 5`, that is 100 runs, doubled by the `with-without` ablation.

**Example:**

```bash
claude plugin eval --ablation with-without --runs 3 --threshold 0.8 --max-cost-usd 5
```

Runs every case 3 times, with and without the plugin, fails if the pass rate is under 80%, and stops spending at $5.

---

### "This VM" note

On the lab machine:

- **Cannot install from a marketplace.** Marketplace installs need a reachable HTTPS host, and archive sources reject loopback URLs.
- **Can exercise:** `plugin init`, `plugin validate`, and the `--plugin-dir` session load.
- **The install and update verbs** are for a machine with a real marketplace behind it.

---

### Commands introduced

| Command | Purpose |
|---|---|
| `claude plugin init` (or `new`) | Scaffold a plugin |
| `claude plugin validate` | Check structure (`--strict` fails on warnings) |
| `claude plugin install` | Install (with `-s` scope, `--config`, `-y`) |
| `claude plugin list` | Show installed or available plugins |
| `claude plugin details` | Show components and projected token cost |
| `claude plugin update` | Pull a newer version |
| `claude plugin enable` / `disable` | Toggle without uninstalling |
| `claude plugin uninstall` | Remove (`--keep-data`, `--prune`) |
| `claude plugin prune` | Clean up unused auto-dependencies |
| `claude plugin tag` | Create a validated release tag |
| `claude plugin eval` | Run test cases and report the pass rate |
| `--plugin-dir` / `--plugin-url` | Load a plugin for one session only |

---

### Takeaways

1. The lifecycle is: init, validate, install, update, uninstall (or prune).
2. Use `validate --strict` in pre-merge scripts.
3. Check `details` for token cost before rolling a plugin out.
4. Test changes with `--plugin-dir` before shipping.
5. Use `eval` with `--ablation with-without` to prove the plugin actually helps, and cap spending with `--max-cost-usd`.


Validation is the structural check, it reads the manifest along with the skills, agents, and commands inside the bundle, and the strict flag makes warnings fail the run instead of scrolling past. An eval measures behavior, which matters but assumes the components already load. A manual install proves loading on one machine and leaves nothing in CI. A jq query on the name field catches only the crudest manifest error and says nothing about the components.