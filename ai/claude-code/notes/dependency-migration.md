# Dependency migration

## Migrating a pinned dependency - Migrating to a Major Library Version

A major version bump means intentional breakage: removed functions, renamed parameters, changed defaults. Migrate deliberately, not by trial and error.

### Release notes before code
- The changelog names every breaking change. Give it to the agent first.
- Trial and error (bump, run, fix the crash, repeat) finds breakages one stack trace at a time. The changelog lists them all at once.

### Inventory the call sites
- Before editing, have the agent grep for every use of the old API and list them.
- This inventory is the migration plan: each entry either translates mechanically or needs your decision.
- Surprises now are cheap; surprises after the edit are debugging.

### Tests define done
- App-level tests that never mention the library's API should pass on 1.x and pass identically on 2.x.
- If the suite needs edits to survive the migration, either the library changed observable behavior or the tests were coupled to the dependency's internals. Both are worth knowing before shipping.

### Vendored libraries in this lab
- The lab VM has no package index access, so both versions are vendored side by side in `libs/`, and one is pinned onto `sys.path`.
- The work is the same as a pip upgrade: repoint the version, rewrite the call sites, run the tests. Only the download is missing.

### Commands
Nothing new: grep-style exploration, agent edits, and the unittest runner (hour 040).