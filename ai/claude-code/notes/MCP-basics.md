# MCP basics

## What MCP is

MCP is an open standard for plugging external capabilities into an agent. An **MCP server** is a small program that exposes tools (and sometimes resources) over a simple protocol. **Claude Code** is the client: it starts the server, discovers what it offers, and lets the model call it.

Built-in tools (Read, Edit, Bash, etc.) cover the local filesystem and shell. MCP reaches everything else: databases, issue trackers, browsers, internal APIs.

### How servers run

- Common transport is **stdio**: Claude Code launches the server as a child process and they talk JSON over stdin/stdout.
- Many servers are npm packages, so the launch command is `npx`, which downloads the package on first use and runs it.

### The server used this hour

The reference filesystem server: `@modelcontextprotocol/server-filesystem`.

- You give it a directory at launch.
- It exposes tools to list, read, and write files under that directory only.
- The root you give it is a hard boundary.

### Tool naming

Every MCP tool appears under a namespaced name:

```text
mcp__<server name>__<tool name>
```

Example: a server registered as `docs` offering `read_file` becomes `mcp__docs__read_file`.

The prefix separates server tools from built-ins, and it is the name you use in permission rules and allow lists.

## Registering servers with claude mcp


The `claude mcp` subcommand group manages servers. Registration takes a name, then `--`, then the launch command:

```bash
claude mcp add notes -- npx -y @modelcontextprotocol/server-filesystem /root/notes
```

Everything after `--` is the launch command, exactly as typed in a shell. `-y` stops `npx` from prompting before it downloads the package.

### Inspect and clean up

```bash
claude mcp list
claude mcp get notes
claude mcp remove notes
```

- `list`: shows every configured server and health-checks each by actually starting it.
- `get`: prints one server's stored configuration.
- `remove`: deletes the registration.

### Scopes

Where the registration is stored decides who sees it:

| Scope | Flag | Stored in | Visible to |
|-------|------|-----------|------------|
| local | (default) | `~/.claude.json` | you, in this project |
| project | `--scope project` | `.mcp.json` in the repo | anyone who clones |
| user | `--scope user` | `~/.claude.json` | you, in every project |

The default local scope records the server against the current directory, so run the command from inside the project that should own it.

### Headless runs

Interactive sessions ask before the first use of an MCP tool. Headless runs can't answer, so allow the tools on the command line. The server namespace alone covers every tool the server exposes:

```bash
claude -p "your prompt" --allowedTools "mcp__notes"
```

### Commands introduced

- `claude mcp add` (with the `--` separator), `list`, `get`, `remove`
- `--allowedTools` flag for headless MCP access