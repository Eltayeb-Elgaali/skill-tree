# Docs from code


## Documentation generated from source - Keeping AI-Generated Docs Honest

Most internal code is undocumented, and docs are a task agents take on eagerly. The risk: a model will document code it hasn't read, and the result looks just like the real thing. This four-step workflow keeps generated docs accurate.

1. Read the source
2. Generate with a skeleton
3. Fact-check named claims
4. Ship next to the code

### 1. Read first, generate second

Make the agent read the source before it writes. In the prompt, name the files to read, then ask for the document. Docs written from just a folder name or a half-remembered API are where phantom functions come from.

### 2. Dictate the skeleton

Specify the README's shape up front (as in the onboarding doc in hour 039):

- the exact title line
- the section headings
- the API entries it must contain

Function names make good markers because they are deterministic: the source defines exactly which names a complete API section must mention.

### 3. Fact-check the named claims

Every concrete claim can be verified with a grep:

- A documented function either exists in the source or it doesn't.
- A stated storage path either appears in the code or it doesn't.

Spot-check each named fact before shipping. The lab's checks do this mechanically, including one fact (where data is persisted) that the doc can only get right by reading the code.

### 4. Keep docs where the code lives

A README in the repo gets regenerated when the code changes and is reviewed in the same diff. Docs stored elsewhere drift, and generated docs drift fastest: regeneration is so cheap that nobody remembers which version was checked.

### Commands this node introduces

None. The lab reuses `claude -p` with output redirection and the read-only exploration tools.