# A real MCP server workflow

## Scoping an MCP server to the job

An MCP server is a capability grant. For the filesystem server, the directory you hand it at launch is the entire world its tools can touch. Registered against `/root/records`, it can list, read, and write under `/root/records` and nothing else, no matter what the model asks for.

### Design rules

- **Mount the narrowest directory that covers the task.** A server rooted at `/root` can read the whole machine, which is rarely what you meant to grant.
- **One server per data source.** Keeps permissions legible: a `records` server and a `docs` server can be allowed independently.
- **The server process enforces the boundary**, not the model's goodwill. Asking nicely is not part of the security model.

### Data outside the project

The built-in Read tool already covers files in and around the project. A filesystem MCP server earns its keep when the data lives somewhere the session should reach deliberately: a shared records directory, an exported dataset, a mounted volume.

- **Registration** documents the grant.
- **Server listing** audits it.
- **Removing the server** revokes it cleanly.

### This hour's lab

Machine inventory records live outside your project folder (e.g. `frontend.csv`, `backend.csv` in `/root/records`). The agent reads them only through a server scoped to that directory.


## Auditing and narrowing MCP access


`claude mcp get` prints one server's stored configuration: the launch command, its arguments, and the scope it was registered in.

```bash
claude mcp get records
```

Capturing this output is the honest way to document what a session was granted. It shows the actual mount, not what you remember registering.

`claude mcp remove` deletes the registration, which is the revocation step:

```bash
claude mcp remove records
```

### Allowing less than a whole server

`--allowedTools` and permission rules in `settings.json` accept either granularity:

| Rule | Grants |
|------|--------|
| `mcp__records` | every tool the `records` server exposes |
| `mcp__records__read_text_file` | that single tool |

A report-writing run needs to read records, not write them. Granting only read tools means a confused model can't corrupt the source data, even though the server itself has write tools.

For one-off headless runs, the whole-server grant is common and fine when the mount is already narrow.

**Layer the defenses:** narrow mount first, then tool filtering where write access matters.

### Commands introduced

- `claude mcp get` and `claude mcp remove`
- Per-tool allowed-tools entries like `mcp__records__read_text_file`

