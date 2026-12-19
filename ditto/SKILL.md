---
name: ditto
description: Save, search, fetch, traverse, and organize Spaces in the user's Ditto memory graph (https://heyditto.ai). Use whenever the user references "remember", "recall", "what did I", "from my notes", asks to create or work in a Ditto Space, or asks about past conversations and saved knowledge.
version: 1.1.0
author: ditto-assistant
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Memory, Knowledge, Search, MCP, Personal]
    category: productivity
    homepage: https://heyditto.ai
prerequisites:
  commands: [heyditto]
required_environment_variables:
  - name: DITTO_API_KEY
    prompt: Ditto API key (optional; agents can run `heyditto init --agent --json`)
    help: Agents can self-provision with `heyditto init --agent --json` without email, OTP, or a dashboard. Humans can still paste a key from https://app.heyditto.ai/connect/hermes.
    required_for: all skill functionality
---

# Ditto

Use the `heyditto` CLI to save, search, fetch, update, publish, traverse, and organize Spaces in the user's long-term memory graph at [heyditto.ai](https://heyditto.ai). Memories are conversation **pairs** identified by a private `pair_id`; public DittoHub shares use a `share_id`. **Spaces** are isolated memory workspaces (standalone or nested sub-spaces) addressed by their `alias` (or `main` for your personal Space). **Subjects** are graph nodes for topics, identified by `subject_id`.

> Always invoke **`heyditto`** (from `@heyditto/cli`). On macOS, `/usr/bin/ditto` is Apple's separate file-copy utility.

## When to Use

Reach for Ditto memory whenever the user:

- Says "remember…", "save this", "note that…", "for later".
- Says "what did I…", "recall…", "have I told you about…", "from my notes".
- Asks to create, list, or work inside a dedicated Ditto **Space** (e.g. per project, client, or case).
- Asks a question best answered from their prior context, not general knowledge.
- References a topic, person, project, or thread that isn't in this conversation but might be in their memory.

## Prerequisites

The `heyditto` CLI ([`@heyditto/cli`](https://www.npmjs.com/package/@heyditto/cli)) must be on PATH at version **3.64.0 or newer** (for `heyditto spaces create`, `--space <alias>` across memory commands, and current MCP tool names). Hermes installs Node.js as part of its install, so:

```bash
npm install -g @heyditto/cli@latest
heyditto --version    # should print 3.64.0 or newer
```

If `DITTO_API_KEY` is configured, Hermes passes it through to all `terminal` and `execute_code` calls automatically. If no key is configured, run `heyditto init --agent --agent-caller hermes --json` once; it creates a free claimable agent account, stores the key the CLI will use thereafter, and returns a short `claimURL` with a query-string claim token to share with the user. Set `--agent-caller` to the agent's name (or a name the user has chosen) — it is set once at init, labels every saved memory as an external agent thread in the owner's graph, and can't yet be renamed afterward.

## Procedure

Always call the CLI with `--output json` so output is structured and easy to summarize back to the user.

```bash
heyditto status --output json    # confirm key + endpoint + tools resolve
```

### Recall — "what did I say about X"

Search for previews, then fetch full text for the top hit(s).

```bash
heyditto search "X" --output json
heyditto fetch <pairId from step 1> --output json
```

Summarize the fetched memory text for the user.

### Opinion / preference — "what do I think about X"

Hit the subject graph first, then drill into matching memories.

```bash
heyditto subjects "X" --top-k 5 --output json
heyditto memories <subjectId> --output json
heyditto fetch <pairId> --output json   # optional, for full text
```

### Save — "remember this" / spotted durable fact

```bash
heyditto save "<the durable fact, 1–3 sentences>" \
  --source hermes \
  --source-context "<optional: project, file, channel>" \
  --output json
```

Confirm to the user: "Saved."

### Update — correct a saved memory

Use an outline fetch first when doing a targeted patch, then pass block edits
with the current revision from the prior `save` or `update` response. Use
full-content replacement when the current revision is unknown or the user asks
to rewrite the whole memory.

```bash
heyditto fetch <pairId> --memory-format outline --output json
heyditto update <pairId> \
  --edits-json '[{"op":"replace_text","blockId":"2","find":"old","replace":"new","expectedCount":1}]' \
  --base-revision <revision from save/update> \
  --output json
```

### Publish / unpublish

Only publish after an explicit user request.

```bash
heyditto publish <pairId> --title "<optional title>" --privacy-mode scan_and_block --output json
heyditto unpublish --share-id <shareId> --output json
```

### Spaces — create, list, and scope memories to a Space

Create a dedicated Ditto Space (or a nested sub-space under an existing parent Space) whenever the user wants isolated memory for a project, client, or case:

```bash
heyditto spaces create "Project Atlas" --description "Isolated project memory" --output json
heyditto spaces create "Case 42" --parent firm/cases --output json
heyditto spaces available --output json    # list readable Spaces and their aliases
```

`heyditto spaces create` returns the new Space's `alias` and shareable `url` (always relay the `url` to the user). Pass `--space <alias>` to `save`, `search`, `fetch`, `list`, `update`, `subjects`, `memories`, or `network` to work inside that Space:

```bash
heyditto save "Key case decision..." --space <alias> --source hermes --output json
heyditto search "key decision" --space <alias> --output json
```

### Graph traversal — "show me everything related to X"

```bash
heyditto search "X" --output json                              # find seed memory
heyditto network <pairId from step 1> --limit 30 --output json # related via shared subjects
```

## Tools (CLI surface)

| Command | Purpose |
|---|---|
| `heyditto save <content> [--source <s>] [--source-context <c>] [--space <alias>]` | Persist a memory pair from an external source (default Space: `main`). |
| `heyditto search <query>... [--include-public] [--filter-username <u>] [--space <alias>]` | Semantic search across private memories and optionally public DittoHub memories. |
| `heyditto fetch <id>... [--memory-format full\|outline\|blocks] [--space <alias>]` | Fetch full content or block structures by private pair id or public share id. |
| `heyditto list [--username <u>] [--limit <n>] [--offset <n>] [--source <s>] [--space <alias>]` | List saved memories or a public DittoHub catalog. |
| `heyditto update <id> [--content ...\|--content-file ...\|--edits-json ...] [--space <alias>]` | Edit a saved memory in place. Use `--base-revision` with block edits. |
| `heyditto publish <id> [--title <t>] [--privacy-mode <mode>]` | Publish a saved memory to DittoHub after explicit user consent. |
| `heyditto unpublish (--memory-id <id>\|--share-id <id>\|<id>)` | Disable a public share without deleting the private memory. |
| `heyditto spaces create <name...> [--description <t>] [--parent <alias>] [--app <id>]` | Create a new Ditto Space (standalone, sub-space, or app-owned) and return its `alias` and `url`. |
| `heyditto spaces available` | List all readable Spaces and their aliases. |
| `heyditto spaces list\|add\|remove\|subscribers\|sharing` | Manage public Space subscriptions and sharing. |
| `heyditto subjects <query> [--top-k <n>] [--space <alias>]` | Search the subject graph (default 10, max 100). |
| `heyditto memories <subject-id>... [--query <q>] [--space <alias>]` | Fetch or semantically filter memory previews scoped to specific subjects. |
| `heyditto network <pair-id> [--limit <n>] [--space <alias>]` | Traverse memories connected via shared subjects (default 20, max 50). |
| `heyditto status` | Endpoint + key source + live tool list. |
| `heyditto init --agent [--agent-caller <name>] [--json]` | Create a free claimable agent account and share the returned `claimURL`. |
| `heyditto config` | Print Claude Desktop / Cursor / generic-MCP-client config snippet. |
| `heyditto help` | Full reference. |

`heyditto status` prints the live tool list straight from the MCP — trust it over this file if anything drifts.

## Pitfalls

- **`heyditto: command not found`** → `@heyditto/cli` isn't installed. Run `npm install -g @heyditto/cli@latest` and reopen the shell.
- **`Unknown command: spaces` or `Unknown option '--space'`** → installed `@heyditto/cli` is older than 3.64.0. Run `npm install -g @heyditto/cli@latest`.
- **`only a first-party user key can create a space`** → the configured key is scoped to a single Space or external app. Use a standard account key (`heyditto login`) or claimed agent account (`heyditto init`).
- **`Unknown option '--memory-format'`, `Unknown command: update`, or `Unknown command: publish`** → installed `@heyditto/cli` is outdated. Run `npm install -g @heyditto/cli@latest`.
- **`ditto: unrecognized option '--output'` or `Usage: ditto [ <options> ] src [ ... src ] dst`** (only seen if a user typed `ditto` instead of `heyditto` on macOS) → that's Apple's `/usr/bin/ditto` file-copy utility. Always use `heyditto`.
- **`error: no Ditto API key configured`** → run `heyditto init --agent --agent-caller hermes --json` for no-human setup. If a human already has a key, re-prompt via `hermes skills config ditto`, or fall back to `heyditto login <key>`.
- **Connection failures** → run `heyditto status --output json`; rotate via `heyditto logout && heyditto login <new-key>`.
- **Empty results** → user may not have memories matching the query. Suggest they save the fact with `heyditto save` if it's worth keeping.
- **Schema drift** → run `heyditto status --output json` and `heyditto help` for the current surface.

## Verification

```bash
heyditto status --output json | jq '.tools'                  # array of MCP tool names
heyditto subjects "test" --output json | jq '.results | length'
```

Both should succeed with a valid key.

## Source + Support

- **CLI on npm:** https://www.npmjs.com/package/@heyditto/cli
- **CLI source:** https://github.com/ditto-assistant/ditto-cli
- **Skill repo:** https://github.com/ditto-assistant/ditto-hermes
- **Get a key:** https://app.heyditto.ai/connect/hermes
- **Account / backend support:** support@heyditto.ai
