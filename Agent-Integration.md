# Agent Integration

bkmr's search, storage, and action system works identically for human users and automated agents. The difference is the **access pattern**: humans use `--fzf` and browsers; agents use `--json`, `--np`, and `--stdout`.

![agent demo](https://raw.githubusercontent.com/sysid/bkmr/main/docs/agent-demo.gif)

```
                          bkmr database
                        (SQLite + FTS5 + sqlite-vec)
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
         Human Mode       Pipeline Mode     Agent Mode
         ──────────       ─────────────     ──────────
         --fzf            shell scripts     --json --np
         browser open     xargs / awk       --stdout
         clipboard        cron jobs         load-json
         interactive      eval "$()"        hsearch
```

## CLI as API

Every human command has a programmatic equivalent:

| Task | Human (interactive) | Agent (programmatic) |
|------|--------------------|--------------------|
| Search | `bkmr search --fzf` | `bkmr search --json --np` |
| Hybrid search | `bkmr hsearch "query"` | `bkmr hsearch "query" --json --np` |
| Get content | `bkmr open <id>` | `bkmr open <id> --stdout` |
| Store memory | `bkmr add -e` (editor opens) | `bkmr add 'content' tags --title '...' -t mem --no-web` |
| View details | `bkmr show <id>` | `bkmr show <id> --json` |
| Bulk import | `bkmr import-files ~/docs/` | `bkmr load-json bookmarks.json` |
| Update fields | `bkmr edit <id>` (editor opens) | `bkmr update --title "..." --url "..." -d "..." <id>` |
| Delete | `bkmr delete <id>` (asks) | `bkmr delete --yes <id>` |
| Restore from backup | `bkmr restore --from backup.json` (plan, asks) | `bkmr restore --from backup.json --dry-run --json`, then `--ids <ids> --yes` |

## Programmatic Output Flags

### `--json`

Outputs structured JSON instead of human-formatted text. Available on `search`, `hsearch`, `show`, `history` and `restore --from --dry-run` (the restore plan: `id`, `title`, `state`, and `changed_fields`, `blocking_id` or `file_path`); see the [JSON Schema Reference](#json-schema-reference) for the fields.

> **Note:** `hsearch` returns tags as a comma-delimited string (`,tag1,tag2,`), while `search` returns a JSON array (`["tag1", "tag2"]`). Parse accordingly.

### `--np` (non-interactive)

Suppresses the selection prompt after `search` and `hsearch`. Without it, they may pause waiting for user input — breaking agent workflows. Always use `--np` in automated contexts.

`delete` has its own prompt: use `delete --yes`. Without it and with no input on stdin, `delete` deletes nothing and exits 130.

### `--stdout`

Outputs the bookmark's rendered content to stdout instead of executing the default action (opening browser, copying to clipboard, etc.). Available on `open`, and on `search` and `hsearch` together with `--fzf`.

```bash
# Human: opens URL in browser
bkmr open 42

# Agent: gets the content printed to stdout
bkmr open 42 --stdout
```

For `_mem_` bookmarks, `open` already prints to stdout by default — but `--stdout` makes intent explicit and works consistently across all content types.

## Agent Memory with `_mem_`

The `_mem_` system tag marks bookmarks as agent memory. When opened, these bookmarks print their content to stdout — no browser, no clipboard, no side effects.

### How Memory Bookmarks Work

| Field | Purpose | Example |
|-------|---------|---------|
| `url` | URL/content: the memory text | "Prod DB runs PostgreSQL 15 on port 5433" |
| `title` | Searchable title | "Production database connection details" |
| `tags` | Classification + topics | `fact,infrastructure,database` |

System tag `_mem_` is added automatically with `-t mem`. Embeddings are computed from content + title + visible tags, so descriptive titles and tags improve semantic search recall. Memories are always embedded by default; `--no-embed` is overridden with a warning (see [Embedding Policy](Configuration#embedding-policy)).

### Store a Memory

```bash
bkmr add 'CONTENT' 'CLASSIFICATION,TOPIC_TAGS' --title 'TITLE' -t mem --no-web
```

**Never put content in double quotes.** The shell expands `$VAR` and runs backticks before bkmr sees the text, which corrupts the memory and executes the embedded commands. For content with apostrophes or several lines, use a quoted heredoc:

```bash
bkmr add "$(cat <<'EOF'
Don't run `make bump-patch` unasked: it also tags and pushes.
EOF
)" 'gotcha,release' --title 'make bump-patch pushes a tag' -t mem --no-web
```

**Examples:**

```bash
# A fact about infrastructure
bkmr add \
  'Production PostgreSQL 15 on db-prod-1.internal:5433. Pool max 50.' \
  'fact,infrastructure,database' \
  --title 'Production database connection details' \
  -t mem --no-web

# A gotcha that bit you
bkmr add \
  'Tests MUST run with --test-threads=1. SQLite locks cause SQLITE_BUSY errors.' \
  'gotcha,testing,sqlite' \
  --title 'bkmr tests require single-threaded execution' \
  -t mem --no-web

# A user preference
bkmr add \
  'User prefers pytest over unittest. Always use fixtures.' \
  'preference,testing,python' \
  --title 'Python testing conventions' \
  -t mem --no-web
```

### Query Memories

Use `hsearch` (hybrid: FTS + semantic) as the default for natural language queries:

```bash
# Hybrid search — best for imprecise queries
bkmr hsearch "database configuration" -t _mem_ --json --np

# Filter to a specific category
bkmr hsearch "deployment steps" -t _mem_ -n procedure --json --np

# Limit results
bkmr hsearch "auth" -t _mem_ --json --np -l 5
```

Use `search` (FTS-only) for exact keyword matching:

```bash
# Exact phrase
bkmr search '"JWT expiry"' -t _mem_ --json --np

# Boolean: auth but NOT OAuth
bkmr search 'auth NOT oauth' -t _mem_ --json --np

# All gotchas
bkmr search -t _mem_ -n gotcha --json --np
```

### Memory Taxonomy

Use exactly one classification tag per memory:

| Tag | Use for | Content style |
|-----|---------|---------------|
| `fact` | Infrastructure, config, architecture truths | Short declarative statement |
| `procedure` | How-to sequences, deployment steps | Numbered steps or commands |
| `preference` | User conventions, style decisions | "User prefers X over Y because Z" |
| `episode` | Session summaries, debugging narratives | "On DATE, did X because Y, learned Z" |
| `gotcha` | Non-obvious pitfalls, things that broke | "X looks like it works but fails because Y" |

### Deduplication

Before storing a new memory, check if a similar one exists:

```bash
bkmr hsearch "your proposed content keywords" -t _mem_ --json --np -l 3
```

- **No match** → create new memory
- **Outdated match** → `bkmr update --url '...' <id>` to replace its content
- **Same content exists** → skip
- **Related but adds new info** → `bkmr update --url '...' <id>` with the merged content

Agents cannot drive an editor, so they use `update`, not `edit`.

### Session Workflow

```
Session Start                    During Work                    Session End
─────────────                    ───────────                    ───────────
Query for relevant memories      Check gotchas before           Persist non-trivial
before doing any work            architectural decisions        learnings
                                                                (dedup first!)

bkmr hsearch "<task>"            bkmr hsearch "<topic>"         bkmr hsearch "<learning>"
  -t _mem_ --json --np             -t _mem_ -n gotcha             -t _mem_ --json --np -l 3
  -l 10                            --json --np                  # If no duplicate:
                                                                bkmr add '...' 'class,topics'
                                                                  --title '...' -t mem --no-web
```

### Keeping Memories Current

A memory is only useful while it is true. When evidence confirms, contradicts or obsoletes one, the agent acts right away; history makes every step reversible:

```
            evidence says …
   ┌───────────────┼──────────────────┐
   ▼               ▼                  ▼
 still true      wrong              obsolete
   │               │                  │
 verify 42       update --url … 42   delete --yes 42
   │               │                  │
 verified_at     old text →         last state →
 = now           history            history
                 verified_at cleared
                   └────────┬─────────┘
                    history 42 / restore <hid>   (undo)
```

```bash
bkmr verify 42                                       # checked just now, still holds
bkmr update --url 'Prod DB port is 5433' -d 'Corrected: config/db.yml, 2026-11-07' 42
bkmr delete --yes 42                                 # obsolete
bkmr history 42 --json                               # undo either of the last two:
bkmr history --type mem --json                       #   (ID forgotten: memories only)
bkmr restore <history_id> --dry-run                  #   pick the state, check the diff,
bkmr restore <history_id>                            #   restore it
```

Undo reaches back as far as `[history.retention]` allows: 10 saved states per memory by default ([History Retention](Configuration#history-retention)).

Stamp only what was checked against a source just now: a stamp on a memory the agent merely read tells later reviews to skip it. Semantics and edge cases: [History and Undo](Basic-Usage#history-and-undo), [verify](Basic-Usage#recording-a-check-verify).

### Finding Memories Due for Review

Memories that nobody uses go stale without anyone noticing. bkmr records the dates but doesn't
decide when a memory is "due": that is your policy. Any query over `created_at` and `verified_at`
works:

```bash
bkmr search -t _mem_ --json --np     # every memory, with created_at and verified_at
```

**One opinionated example:** the `bkmr-memory` skill ships `scripts/due-report.py`. It only reads
memories and never changes them. It is a [uv](https://docs.astral.sh/uv/) script, so it needs `uv`
on `PATH`. Run it from wherever you installed the skill:

```bash
SKILL=~/.claude/skills/bkmr-memory     # your skills dir, as given to `bkmr skill install`

$SKILL/scripts/due-report.py           # table, most overdue first
$SKILL/scripts/due-report.py --json    # same, for an agent
$SKILL/scripts/due-report.py -v        # log why each memory is or isn't due (stderr)
$SKILL/scripts/due-report.py --db ~/other/bm.db --bkmr ~/bin/bkmr   # pick database and binary
$SKILL/scripts/due-report.py -e        # open the script in $EDITOR to change its rules
```

Its rule: a memory is due when the days since its last `verify` (or since it was created, if it
has never been verified) reach the window for its class:

| Memory | Window |
|--------|--------|
| `fact`, or no class tag | 90 days |
| `procedure`, `gotcha`, `episode` | 180 days |
| `preference` | 365 days |
| Mentions a version (`v1.2`, `3.4.5`) or has a harness tag (`claude-code`, `mcp`, `sandbox`, …) | at most 90 days |

Due means "review it", never "delete it". For each due memory, check it against its source and
continue as in [Keeping Memories Current](#keeping-memories-current): `verify`, `update` or
`delete`.

```
due-report ──> due memory ──> check source ──┬─ still true ──> bkmr verify <id>
                                             ├─ wrong ───────> bkmr update --url '...' <id>
                                             └─ obsolete ────> bkmr delete --yes <id>
```

If you don't agree with the windows or tags, change them with `-e`. `bkmr skill install --force`
replaces the installed skill, so save your edits elsewhere before upgrading. The result is only as
good as the database it reads: when `0 of 0 memories due` looks wrong, check `BKMR_DB_URL` (direnv
can point it at a test database) and which `bkmr` binary is first on `PATH`.

### What NOT to Store

| Anti-pattern | Why | Do instead |
|-------------|-----|------------|
| Full file contents | Stale immediately, too long | Store summary + file path |
| Git history facts | `git log` is authoritative | Store *interpretations* only |
| TODO items | Ephemeral, belongs in tracker | Store the *decision* behind it |
| Vague titles like "note" | Unsearchable | Use specific titles |
| Anything in CLAUDE.md | Already in context | Only store what's NOT in docs |

## Bulk Import

### `load-json` — Structured Bookmark Import

Import a JSON array of fully specified bookmarks:

```bash
bkmr load-json bookmarks.json
bkmr load-json bookmarks.json --dry-run  # parse and count only
```

**Input format** (JSON array):
```json
[
  {
    "url": "Production uses Redis 7 for session cache",
    "title": "Redis session cache",
    "description": "",
    "tags": ["_mem_", "fact", "infrastructure", "redis"]
  },
  {
    "url": "https://docs.example.com/api",
    "title": "API Documentation",
    "description": "Internal API reference",
    "tags": ["api", "reference"]
  }
]
```

Loading is additive and safe to repeat: an entry whose URL/content a bookmark already has is skipped, existing bookmarks are never changed, and `id` is ignored. A memory's URL/content is its text, so an entry with different text is a different memory and is added. An export made with `search --json --blobs` carries its notes' images ([Images in Notes](Content-Types#images-in-notes)); `load-json` stores them, so it loads in a database that lacks them. A reference to an image that is neither stored nor carried intact fails the whole load, naming the sha, before anything is written; `--dry-run` fails the same way. Use `load-json` for migrations, seeding, or agent-generated bulk inserts; to bring back changed or deleted bookmarks from a `search --json` backup, use `bkmr restore --from FILE` ([Basic Usage](Basic-Usage#restoring-from-a-json-backup)).

### `load-json` vs `import-files`

| Scenario | Command |
|----------|---------|
| Agent bulk import / migrations | `load-json` |
| Import agent memories in bulk | `load-json` (with `_mem_` in tags) |
| Index files with source tracking and smart editing | `import-files` |

## Integration Patterns

### Claude Code / Anthropic Agents

bkmr ships with a ready-made [Agent Skills](https://agentskills.io) skill, [`bkmr-memory`](https://github.com/sysid/bkmr/blob/main/bkmr/skills/bkmr-memory/SKILL.md). It teaches the agent everything on this page: taxonomy, deduplication, the session workflow, keeping memories current, and anti-patterns.

```bash
bkmr skill install ~/.claude/skills           # Claude Code; ~/.agents/skills for agents using the shared dir
bkmr skill install --force ~/.claude/skills   # after upgrading bkmr
```

The binary embeds the skill, so the installed copy always matches its CLI flags. `--force` replaces an existing `bkmr-memory` directory as a whole: move local edits out first. Alternatively, `gh skill install sysid/bkmr bkmr-memory --agent claude-code --scope user` installs the latest release, which may be newer than your binary.

The skill also ships `scripts/due-report.py`, which lists memories past their review window; see [Finding Memories Due for Review](#finding-memories-due-for-review).

### Shell Script Wrapper

Minimal wrapper for agents that prefer function calls over raw shell:

```bash
# Store a memory
bkmr_remember() {
  local content="$1" title="$2" tags="$3"
  bkmr add "$content" "$tags" --title "$title" -t mem --no-web
}

# Query memories (returns JSON)
bkmr_recall() {
  local query="$1" limit="${2:-10}"
  bkmr hsearch "$query" -t _mem_ --json --np -l "$limit"
}

# Get a specific memory's content
bkmr_get() {
  bkmr open "$1" --stdout
}
```

### MCP Server Pattern

bkmr's CLI maps naturally to MCP tool definitions. A minimal MCP server would expose:

| MCP Tool | bkmr Command |
|----------|-------------|
| `memory_store` | `bkmr add '...' '...' --title '...' -t mem --no-web` |
| `memory_search` | `bkmr hsearch "..." -t _mem_ --json --np` |
| `memory_get` | `bkmr open <id> --stdout` |
| `bookmark_search` | `bkmr search --json --np` |

Each tool wraps a single `bkmr` CLI call, parsing JSON output into the MCP response format.

### Custom Agents

Any agent that can execute shell commands can use bkmr. The integration requirements are minimal:

1. **Shell exec** — ability to run `bkmr` commands
2. **JSON parsing** — parse `--json` output
3. **No GUI needed** — `--np`, `--stdout` and `delete --yes` avoid all interactive prompts

The recommended search command for agents is:

```bash
bkmr hsearch "<natural language query>" -t _mem_ --json --np
```

This combines FTS keyword precision with semantic recall, returns structured JSON, and never prompts for input.

## JSON Schema Reference

### `search --json` Output

```json
[
  {
    "id": 42,                                          // integer, unique ID
    "url": "content or URL",                           // string, the bookmark payload
    "title": "Descriptive title",                      // string
    "description": "Optional notes",                   // string
    "tags": ["_mem_", "fact", "database"],             // string array
    "access_count": 5,                                 // integer
    "created_at": "2026-01-15T10:30:00+00:00",        // ISO 8601 datetime or null
    "updated_at": "2026-03-20T14:00:00+00:00",        // ISO 8601 datetime
    "accessed_at": "2026-04-05T12:00:00+00:00",        // ISO 8601 datetime or null
    "verified_at": "2026-04-06T09:00:00+00:00",        // ISO 8601 datetime or null, see below
    "opener": null,                                    // string or null, custom open command
    "embeddable": true,                                // boolean
    "has_embedding": true,                             // boolean, null if the lookup failed
    "content_hash": "14e222bb2bade5244dd542e8bdcb315a", // hex string or null
    "file_path": null,                                 // string or null, source file
    "file_mtime": null,                                // ISO 8601 datetime or null
    "file_hash": null                                  // string or null
  }
]
```

`verified_at` is the last `bkmr verify` of the current text: `null` if nobody has run it since the content or title last changed.

### `hsearch --json` Output

```json
[
  {
    "id": 42,                                          // integer, unique ID
    "url": "content or URL",                           // string
    "title": "Descriptive title",                      // string
    "description": "Optional notes",                   // string
    "tags": ",_mem_,fact,database,",                   // comma-delimited string (NOT array)
    "created_at": "2026-01-15T10:30:00+00:00",        // ISO 8601 datetime or null
    "verified_at": "2026-04-06T09:00:00+00:00",        // ISO 8601 datetime or null
    "rrf_score": 0.032,                                // float, higher = more relevant
    "similarity": 0.71,                                // float, cosine similarity to the query
    "keyword_match": true                              // bool, the keyword search found it
  }
]
```

`rrf_score` only orders the hits. `similarity` says how close in meaning a hit is (1 = same
meaning); it is missing if the semantic search did not return the hit. `keyword_match` is missing
in `--mode semantic`, where the keyword search does not run. A hit with `keyword_match: false` and a
low `similarity` is likely only loosely related: the semantic search has no cutoff.

### `show --json` Output

Same schema as `search --json` (single-element array). `access_count` and `accessed_at` describe the state before this `show`.

### `history --json` Output

```json
[
  {
    "history_id": 7,                                   // integer, the argument of `bkmr restore`
    "bookmark_id": 42,                                 // integer, also for a deleted bookmark
    "change": "delete",                                // "update" or "delete": what replaced this state
    "changed_at": "2026-11-08T15:56:06+00:00",         // ISO 8601 datetime
    "url": "content",                                  // string, the saved state
    "title": "Saved title",                            // string
    "description": "",                                 // string
    "tags": ",_mem_,fact,database,",                   // comma-delimited string (NOT array)
    "opener": null,                                    // string or null
    "file_path": null                                  // string or null: source file of an import
  }
]
```

Newest first; `--limit` defaults to 20.

### `load-json` Input Format

```json
[
  {
    "url": "string (required) — URL/content",
    "title": "string (required) — bookmark title",
    "description": "string (required, may be empty) — additional context",
    "tags": ["string array (required, may be empty) — tag list"]
  }
]
```

## Related Pages

- **[Core Concepts](Core-Concepts)** — Bookmarks, tags, system tags
- **[Search and Discovery](Search-and-Discovery)** — FTS, tag filtering, semantic search, hybrid search
- **[Content Types](Content-Types)** — `_mem_` and other content types
- **[Search and Discovery — Semantic Search](Search-and-Discovery#semantic-search)** — Local offline embeddings and vector search
- **[Configuration](Configuration)** — Database, embedding model, output settings
