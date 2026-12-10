# Build a marketplace of one

# Task

Build a complete local marketplace under `/root/market`: a catalog listing exactly one plugin by relative path, plus the plugin itself. Nothing is installed; the files and their formats are graded.

- `/root/market/.claude-plugin/marketplace.json`: the catalog.
  - `name` exactly `team-market`.
  - `owner` object with a non-empty `name`.
  - `plugins` array whose first entry is named `notes-helper` with `source` exactly `./plugins/notes-helper`.
- `/root/market/plugins/notes-helper/.claude-plugin/plugin.json`: the plugin manifest, with `name` exactly `notes-helper` and a non-empty `version`.
- `/root/market/plugins/notes-helper/commands/notes.md`: one slash command with a `description` field in its frontmatter. The prompt content is up to me.

Check that the JSON parses before submitting.

# Solution

The task is fully specified, so no starting files are needed. The marketplace is a folder whose root holds `.claude-plugin/marketplace.json`. The relative `source` `./plugins/notes-helper` resolves from the marketplace root, so the plugin folder must sit at exactly `/root/market/plugins/notes-helper`, with its own manifest at `.claude-plugin/plugin.json`. The command file `notes.md` becomes `/notes`.

I haven't run these commands here, so check the output of step 5.

## Steps to execute

### 1. Create the folders

```bash
mkdir -p /root/market/.claude-plugin \
         /root/market/plugins/notes-helper/.claude-plugin \
         /root/market/plugins/notes-helper/commands
```

### 2. Write the catalog

```bash
cat > /root/market/.claude-plugin/marketplace.json << 'EOF'
{
  "name": "team-market",
  "owner": { "name": "Platform Team" },
  "plugins": [
    {
      "name": "notes-helper",
      "source": "./plugins/notes-helper",
      "description": "Turns rough notes into a clean, structured summary"
    }
  ]
}
EOF
```

### 3. Write the plugin manifest

```bash
cat > /root/market/plugins/notes-helper/.claude-plugin/plugin.json << 'EOF'
{
  "name": "notes-helper",
  "description": "Helpers for cleaning up rough notes",
  "version": "0.1.0"
}
EOF
```

### 4. Write the command

```bash
cat > /root/market/plugins/notes-helper/commands/notes.md << 'EOF'
---
description: Turn rough notes into a clean, structured summary
---

Turn the notes below into a clean summary.

1. Group related points under short headings.
2. List any decisions made, then any action items with an owner if one is named.
3. Keep each point to one sentence and do not invent details that are not in the notes.

Notes:
$ARGUMENTS
EOF
```

### 5. Validate

```bash
jq -e . /root/market/.claude-plugin/marketplace.json > /dev/null && echo "catalog parses"
jq -e '.name == "team-market" and (.owner.name | length > 0) and .plugins[0].name == "notes-helper" and .plugins[0].source == "./plugins/notes-helper"' /root/market/.claude-plugin/marketplace.json
jq -e '.name == "notes-helper" and (.version | length > 0)' /root/market/plugins/notes-helper/.claude-plugin/plugin.json
head -n 3 /root/market/plugins/notes-helper/commands/notes.md
find /root/market -type f
```

Expected:
- `catalog parses`
- `true` for each of the next two `jq` checks
- The command file starts with `---`, then the `description:` line, then `---`
- `find` lists exactly the three files below

Also confirm the relative source really resolves:

```bash
ls /root/market/plugins/notes-helper/.claude-plugin/plugin.json
```

# Source files

```
/root/market/
  .claude-plugin/marketplace.json
  plugins/
    notes-helper/
      .claude-plugin/plugin.json
      commands/notes.md
```

## `/root/market/.claude-plugin/marketplace.json`

```json
{
  "name": "team-market",
  "owner": { "name": "Platform Team" },
  "plugins": [
    {
      "name": "notes-helper",
      "source": "./plugins/notes-helper",
      "description": "Turns rough notes into a clean, structured summary"
    }
  ]
}
```

## `/root/market/plugins/notes-helper/.claude-plugin/plugin.json`

```json
{
  "name": "notes-helper",
  "description": "Helpers for cleaning up rough notes",
  "version": "0.1.0"
}
```

## `/root/market/plugins/notes-helper/commands/notes.md`

```markdown
---
description: Turn rough notes into a clean, structured summary
---

Turn the notes below into a clean summary.

1. Group related points under short headings.
2. List any decisions made, then any action items with an owner if one is named.
3. Keep each point to one sentence and do not invent details that are not in the notes.

Notes:
$ARGUMENTS
```




A digest is a fingerprint, not a key. Pinning it in the catalog means the installer hashes whatever it downloaded and refuses to proceed on any mismatch, so the bytes being installed are provably the bytes that were audited when the digest was recorded. It does nothing for transport (HTTPS is still required) and it is the opposite of auto-update, since a replaced 