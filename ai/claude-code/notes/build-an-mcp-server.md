# Build an MCP server


## MCP server anatomy

### The big idea

An MCP server is just a small program that reads one line of JSON from its input, does something, and prints one line of JSON back. That's it. There is no web server, no special framework. If your language can read a line of text and print JSON, you can write an MCP server. The rest of this text shows the three kinds of messages a server must understand, a tiny Python example, and how to plug it into Claude Code.

**Technical terms, defined once:**
- **MCP (Model Context Protocol):** a standard way for an AI client (like Claude Code) to talk to helper programs that offer it tools.
- **stdio:** "standard input/output", the plain text channels every program has. A program reads from *stdin* and writes to *stdout*.
- **JSON-RPC:** a simple format for asking another program to do something. You send a JSON object saying which method you want, and get a JSON object back.
- **Client / server:** the client asks; the server answers. Here, Claude Code is the client and your program is the server.

---

### What a stdio server is

> "You have consumed MCP servers; now look at what one is."

Until now you have only *used* servers that other people built. Now you will look inside one to see how it works.

> "A stdio MCP server is a process that reads JSON-RPC messages from stdin, one JSON object per line, and writes replies to stdout."

It is an ordinary running program. Each request arrives as one line of text containing one JSON object. The program writes its answer as one line to its output. One line in, one line out.

> "No network, no framework required. Any language that can read a line and print JSON can be an MCP server."

The client and server talk through the program's input and output, not over the internet, so you don't need web libraries. Python, Bash, Go, Rust: anything that can read a line and print JSON works.

---

### The three methods that matter

| Method | Client asks | Server answers |
|---|---|---|
| `initialize` | who are you | protocol version, capabilities, server info |
| `tools/list` | what can you do | the tool catalog with input schemas |
| `tools/call` | do this | the tool's result as content items |

In plain words, a conversation goes in three steps:

1. **`initialize`** is the handshake: "Hi, who are you?" The server replies with the protocol version it speaks, what features it supports (its *capabilities*), and its name and version.
2. **`tools/list`** is the menu: "What can you do?" The server replies with a list of tools. Each tool has a name, a description, and an *input schema* (a description of what inputs it expects).
3. **`tools/call`** is the order: "Do this one." The server runs the tool and returns the result.

> "A tools/list exchange looks like this on the wire:"

"On the wire" means: the exact text that travels between client and server. Here is the request:

```json
{"jsonrpc": "2.0", "id": 2, "method": "tools/list"}
```

Reading it: `jsonrpc` is the format version, `id` is a number to match the reply to this request, and `method` is what is being asked.

And the reply:

```json
{"jsonrpc": "2.0", "id": 2, "result": {"tools": [{"name": "word_count",
 "description": "Count words in a text string",
 "inputSchema": {"type": "object", "properties": {"text": {"type": "string"}},
 "required": ["text"]}}]}}
```

Reading it: the server has one tool, `word_count`. Its input is an object that must contain a `text` field, and that field is a string. The `required` list says `text` can't be left out.

> "A tools/call result wraps its payload in content items, each a dict like {"type": "text", "text": "3"}."

A tool's answer is not a bare value. It is a list of small labeled pieces called *content items*. A *dict* (dictionary) is just a set of key/value pairs. For example, if `word_count` counted 3 words, the answer is a text item holding `"3"`.

> "The reply's id always echoes the request's id."

*Echoes* means "repeats exactly". If the request had `"id": 2`, the reply must also have `"id": 2`. That is how the client knows which answer belongs to which question.

---

### The loop in Python

> "The skeleton is a line loop; each branch builds a result dict:"

A *skeleton* is the basic shape of the program. It repeats one loop: read a line, work out which method was asked, build a result, print it.

```python
import json, sys

for line in sys.stdin:
    req = json.loads(line)
    if req.get("method") == "initialize":
        result = {"protocolVersion": "2025-06-18", "capabilities": {"tools": {}},
                  "serverInfo": {"name": "wordcount", "version": "1.0.0"}}
    # ... handle tools/list and tools/call the same way ...
    print(json.dumps({"jsonrpc": "2.0", "id": req.get("id"), "result": result}), flush=True)
```

Step by step:
- `for line in sys.stdin` reads incoming lines one at a time.
- `json.loads(line)` turns the text into a Python dictionary.
- The `if` checks the `method`. For `initialize`, it builds the handshake answer. The comment shows that `tools/list` and `tools/call` would get their own branches.
- The last line wraps the result in the JSON-RPC envelope, copies the request's `id`, and prints it.

> "The flush=True matters: the client waits on your stdout, and a buffered reply is a hung handshake."

Programs often hold printed text in a *buffer* (a temporary holding area) and send it later in batches. Your reply could sit in that buffer while the client waits for it, and both sides are stuck. This is a *hang*. `flush=True` forces the text out immediately.

> "Reading stdin as a loop also gives clean exit at end of input, which makes the server testable with an ordinary pipe:"

When the input ends, the `for` loop simply finishes and the program exits, with no special shutdown code. That means you can test it by feeding it text through a *pipe* (the `|` symbol, which sends one command's output into another's input):

```bash
printf '{"jsonrpc":"2.0","id":2,"method":"tools/list"}\n' | timeout 10 python3 server.py
```

Reading it: `printf` prints one request line. The pipe hands it to your server. `timeout 10` kills the server after 10 seconds if something goes wrong, so your terminal never gets stuck.

---

### Registering with Claude Code

```bash
claude mcp add wordcount -- python3 /root/mcp/wordcount_server.py
```

> "Everything after -- is the launch command."

`wordcount` is the name you choose. The `--` marks the end of the options for `claude`. Everything after it is the exact command Claude Code will run to start your server.

> "The registration lands in the config at /root/.claude.json, and in a session the tool surfaces under the mcp__wordcount__word_count naming you met in the MCP basics hour."

Your registration is saved in a config file. Inside a Claude Code session, the tool's name is built as `mcp__<server name>__<tool name>`, so here `mcp__wordcount__word_count`.

> "Whether a given session lists it depends on when the session started, so verify registrations with claude mcp get and the config file, not by memory."

A session that was already running before you registered the server may not see it. So don't assume: check with `claude mcp get` and by looking at the config file.

---

### Takeaways

- An MCP stdio server is a plain program: one JSON line in, one JSON line out.
- It must handle three methods: `initialize` (handshake), `tools/list` (menu), `tools/call` (run a tool).
- Every reply must repeat the request's `id`.
- Always flush your output, or the client will hang waiting.
- You can test a server with just `printf`, a pipe, and `timeout`, with no client needed.
- Register it with `claude mcp add`, and verify with `claude mcp get` and the config file, since a running session may not show it yet.

### Commands introduced

| Command | What it does |
|---|---|
| `claude mcp add <name> -- <launch command>` | Registers a server so Claude Code can start it |
| `claude mcp get <name>` | Shows the registration of one server |
| `printf '<json>\n' \| timeout 10 python3 server.py` | Tests a stdio server with a single request, no client needed |

