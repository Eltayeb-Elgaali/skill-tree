# MCP beyond stdio


## MCP transports beyond stdio

### Stdio vs remote

* **stdio**: a local process Claude Code launches and talks to over pipes. Right for tools on your machine; wrong for a server hosted once for a whole company (use remote transports).

| Type | Transport | Configured with |
|---|---|---|
| `stdio` | local process over pipes | `command` + `args` + `env` |
| `http` / `streamable-http` | HTTP to hosted endpoint | `url` + `headers` |
| `sse` | legacy Server-Sent Events | `url` + `headers` |
| `ws` | persistent WebSocket | raw JSON only, no OAuth |

### Adding remote servers

```bash
# HTTP with auth header
claude mcp add --transport http docs https://mcp.internal.example/mcp --header "Authorization: Bearer $DOCS_TOKEN"

# WebSocket (JSON only)
claude mcp add-json events '{"type":"ws","url":"wss://events.internal.example/mcp"}'
```

### Configuration file

```json
{
  "mcpServers": {
    "notes": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/srv/notes"],
      "env": {}
    },
    "docs": {
      "type": "http",
      "url": "https://mcp.internal.example/mcp",
      "headers": {"Authorization": "Bearer ${DOCS_TOKEN}"}
    }
  }
}
```

* Env vars expand as `${VAR}` or `${VAR:-default}`, so the file can be committed without secrets.
* `headersHelper`: a command that prints a computed header.
* `timeout`: overrides the tool-call time limit.
* `alwaysLoad`: loads tool schemas at startup instead of deferring them.

### Connection state and recovery

* States: connected, needs authentication, failed, cached, pending approval, rejected, disabled, not configured. See them with `claude mcp list` or `/mcp`.
* Remote tool lists are cached across sessions; connection happens on first use. `MCP_DISCOVERY_CACHE=0` disables the cache (useful when developing a server).
* Dropped servers reconnect automatically with backoff; list-changed notifications refresh tools mid-session.

### Limits of the lab VM

* No OAuth provider or public endpoint, so no real OAuth handshake is completed.
* Auth commands: `claude mcp login <name>` (`--no-browser`, `--callback-port`, `--client-id`) and `claude mcp logout <name>`.

### Commands introduced

* `--transport` and `--header` flags on `claude mcp add`
* `claude mcp add-json`
* `claude mcp login` / `claude mcp logout`

## Scope precedence, resources, prompts, and output limits


### Scope precedence

The same server name can exist in several places. **Local beats project beats user.**

| Scope | Written to | Who gets it | Rank |
|---|---|---|---|
| `local` | `~/.claude.json`, keyed by project path | only you, only in this project | wins |
| `project` | `.mcp.json` in the repo | anyone who clones the repo | middle |
| `user` | `~/.claude.json` | only you, in every project | loses |

* Personal overrides can shadow the team's definition without editing a reviewed file.
* Reserved names (cannot be used): `workspace`, `claude-in-chrome`, `computer-use`, `Claude Preview`, `Claude Browser`.
* Project servers from `.mcp.json` require approval on the first session in a fresh clone. `claude mcp reset-project-choices` clears the answers so the prompt returns.

### Beyond tools

* **Resources**: addressable content, referenced as `@server:resource` and fetched by `ReadMcpResourceTool`. Better than one tool returning a wall of text.
* **Prompts**: server-supplied templates, surfaced as slash commands that take arguments.

### Large catalogues

* Large tool sets are deferred and loaded via tool search, so a registered server may not appear until needed. `alwaysLoad` opts a server out of deferral.
* Tool results warn above ~10k tokens and are capped near 25k by default. `MAX_MCP_OUTPUT_TOKENS` changes the cap.
* If a server keeps hitting the cap, fix it server-side: paginate, filter, or expose data as a resource.

### Two more surfaces

* `claude mcp serve` makes Claude Code itself a stdio MCP server.
* On managed fleets, `managed-mcp.json` can define the only allowed servers, with `allowedMcpServers` and `deniedMcpServers` policies (**deny wins**).

### Commands introduced

* Scope flag values `local`, `project`, `user` on `claude mcp add`
* `claude mcp reset-project-choices`
* `MAX_MCP_OUTPUT_TOKENS` environment variable