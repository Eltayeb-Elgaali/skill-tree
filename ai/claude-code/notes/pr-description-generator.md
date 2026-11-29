# PR description generator

## Describing a branch as a pull request - Generating a PR Description from Local Git Data

A pull request description is a summary of one branch's work for a reviewer in a hurry. There is no forge on this VM, so PR workflows stay in prose here. The description itself, however, is generated from pure local git data, exactly the way a CI job would produce it before posting.

## The two git questions a PR answers

A PR answers two questions: what commits does the branch add, and what do they change in total? Git has a precise spelling for each.

### 1. Which commits does the branch add?

```bash
git log --oneline main..feature/resize-cache
```

Two dots in a log range list the commits reachable from the feature branch but not from `main`: the branch's own commits.

### 2. What do those commits change in total?

```bash
git diff main...feature/resize-cache
```

Three dots in a diff compare the branches' **merge base** against the feature tip. This shows only what the branch changed, regardless of what has landed on `main` since. This is the diff a PR shows.

With two dots, `git diff` would compare the two tips directly and drag unrelated `main`-side changes into the output.

### Two dots vs. three dots in a diff

| Spelling  | Meaning in a diff                        |
|-----------|------------------------------------------|
| two dots  | everything different between the two tips |
| three dots| the branch's own changes since the merge base |

## The description structure

Reviewers and tooling both benefit from a fixed shape. The convention in this lab:

- **Title line** starting with `# PR:`
- **`## Summary`**: what and why, in a few sentences
- **`## Changes`**: the changed files by name, with one line each
- **`## Labels`**: one label from a fixed set (`feature`, `bugfix`, `refactor`, `docs`) so downstream automation can route the PR

### Who does what

The model writes the prose. The script supplies:

- the commits (from `git log main..branch`)
- the diff (from `git diff main...branch`)
- the changed-file list
- the dictated markers (title prefix, headings, label set)

This is the same split the commit bot used in hour 043.

## Commands this node introduces

- Commit ranges with two dots in `git log` (`main..feature`)
- Merge-base diffs with three dots in `git diff` (`main...feature`)