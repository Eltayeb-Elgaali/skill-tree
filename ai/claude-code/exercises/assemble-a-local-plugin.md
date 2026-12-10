# Assemble a local plugin

# Task

Bundle two customizations into one plugin directory a teammate could clone and use (no marketplace). Create:

- `/root/plugins/team-tools/.claude-plugin/plugin.json`: valid JSON with `name` (`team-tools`), `description`, `version`, and a `userConfig` object with one entry `apiUrl` whose `type` is `"string"`, `required` is true, and which has a `title`.
- `/root/plugins/team-tools/skills/summarize/SKILL.md`: a skill that summarizes a repo or document, with `name:` and `description:` frontmatter.
- `/root/plugins/team-tools/commands/standup.md`: a command that builds a standup summary of recent work, using `git log`.
- `/root/plugins/team-tools/LAYOUT.md`: first line `# PLUGIN LAYOUT`, naming the manifest, the skills folder, and the commands folder, each with one sentence on its role.

Validate the manifest with `jq -e` before submitting.

# Solution

Only `.claude-plugin/plugin.json` (with `name`) is required for a plugin. The other folders keep their ordinary formats: `skills/<name>/SKILL.md` is a normal skill and `commands/<name>.md` is a normal slash command (`standup.md` becomes `/standup`). `userConfig.apiUrl` makes the installer supply the service URL instead of hardcoding it.

I haven't run these commands here, so check the output of step 6.

## Steps to execute

### 1. Create the folders

```bash
mkdir -p /root/plugins/team-tools/.claude-plugin \
         /root/plugins/team-tools/skills/summarize \
         /root/plugins/team-tools/commands
```

### 2. Write the manifest

```bash
cat > /root/plugins/team-tools/.claude-plugin/plugin.json << 'EOF'
{
  "name": "team-tools",
  "description": "Team helpers bundling a summarize skill and a standup command",
  "version": "0.1.0",
  "userConfig": {
    "apiUrl": {
      "type": "string",
      "title": "Service URL",
      "required": true
    }
  }
}
EOF
```

### 3. Write the skill

```bash
cat > /root/plugins/team-tools/skills/summarize/SKILL.md << 'EOF'
---
name: summarize
description: Summarize a repository or a document. Use when asked to summarize a repo, a codebase, a README, or a document.
---

Summarize the repository or document the user points to.

1. Read the main files first (README, top-level folders, or the document itself).
2. Write a summary of no more than 5 bullet points covering purpose, structure, and key details.
3. End with one line naming anything you could not read or were unsure about.
4. If the request narrows the scope (for example "just the docs folder"), honor it.
EOF
```

### 4. Write the command

```bash
cat > /root/plugins/team-tools/commands/standup.md << 'EOF'
---
description: Build a standup summary of recent work from git history
---

Build a standup summary of my recent work.

1. Run `git log --since="yesterday" --author="$(git config user.name)" --oneline` to list my recent commits.
2. If that returns nothing, run `git log -5 --oneline` and use those instead.
3. Write the summary in three short sections: Yesterday, Today, Blockers.
4. Base Yesterday only on the commits found. Do not invent work.
EOF
```

### 5. Write the layout doc

```bash
cat > /root/plugins/team-tools/LAYOUT.md << 'EOF'
# PLUGIN LAYOUT

The team-tools plugin bundles two customizations in one directory.

- `.claude-plugin/plugin.json` is the manifest: it gives the plugin its name, version, and description, and declares the apiUrl setting the installer is asked for.
- `skills/` is the skills folder: it holds `summarize/SKILL.md`, a skill that summarizes a repo or document.
- `commands/` is the commands folder: it holds `standup.md`, a slash command that builds a standup summary from `git log`.
EOF
```

### 6. Validate

```bash
jq -e '.name' /root/plugins/team-tools/.claude-plugin/plugin.json
jq -e '.userConfig.apiUrl.type == "string" and .userConfig.apiUrl.required == true and (.userConfig.apiUrl.title | length > 0)' /root/plugins/team-tools/.claude-plugin/plugin.json
head -n 1 /root/plugins/team-tools/LAYOUT.md
find /root/plugins/team-tools -type f
```

Expected:
- First command prints `"team-tools"` and exits 0.
- Second prints `true` and exits 0.
- Third prints `# PLUGIN LAYOUT`.
- `find` lists exactly the four files below.

Optionally, if the CLI is available:

```bash
claude plugin validate /root/plugins/team-tools --strict
```

# Files

```
/root/plugins/team-tools/
  .claude-plugin/plugin.json
  skills/summarize/SKILL.md
  commands/standup.md
  LAYOUT.md
```

## `/root/plugins/team-tools/.claude-plugin/plugin.json`

```json
{
  "name": "team-tools",
  "description": "Team helpers bundling a summarize skill and a standup command",
  "version": "0.1.0",
  "userConfig": {
    "apiUrl": {
      "type": "string",
      "title": "Service URL",
      "required": true
    }
  }
}
```

## `/root/plugins/team-tools/skills/summarize/SKILL.md`

```markdown
---
name: summarize
description: Summarize a repository or a document. Use when asked to summarize a repo, a codebase, a README, or a document.
---

Summarize the repository or document the user points to.

1. Read the main files first (README, top-level folders, or the document itself).
2. Write a summary of no more than 5 bullet points covering purpose, structure, and key details.
3. End with one line naming anything you could not read or were unsure about.
4. If the request narrows the scope (for example "just the docs folder"), honor it.
```

## `/root/plugins/team-tools/commands/standup.md`

```markdown
---
description: Build a standup summary of recent work from git history
---

Build a standup summary of my recent work.

1. Run `git log --since="yesterday" --author="$(git config user.name)" --oneline` to list my recent commits.
2. If that returns nothing, run `git log -5 --oneline` and use those instead.
3. Write the summary in three short sections: Yesterday, Today, Blockers.
4. Base Yesterday only on the commits found. Do not invent work.
```

## `/root/plugins/team-tools/LAYOUT.md`

```markdown
# PLUGIN LAYOUT

The team-tools plugin bundles two customizations in one directory.

- `.claude-plugin/plugin.json` is the manifest: it gives the plugin its name, version, and description, and declares the apiUrl setting the installer is asked for.
- `skills/` is the skills folder: it holds `summarize/SKILL.md`, a skill that summarizes a repo or document.
- `commands/` is the commands folder: it holds `standup.md`, a slash command that builds a standup summary from `git log`.
```