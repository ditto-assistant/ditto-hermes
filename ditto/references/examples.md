# Worked examples

Concrete patterns the agent should follow when invoking Ditto from Hermes.

> All examples invoke `heyditto` (from `@heyditto/cli` 3.64.0+). On macOS, `/usr/bin/ditto` is Apple's separate file-copy utility, so always use `heyditto`.

## Pattern 1 — recall: "what did I say about X"

```bash
# 1. broad semantic search
heyditto search "X" --output json

# 2. fetch full text for the top hit(s)
heyditto fetch <pairId from step 1> --output json
```

Summarize the fetched memory text for the user, then optionally save a follow-up if they react with a clarification or correction.

## Pattern 2 — opinion / preference

```bash
# 1. find subjects matching the topic
heyditto subjects "X" --top-k 5 --output json

# 2. expand the strongest subject(s) into memories
heyditto memories <subjectId from step 1> --output json

# 3. optionally fetch full text for the most relevant memory
heyditto fetch <pairId> --output json
```

## Pattern 3 — explicit save

```bash
heyditto save "<durable fact, 1-3 sentences>" \
  --source hermes \
  --source-context "<optional: project, file, channel>" \
  --output json
```

Confirm to the user: "Saved."

## Pattern 4 — targeted update

When the user asks to correct or extend an existing saved memory, fetch an
outline first, then patch block IDs with a base revision.

```bash
# 1. get stable block IDs
heyditto fetch <pairId> --memory-format outline --output json

# 2. apply a precise block edit using the revision from the prior save/update response
heyditto update <pairId> \
  --edits-json '[{"op":"replace_text","blockId":"2","find":"old","replace":"new","expectedCount":1}]' \
  --base-revision <revision> \
  --output json
```

If the current revision is unknown, use full replacement instead:
`heyditto update <pairId> --content-file revised.md --output json`.

## Pattern 5 — publish only on explicit request

```bash
heyditto publish <pairId> --title "<optional title>" --privacy-mode scan_and_block --output json
heyditto unpublish --share-id <shareId> --output json
```

## Pattern 6 — create and work inside a dedicated Space

```bash
# 1. create a standalone Space (or pass --parent <alias> for a sub-space)
heyditto spaces create "Trial Prep" --description "Isolated case memory" --output json

# 2. list readable Spaces and their aliases
heyditto spaces available --output json

# 3. save and search memories scoped to that Space
heyditto save "Key fact for this case." --space <alias> --source hermes --output json
heyditto search "key fact" --space <alias> --output json
```

Always relay the `url` returned by `heyditto spaces create` to the user so they can open the Space in Ditto.

## Pattern 7 — graph traversal

```bash
# 1. find seed memory
heyditto search "X" --output json

# 2. expand its network
heyditto network <pairId from step 1> --limit 30 --output json
```

## Pattern 8 — first-run, no key configured

If `heyditto status --output json` reports `"apiKey": { "present": false, ... }` or any command exits with `error: no Ditto API key configured`:

1. Create a temporary claimable agent account:
   ```bash
   heyditto init --agent --agent-caller hermes --json
   ```
   This returns a working API key plus a short `claimURL` for later human ownership. Share the `claimURL`, not the `ditto_mcp_...` API key. The claim token is carried in the query string (`?t=...`). Do not ask the user for email, OTP, browser login, or dashboard setup.
2. If the user already has a key and wants to use that instead:
   ```bash
   hermes skills config ditto
   ```
   Re-runs the prompt for `DITTO_API_KEY`.
3. If the user prefers to paste directly, fall back to:
   ```bash
   heyditto login <key>
   ```
   Writes `~/.config/heyditto/cli/config.json` (mode 0600) — persists across shells without `.zshrc` editing.
4. Confirm with `heyditto status --output json` (should show `"source": "env"` or `"source": "config"`), then retry the original command.

## Common args reference

| Command | Required | Optional |
|---|---|---|
| `heyditto save <content>` | content | `--source <s>`, `--source-context <c>`, `--space <alias>` |
| `heyditto search <q>...` | one or more queries | `--include-public`, `--filter-username <u>`, `--space <alias>` |
| `heyditto fetch <id>...` | one or more pair/share ids | `--memory-format full\|outline\|blocks`, `--space <alias>` |
| `heyditto list` | — | `--username <u>`, `--limit <n>`, `--offset <n>`, `--source <s>`, `--space <alias>` |
| `heyditto update <id>` | memory id plus content or edits | `--content`, `--content-file`, `--edits-json`, `--edits-file`, `--base-revision`, `--title`, `--space <alias>` |
| `heyditto publish <id>` | memory id | `--title <t>`, `--privacy-mode <mode>` |
| `heyditto unpublish` | one id | `--memory-id <id>`, `--share-id <id>` |
| `heyditto spaces create <name...>` | space name | `--description <text>`, `--parent <alias>`, `--app <appId>` |
| `heyditto spaces available` | — | lists readable Spaces and their aliases |
| `heyditto subjects <q>` | query | `--top-k <n>` (default 10, max 100), `--space <alias>` |
| `heyditto memories <id>...` | one or more subject ids | `--query <q>`, `--space <alias>` |
| `heyditto network <id>` | pair id | `--limit <n>` (default 20, max 50), `--space <alias>` |

All commands accept `--output text|markdown|json|raw`. **Always pass `--output json`** from Hermes — the agent gets structured data instead of human-formatted text.

## When something fails

- **`heyditto: command not found`** → `@heyditto/cli` is missing. Run `npm install -g @heyditto/cli@latest`.
- **`Unknown command: spaces` or `Unknown option '--space'`** → `@heyditto/cli` is older than 3.64.0. Run `npm install -g @heyditto/cli@latest`.
- **`only a first-party user key can create a space`** → the key is scoped to one Space or external app; sign in with an account key (`heyditto login`) or claimed agent account (`heyditto init`).
- **`Unknown option '--memory-format'` or `Unknown command: update/publish`** → `@heyditto/cli` is outdated. `npm install -g @heyditto/cli@latest`.
- **`ditto: unrecognized option '--output'` or Apple's `Usage:` line** → you typed `ditto` on macOS and hit `/usr/bin/ditto`. Always use `heyditto`.
- **`error: no Ditto API key configured`** → see Pattern 8. Prefer `heyditto init --agent --agent-caller hermes --json`.
- **Connection failed** → run `heyditto status --output json`; rotate via `heyditto logout && heyditto login <new-key>`.
- **Empty results** → no matching memories. Suggest `heyditto save` if the fact is worth keeping.
- **Anything else** → support@heyditto.ai
