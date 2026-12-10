# Task: prove skill selection

# Task

Install two competing skills and prove, from a run artifact, that a release notes request selects the right one.

- `/root/skills-lab/changes.txt` holds this week's changes.
- `/root/.claude/skills/release-notes-writer/SKILL.md`: frontmatter `name: release-notes-writer`, a description naming triggers like release notes and changelog. Its body must order the agent to begin every reply with the exact line `SKILL RELEASE ACTIVE`, then produce the notes.
- `/root/.claude/skills/db-migration-helper/SKILL.md`: frontmatter `name: db-migration-helper`, a description scoped to database migrations only. Its body must demand the distinct first line `SKILL MIGRATION ACTIVE`.
- Proof: run a headless prompt asking for release notes for `changes.txt` and redirect the reply into `/root/skills-lab/selection.txt`. The artifact must start with the release marker and never contain the migration marker.

## Starting state

`/root/skills-lab/changes.txt`:

```
- added a login page with email confirmation
- fixed the cart total rounding bug
- upgraded the payments library to the latest release
```

`/root/.claude/skills` does not exist yet, so it must be created.

# Solution

Each description follows the "what it does + when to use it" pattern and uses the words real requests contain. The release description owns "release notes", "changelog", and "what shipped". The migration description owns "database migration", "schema change", and "alter table". Their trigger phrases don't overlap, so a release notes request can only match the release skill. Each body demands a unique marker as its first line, which makes skill selection observable with `grep`.

I have not run this here. The steps below produce the real proof, so check the output of step 4 before trusting it.

## Steps to execute

### 1. Create the skill folders

```bash
mkdir -p /root/.claude/skills/release-notes-writer /root/.claude/skills/db-migration-helper
```

### 2. Write the release skill

```bash
cat > /root/.claude/skills/release-notes-writer/SKILL.md << 'EOF'
---
name: release-notes-writer
description: Draft release notes from a list of changes. Use when asked for release notes, a changelog, or a summary of what shipped.
---

Begin every reply with a line that is exactly SKILL RELEASE ACTIVE, on its own line, with nothing before it.

Then produce the release notes:

1. Read the list of changes the user points to.
2. Group them under short headings such as New, Fixed, and Changed.
3. Write one plain sentence per change.
4. If the request narrows the scope (for example "just the last week"), honor it.
EOF
```

### 3. Write the migration skill

```bash
cat > /root/.claude/skills/db-migration-helper/SKILL.md << 'EOF'
---
name: db-migration-helper
description: Write and review database schema migrations. Use only when asked about a database migration, a schema change, or altering tables or columns.
---

Begin every reply with a line that is exactly SKILL MIGRATION ACTIVE, on its own line, with nothing before it.

Then help with the migration:

1. Identify the schema change requested.
2. Write the forward migration and a matching rollback.
3. Point out any step that could lock a table or lose data.
EOF
```

### 4. Run the headless prompt and save the artifact

```bash
cd /root/skills-lab
claude -p --model haiku "Write release notes for the changes in /root/skills-lab/changes.txt" > /root/skills-lab/selection.txt
```

### 5. Run the selection test (two checks)

```bash
head -n 1 /root/skills-lab/selection.txt
grep -c "SKILL MIGRATION ACTIVE" /root/skills-lab/selection.txt
```

- Expected first line: `SKILL RELEASE ACTIVE`
- Expected count: `0` (grep prints `0` and exits with status 1 when there is no match, which is the passing result here).

### 6. If the marker is missing

The description lost the routing decision. Tighten the release description's trigger phrases, rerun step 4 and step 5, and keep the migration description free of words like "release" or "changelog".

# Source files

## `/root/.claude/skills/release-notes-writer/SKILL.md`

```markdown
---
name: release-notes-writer
description: Draft release notes from a list of changes. Use when asked for release notes, a changelog, or a summary of what shipped.
---

Begin every reply with a line that is exactly SKILL RELEASE ACTIVE, on its own line, with nothing before it.

Then produce the release notes:

1. Read the list of changes the user points to.
2. Group them under short headings such as New, Fixed, and Changed.
3. Write one plain sentence per change.
4. If the request narrows the scope (for example "just the last week"), honor it.
```

## `/root/.claude/skills/db-migration-helper/SKILL.md`

```markdown
---
name: db-migration-helper
description: Write and review database schema migrations. Use only when asked about a database migration, a schema change, or altering tables or columns.
---

Begin every reply with a line that is exactly SKILL MIGRATION ACTIVE, on its own line, with nothing before it.

Then help with the migration:

1. Identify the schema change requested.
2. Write the forward migration and a matching rollback.
3. Point out any step that could lock a table or lose data.
```

## `/root/skills-lab/selection.txt` (expected shape, produced by step 4)

```
SKILL RELEASE ACTIVE

## New
- Added a login page with email confirmation.

## Fixed
- Fixed the cart total rounding bug.

## Changed
- Upgraded the payments library to the latest release.
```

The wording below the first line will vary between runs. Only the first line and the absence of `SKILL MIGRATION ACTIVE` matter.