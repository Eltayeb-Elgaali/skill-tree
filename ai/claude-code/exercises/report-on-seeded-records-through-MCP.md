# Report on seeded records through MCP

## Task

Machine inventory records are seeded at `/root/records` (two CSV files). Work from a separate project folder and reach them only through MCP.

### Steps

* Create the project folder `/root/reports`.
* From inside `/root/reports`, register the filesystem server (npx package `@modelcontextprotocol/server-filesystem`) under the name `records`, rooted at `/root/records`.
* Save the output of the command that prints the `records` server's stored configuration to `/root/reports/server-config.txt`.
* From inside `/root/reports`, run a headless task allowed to use the `records` server tools. Have it read every file in the records directory and save the reply to `/root/reports/inventory-summary.md`. The reply must begin with the exact line:

```text
# INVENTORY SUMMARY
```

and must list every hostname found in the records (`web-01`, `web-02`, `web-03`, and `db-01`).

## Solution

```bash
# 1. Create the project folder
mkdir -p /root/reports

# 2. Register the filesystem server (local scope is per-directory, so run from /root/reports)
cd /root/reports
claude mcp add records -- npx -y @modelcontextprotocol/server-filesystem /root/records

# 3. Save the stored server configuration
claude mcp get records > /root/reports/server-config.txt

# 4. Headless run, allowed to use only the records server's tools
claude -p "Using only the records MCP server tools, list and read every file in the records directory. Reply with markdown whose very first line is exactly '# INVENTORY SUMMARY', followed by a summary of the records that lists every hostname found (web-01, web-02, web-03, db-01). Output only the markdown." \
  --allowedTools "mcp__records" \
  > /root/reports/inventory-summary.md
```

### Notes

* `claude mcp add` stores the server in the local scope of the current directory, which is why it is run from `/root/reports`.
* `claude mcp get records` prints the stored configuration (scope, type, command, args).
* `--allowedTools "mcp__records"` permits all tools from the `records` server (`mcp__records__*` also works).

### Verify

```bash
head -n1 /root/reports/inventory-summary.md   # -> # INVENTORY SUMMARY
grep -E "web-01|web-02|web-03|db-01" /root/reports/inventory-summary.md
cat /root/reports/server-config.txt
```