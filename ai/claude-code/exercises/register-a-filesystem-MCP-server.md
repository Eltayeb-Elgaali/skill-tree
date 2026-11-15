# Task: Register a Filesystem MCP Server

Give the agent MCP access to a docs folder and prove the round trip works.

## Set up

- Create `/root/mcp-lab/docs/onboarding.md` with this exact first line:

```text
Welcome to the docs lab.
```

- From inside `/root/mcp-lab`, register the filesystem server (the npm package `@modelcontextprotocol/server-filesystem`, launched via `npx` with its auto-yes flag) under the server name `docs`, rooted at `/root/mcp-lab/docs`.

## Prove it

- Save the output of the command that lists configured MCP servers to `/root/mcp-lab/servers.txt`.
- From inside `/root/mcp-lab`, run a headless task that allows the `docs` server tools and asks the agent to read `onboarding.md` through MCP and reply with its first line, beginning the reply with the exact line `MCP RESULT`. Save the reply to `/root/mcp-lab/mcp-result.txt`.

---

# Solution

## 1. Create the docs folder and file

```bash
mkdir -p /root/mcp-lab/docs
echo "Welcome to the docs lab." > /root/mcp-lab/docs/onboarding.md
```

## 2. Register the server (from inside the project)

```bash
cd /root/mcp-lab
claude mcp add docs -- npx -y @modelcontextprotocol/server-filesystem /root/mcp-lab/docs
```

Default local scope ties the registration to the current directory, so the `cd` matters.

## 3. Save the server list

```bash
claude