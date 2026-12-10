# Plugin marketplace

## marketplace.json anatomy

### The big idea

A **marketplace** is just a **catalog of plugins**: a folder (usually a Git repo) with one special file listing which plugins are available and where to find them. It doesn't change how plugins are built. It only says where they are.

**Analogy:** a plugin is a book; a marketplace is the library's catalog card index that tells you which books exist and which shelf they're on.

---

### 1. The file and its place

> "A marketplace is a directory (usually a git repository) whose root contains `.claude-plugin/marketplace.json`. That path is the entire qualification; anything that can serve the directory can be a marketplace."

In plain words:

- Any folder that has a file at `.claude-plugin/marketplace.json` **is** a marketplace.
- Nothing else is required: no special server or registration.
- "Anything that can serve the directory" means a Git host, a shared drive, or a local folder, as long as people can reach the folder.

```
team-market/                      <- the marketplace (a Git repo)
  .claude-plugin/
    marketplace.json              <- the catalog file (this makes it a marketplace)
  plugins/
    review-helper/                <- a plugin the catalog lists
      .claude-plugin/plugin.json
      commands/
      skills/
```

#### The catalog file

```json
{
  "name": "team-market",
  "owner": { "name": "Platform Team" },
  "plugins": [
    {
      "name": "review-helper",
      "source": "./plugins/review-helper",
      "description": "Code review chores for our repos"
    }
  ]
}
```

---

### 2. The fields

| Field | What it does | In the example |
|---|---|---|
| `name` | Identifies the **marketplace itself** | `team-market` |
| `owner` | Says who maintains the catalog | Platform Team |
| `plugins` | The catalog: one entry per plugin | `review-helper` |

**Each plugin entry** has:

- `name`: the plugin's name.
- `source`: where the plugin's directory comes from.
- `description`: a summary shown when browsing.

#### Unclear sentences explained

> "`name` identifies the marketplace itself. Consumers see it when they add the marketplace and when they browse its contents."

The marketplace's name is what people **see and type** when they add it or list its plugins.
*Example:* a teammate adds `team-market`, then browses and sees "review-helper" listed under it.

> "`owner` says who maintains the catalog. An object with at least a `name` keeps the trust question answerable: whose judgment am I importing when I install from here?"

Installing plugins means **running someone else's instructions and code**. The `owner` tells you **whose work you're trusting**. It's an object (curly braces) so you can add more details later, but it needs at least a `name`.
*Example:* `"owner": { "name": "Platform Team" }` tells installers the internal platform team curates this catalog. If the owner were a stranger, you'd think harder before installing.

> "The plugin entries point at plugin directories in the hour 016 layout... The marketplace adds nothing to that format; it only says where to find it."

A plugin listed in a marketplace is **the same plugin folder** you built earlier (manifest at `.claude-plugin/plugin.json`, plus `commands/`, `skills/`, etc.). The marketplace doesn't wrap or modify it. It's only a pointer.

---

### 3. The marketplace of one

> "The `source` in the example is a relative path, which means the plugin lives inside the marketplace directory itself."

`"./plugins/review-helper"` is a path **relative to the marketplace folder**. So the catalog and the plugin it lists sit **in the same repo**, versioned together.

This is the smallest useful marketplace:

- **One repo** holds the catalog file *and* the plugins it lists.
- Teams commonly keep this in their tooling repo.
- Inside Claude Code, `/plugin` can add such a folder **by path**, with no hosting needed.

**Example:** your team's `tooling` repo contains `.claude-plugin/marketplace.json` and a `plugins/` folder. A teammate clones the repo, runs `/plugin`, adds the folder as a marketplace, and sees `review-helper` available to install.

#### What comes next

- **The lab:** you build one by hand (catalog, entry, and the plugin it points to), and use `jq` to prove each file is valid JSON.
- **The next node:** covers other kinds of `source` (such as remote ones) and **pinning**, which fixes a plugin to a specific version so a remote source can't change under you.

---

### Commands introduced

None new.

| Tool | Role |
|---|---|
| `jq` | Introduced in hour 016. The lab uses it to check that JSON files parse |
| `/plugin` | The interactive plugin manager, including adding a marketplace by path |

---

### Takeaways

1. A marketplace is a folder with `.claude-plugin/marketplace.json` at its root. That file is the only requirement.
2. The file has three main parts: `name` (the marketplace), `owner` (who to trust), and `plugins` (the catalog).
3. Each plugin entry needs a `name`, a `source` (where the plugin lives), and a `description`.
4. Plugins keep the same format as before. The marketplace only points to them.
5. A relative `source` (`./plugins/...`) gives the simplest setup: one repo holding both the catalog and its plugins.


## Sources and pinning



### The big idea

Every plugin entry in a marketplace answers one question: **where do the plugin's files come from?** There are three kinds of answer, and each one carries a different level of **trust** (how sure you can be that what you install is what you reviewed).

**Analogy:** buying a tool from your own workshop shelf (you saw it yourself), ordering it from a catalog that can change the item at any time, or ordering it in a sealed box with a verified serial number.

| Source kind | Where the files live | Trust |
|---|---|---|
| Local path | Inside the marketplace repo itself | Highest |
| Git repository | In a separate repo that changes on its own | Moves over time |
| Archive (zip) | At an HTTPS URL, optionally pinned with a digest | High if pinned, low if not |

---

### 1. Local paths

```json
{ "name": "review-helper", "source": "./plugins/review-helper" }
```

> "What you audit is what you run, reviewed and versioned in the same repository as the catalog."

**Meaning:** because the plugin sits in the same repo as the catalog, any change to it goes through the same review (pull requests, commit history) as the catalog. There is no gap between "what I checked" and "what gets installed".

**Example:** a teammate edits `plugins/review-helper/commands/review.md`. That change shows up in the repo's pull request, and you can read it before merging. Nothing can change behind your back.

This is the source the lab uses, and the right default for team-internal tooling.

---

### 2. Git repositories

An entry can point at a **separate Git repo**, so the plugin lives on its own and updates on its own schedule.

> "Convenient, but the trust target moves: you are now trusting whatever that repository serves at fetch time, which its maintainers can change after you reviewed it."

**Meaning:** you reviewed the plugin on Monday. On Friday its maintainer pushes a new commit. The next person who installs gets the Friday version, which **you never reviewed**. The thing you trust (the repo) is not fixed, it moves.

**Term:** *fetch time* is the moment someone installs or updates, when the files are downloaded.

**Example:** your marketplace points at `github.com/vendor/release-tools` on branch `main`. If a vendor commit adds a risky hook, every new install picks it up.

---

### 3. Archives, and the digest that tames them

Recent builds also accept an **archive source**: a zip file fetched over HTTPS, optionally pinned with a `sha256` digest.

```json
{
  "name": "release-tools",
  "source": {
    "source": "https://example.com/plugins/release-tools.zip",
    "sha256": "9f2a1c...e7"
  }
}
```

**Terms:**
- **Archive:** a packaged file such as a `.zip` holding the plugin's folder.
- **sha256 digest:** a fingerprint of a file. Run the file through the SHA-256 algorithm and you get a long string of hex characters. Change **one byte** of the file and the fingerprint changes completely.
- **Pinned:** fixed to one exact version, here by recording its fingerprint.

> "The digest changes the meaning of the URL. Without it, you install whatever the host serves today. With it, the install fails loudly unless the fetched bytes hash to exactly the digest you recorded..."

| | Without `sha256` | With `sha256` |
|---|---|---|
| What you get | Whatever the host serves **today** | Only the exact file you audited |
| If the file changes | You install the new version silently | The install **fails loudly** |

**Example:** you audit `release-tools.zip` in June and record its digest. In July, someone swaps the zip on the server for a malicious one. Its fingerprint no longer matches, so the install **refuses**. "The zip I audited last month" and "the zip being installed now" are **provably the same file**.

> "That is the supply-chain habit worth copying into any tooling you distribute."

**Term:** *supply chain* means everything your software depends on that someone else provides. Pinning with a digest protects that chain.

#### Two constraints on archive sources

- The URL must be a **real HTTPS host**. Plain `http` and loopback addresses (like `localhost`) are refused.
- The lab VM can't reach external hosts, so archive installs stay **conceptual** here. What you practice is the catalog format and the local source, which transfer unchanged.

---

### 4. The trust model in one sentence

> "A marketplace entry is exactly as trustworthy as its source is auditable: a relative path you reviewed beats a pinned archive, which beats an unpinned URL or a moving git branch."

**The ranking, best to worst:**

1. **Relative path you reviewed:** same repo, same review process.
2. **Pinned archive (with `sha256`):** fixed, verifiable file.
3. **Unpinned URL or moving git branch:** can change without you knowing.

**Why this matters so much:** there is **no central review** in this system (nobody checks plugins for you), and plugins can ship **hooks that run shell commands** on your machine. A tampered plugin could therefore run arbitrary commands.

---

### Commands introduced

None. Archive sources and digests are concept material on this VM. The lab builds the local form.

---

### Takeaways

1. Each plugin entry says where the plugin's files come from. Three kinds exist: local path, git repo, archive.
2. Local path: what you audit is what you run. Best default for internal tooling.
3. Git repo: the content can change after you reviewed it.
4. Archive plus `sha256`: install fails unless the bytes match the fingerprint you recorded.
5. Trust ranking: reviewed relative path, then pinned archive, then unpinned URL or moving branch.
6. Plugins can run shell commands through hooks, so source trust is a real security decision.