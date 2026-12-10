# Write and register a word-count server

# Task: Smallest real MCP server (stdio, Python stdlib only)


Build the smallest real MCP server: one tool, stdio transport, no dependencies beyond the Python standard library. Then register it so Claude Code can launch it.

**Requirements**

Write `/root/mcp/wordcount_server.py`. It must read one JSON-RPC message per line from stdin, write one JSON reply per line to stdout (flushed), and exit cleanly at end of input. It must handle:

- `initialize`: reply with a result carrying a protocol version, capabilities, and server info.
- `tools/list`: advertise exactly one tool named `word_count` that takes a string field named `text`.
- `tools/call`: for `word_count`, reply with a result whose content is a single item `{"type": "text", "text": "<count>"}`, where the text is the word count as a string. Three words in means the string `3` comes back.

Test each method with a `printf` pipe. Then register the server with Claude Code under the name `wordcount`, launched with `python3` and the file's full path. The registration must land in `/root/.claude.json`.

---

## Solution

### Design decisions

1. **Line loop over stdin.** `for line in sys.stdin` reads one message per line and ends by itself at end of input, giving a clean exit.
2. **Flush every reply.** `print(..., flush=True)` so the client never waits on a buffered reply.
3. **Echo the request id.** Every reply carries the same `id` as its request.
4. **No reply to notifications.** A message without an `id` (such as `notifications/initialized`) is a notification, so the server stays silent.
5. **Word count = `len(text.split())`.** `split()` with no argument splits on any whitespace and ignores repeats, so `"  a   b c "` counts as 3 and `""` counts as 0.
6. **Errors use standard JSON-RPC codes.** Unknown method gives `-32601`, bad tool name or arguments gives `-32602`, unparseable JSON gives `-32700`.

### Steps

1. Create the directory and the file (source below):

```bash
mkdir -p /root/mcp
# then save the source code below as /root/mcp/wordcount_server.py
```

2. Test each method:

```bash
# initialize
printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}\n' \
  | timeout 10 python3 /root/mcp/wordcount_server.py

# tools/list
printf '{"jsonrpc":"2.0","id":2,"method":"tools/list"}\n' \
  | timeout 10 python3 /root/mcp/wordcount_server.py

# tools/call (three words, expect "3")
printf '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"word_count","arguments":{"text":"one two three"}}}\n' \
  | timeout 10 python3 /root/mcp/wordcount_server.py
```

Expected replies:

```json
{"jsonrpc": "2.0", "id": 1, "result": {"protocolVersion": "2025-06-18", "capabilities": {"tools": {}}, "serverInfo": {"name": "wordcount", "version": "1.0.0"}}}
{"jsonrpc": "2.0", "id": 2, "result": {"tools": [{"name": "word_count", "description": "Count words in a text string", "inputSchema": {"type": "object", "properties": {"text": {"type": "string"}}, "required": ["text"]}}]}}
{"jsonrpc": "2.0", "id": 3, "result": {"content": [{"type": "text", "text": "3"}]}}
```

3. Register with Claude Code:

```bash
claude mcp add wordcount -- python3 /root/mcp/wordcount_server.py
```

4. Verify the registration (do not rely on memory):

```bash
claude mcp get wordcount
grep -n wordcount /root/.claude.json
```

`claude mcp get` should show the command `python3` with the argument `/root/mcp/wordcount_server.py`, and the `grep` should find the entry in the config file.

> Note: a session that started before the registration may not list the tool yet. The server file and the registration are what count here.

---

## Source files

### `/root/mcp/wordcount_server.py`

```python
#!/usr/bin/env python3
"""Minimal MCP server over stdio: one tool, word_count. Standard library only."""
import json
import sys

PROTOCOL_VERSION = "2025-06-18"

TOOL = {
    "name": "word_count",
    "description": "Count words in a text string",
    "inputSchema": {
        "type": "object",
        "properties": {"text": {"type": "string"}},
        "required": ["text"],
    },
}


def handle(method, params):
    """Return (result, error). Exactly one of them is not None."""
    if method == "initialize":
        return {
            "protocolVersion": PROTOCOL_VERSION,
            "capabilities": {"tools": {}},
            "serverInfo": {"name": "wordcount", "version": "1.0.0"},
        }, None

    if method == "tools/list":
        return {"tools": [TOOL]}, None

    if method == "tools/call":
        if params.get("name") != "word_count":
            return None, {"code": -32602, "message": "Unknown tool"}
        text = (params.get("arguments") or {}).get("text")
        if not isinstance(text, str):
            return None, {"code": -32602, "message": "'text' must be a string"}
        count = len(text.split())
        return {"content": [{"type": "text", "text": str(count)}]}, None

    return None, {"code": -32601, "message": "Method not found: %s" % method}


def send(obj):
    print(json.dumps(obj), flush=True)


def main():
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        try:
            req = json.loads(line)
        except json.JSONDecodeError:
            send({"jsonrpc": "2.0", "id": None,
                  "error": {"code": -32700, "message": "Parse error"}})
            continue

        # Notifications have no id and must not get a reply.
        if not isinstance(req, dict) or "id" not in req:
            continue

        result, error = handle(req.get("method"), req.get("params") or {})
        reply = {"jsonrpc": "2.0", "id": req["id"]}
        if error is not None:
            reply["error"] = error
        else:
            reply["result"] = result
        send(reply)


if __name__ == "__main__":
    main()
```

### Registration (stored in `/root/.claude.json`)

```bash
claude mcp add wordcount -- python3 /root/mcp/wordcount_server.py
```

```bash
MCP tools surface with the mcp__<server>__<tool> naming, so the server name from the registration and the tool name from tools/list combine into mcp__wordcount__word_count. That prefix is also what permission rules match against when you allow or deny MCP tools.
```