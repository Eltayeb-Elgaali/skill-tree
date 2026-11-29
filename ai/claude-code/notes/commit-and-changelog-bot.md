# Commit and changelog bot

## Commit messages and changelogs from diffs - Commit Bot: Let the Model Write Only the Words

### The big idea
Writing a commit message is boring, and people rush it. But the computer already has everything it needs: the diff lists every change. So split the job:

- **A script** does the git steps. It always does them the same way.
- **The AI** writes only the sentence a human will read.

Why split? Scripts are predictable. AI writing is flexible but can be messy. Use each for what it is good at.

### The flow
1. You stage your changes.
2. The script grabs the staged diff.
3. The AI writes the commit message.
4. The script adds a line to the changelog.
5. The script commits using the message file.

### Three git commands you need

**`git diff --cached`**
Shows the changes you staged, exactly as they will be committed. Think of it as a preview. Add `--name-only` to see just the file names. Give the AI this and nothing else.

**`git commit -F message.txt`**
Commits using a message stored in a file. Why a file? If you pass the AI's text on the command line, quotes or special characters in it can break the command. Reading from a file avoids that.

**`git status --porcelain`**
Prints one line per changed file, and prints nothing if everything is clean. This makes it easy for a script to ask "is there anything to commit?" by checking whether the output is empty.

### Give the AI rules
If the AI can write anything, you can't check its work. Add two simple rules:

1. **Start the subject line with a prefix:** `feat:`, `fix:`, `chore:`, `refactor:`, or `docs:`.
2. **Mention every changed file in the body.**

A script can check both with `grep`. That is what "gradeable" means: a machine can pass or fail it.

### The changelog entry
A changelog keeps a section called `## Unreleased` for work not yet released. The bot adds one bullet there each run.

The AI is not needed for this. The list of changed files from the staged diff already is the entry. Keep the AI for the commit message, the one sentence people will actually read.

### New commands in this topic
- `git diff --cached` (with `--name-only`)
- `git commit -F`
- `git status --porcelain`