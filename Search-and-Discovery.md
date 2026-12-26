# Search and Discovery

bkmr provides multiple powerful search methods to help you quickly find the content you need.

![fzf demo](https://raw.githubusercontent.com/sysid/bkmr/main/docs/fzf-demo.gif)

## Search Methods Overview

bkmr supports five complementary search approaches:

1. **Full-Text Search (FTS)** - SQLite FTS5-powered search across all content
2. **Tag-Based Filtering** - Precise filtering using tags
3. **Interactive Fuzzy Search** - Visual interface with fzf
4. **Semantic Search** - Local offline conceptual search using fastembed
5. **Hybrid Search** - Combined FTS + semantic search with RRF fusion

## Full-Text Search (FTS)

bkmr uses SQLite's FTS5 (Full-Text Search 5) for powerful text searching across URLs, titles, descriptions, and tags.

### Basic FTS Examples

```bash
# Simple search
bkmr search "python security"

# Phrase search
bkmr search "single-page application"

# Search with quotes
bkmr search 'security "single-page"'

# Prefix search
bkmr search '"https://securit" *'

# Search terms starting with prefix
bkmr search '^security'

# Boolean operators
bkmr search 'postgres OR sqlite'
bkmr search 'security NOT keycloak'
```

### SQLite FTS5 Syntax

For advanced queries, see the [SQLite FTS5 documentation](https://www.sqlite.org/fts5.html).

**Supported operators:**
- `term1 term2` - Both terms must appear (AND)
- `term1 OR term2` - Either term (OR)
- `term1 NOT term2` - First term but not second
- `"exact phrase"` - Exact phrase match
- `prefix*` - Prefix matching
- `^term` - Term at start of column

### Column-Specific Search

Search within specific columns:

```bash
# Search only in URLs
bkmr search "url:github"

# Search only in titles/metadata
bkmr search "metadata:docker"

# Search only in descriptions
bkmr search "desc:authentication"

# Search only in tags
bkmr search "tags:python"
```

The bookmark ID is not searchable: `bkmr search 42` finds text containing `42`, not bookmark 42. Use `bkmr show 42`.

### FTS Examples

```bash
# Find all GitHub URLs
bkmr search "url:github.com"

# Find bookmarks with "docker" in title
bkmr search "metadata:docker*"

# Complex query: Docker entries with Compose or Swarm in description
bkmr search "tags:docker desc:compose desc:swarm"
```

## Tag-Based Filtering

Tags provide precise filtering capabilities with multiple modes.

### Tag Filter Options

The four tag filters use two dimensions: **match scope** (ALL vs ANY) and **polarity** (include vs exclude):

```
                    Include (+)              Exclude (-)
                ┌─────────────────────┬─────────────────────────┐
  ALL (AND)     │ -t  must have ALL   │ -T  exclude if has ALL  │
                ├─────────────────────┼─────────────────────────┤
  ANY (OR)      │ -n  must have ANY   │ -N  exclude if has ANY  │
                └─────────────────────┴─────────────────────────┘
```

| Option | Description | Example |
|--------|-------------|---------|
| `--tags` / `-t` | Must have **ALL** these tags (AND) | `-t python,security` → has both |
| `--Tags` / `-T` | Exclude if bookmark has **ALL** these tags | `-T old,deprecated` → exclude items tagged with both old AND deprecated |
| `--ntags` / `-n` | Must have **ANY** of these tags (OR) | `-n python,rust` → has python OR rust |
| `--Ntags` / `-N` | Exclude if bookmark has **ANY** of these tags | `-N old,deprecated` → exclude items tagged old OR deprecated |

### Tag Filtering Examples

```bash
# Find bookmarks with both python AND security tags
bkmr search -t python,security "authentication"

# Find bookmarks with python OR rust (any of these)
bkmr search -n python,rust

# Exclude bookmarks that have ANY of these tags
bkmr search -N deprecated,old

# Combine: must have python, exclude anything tagged beginner
bkmr search -t python -N beginner "decorator"

# Match exact tag list
bkmr search -e tag1,tag2

# Search by any tag and sort by age ascending
bkmr search -n python,javascript -O
```

### System Tag Filtering

Filter by content type using system tags:

```bash
# Find only code snippets
bkmr search -t _snip_ "docker"

# Find only shell scripts
bkmr search -t _shell_ "deployment"

# Find only markdown documents
bkmr search -t _md_ "api documentation"

# Find snippets or markdown (any of these types), exclude shell scripts
bkmr search -n _snip_,_md_ -N _shell_
```

### Tag Prefix Filtering (Advanced)

Create reusable search patterns with tag prefixes:

```bash
# Define base tags that are always included
bkmr search --tags-prefix _snip_ -t python "decorator"

# Exclude certain content types by default
bkmr search --Ntags-prefix _imported_ -t docker
```

**Available prefix options:**
- `--tags-prefix`: Combined with `--tags` / `-t` (all must match)
- `--ntags-prefix`: Combined with `--ntags` / `-n` (any may match)
- `--Tags-prefix`: Combined with `--Tags` / `-T` (exclude if all match)
- `--Ntags-prefix`: Combined with `--Ntags` / `-N` (exclude if any match)
- `--exact-prefix`: Combined with `--exact` / `-e` (exact tag set)

Each tag flag takes one value, so a shell wrapper that fixes `-N` would stop the caller from
passing their own. The prefix flags avoid that: the wrapper sets the prefix, the caller still owns
the plain flag. `search` and `hsearch` accept the same prefix flags.

An invalid tag (e.g. one containing a space) is an error. It is not dropped silently: dropping an
exclusion filter would widen the results.

## Interactive Fuzzy Search (FZF)

The interactive fuzzy finder provides a visual interface for searching and acting on bookmarks.

### Basic FZF Usage

```bash
# Launch interactive fuzzy search
bkmr search --fzf

# Pre-filtered fuzzy search
bkmr search --fzf -t python

# Enhanced FZF style with full color
bkmr search --fzf --fzf-style enhanced
```

### Keyboard Shortcuts

When in FZF mode:

| Key | Action |
|-----|--------|
| **Enter** | Execute default action (open URL, copy snippet, run script, etc.) |
| **Ctrl-O** | Copy URL/content to clipboard (shell scripts: copy `bkmr open --no-edit <id> --` command) |
| **Ctrl-E** | Edit bookmark |
| **Ctrl-D** | Delete bookmark |
| **Ctrl-A** | Clone bookmark |
| **Ctrl-P** | Show bookmark details |

### FZF Styles

**Classic Style:**
```bash
bkmr search --fzf
```
Basic display with title and tags.

**Enhanced Style:**
```bash
bkmr search --fzf --fzf-style enhanced
```
Full colored output with:
- Green titles
- Yellow URLs
- Magenta tags
- Cyan actions
- Grey file info (for imported bookmarks)

### FZF Customization

Customize FZF behavior via environment variable:

```bash
# Set custom FZF options
export BKMR_FZF_OPTS="--height=50% --layout=reverse --border"

# Hide file metadata in FZF
export BKMR_FZF_OPTS="--no-file-info"

# Combine with other fzf options
export BKMR_FZF_OPTS="--height=80% --preview='echo {}' --preview-window=right:50%"
```

## Semantic Search

Search by meaning rather than keywords. Runs **fully offline** using local embeddings — no API keys, no network calls, complete privacy.

Uses [fastembed](https://github.com/Anush008/fastembed-rs) (ONNX Runtime) for embeddings, stored in [sqlite-vec](https://github.com/asg017/sqlite-vec) for fast nearest-neighbor search.

```bash
# Semantic search: hits ranked by cosine similarity
bkmr hsearch --mode semantic "containerized application security"

# Limit results
bkmr hsearch --mode semantic "deploy automation" --limit 5

# Non-interactive mode
bkmr hsearch --mode semantic "microservice patterns" --np
```

Semantic mode has all `hsearch` features (tag filters, `--json`, `--fzf`); see
[Hybrid Search](#hybrid-search). Without embeddings it finds nothing and says to run
`bkmr backfill`.

First use downloads the embedding model (~500MB depending on model, one-time). Cache: `~/.cache/bkmr/models/` (override with `FASTEMBED_CACHE_DIR`).

### Managing Embeddings

Whether a bookmark is embedded depends on its type and on any explicit request. New bookmarks are embedded unless the [embedding policy](Configuration#embedding-policy) says otherwise.

```bash
# Decide for a new bookmark, overriding the mode
bkmr add 'echo hi' shell -t snip --embed
bkmr add 'echo hi' shell -t snip --no-embed

# In the editor, the EMBEDDABLE section shows the effective value; what you save is stored
bkmr add --edit -t snip

# Enable/disable embedding on existing bookmarks
bkmr update 123 --embed
bkmr update 123 --no-embed

# Backfill embeddings for all embeddable bookmarks
bkmr backfill

# Force regenerate all (e.g., after model change)
bkmr backfill --force

# Preview what would be backfilled
bkmr backfill --dry-run

# Remove vectors of non-embeddable bookmarks, without re-embedding anything
bkmr backfill --prune

# Delete all embeddings and content hashes, after asking, without re-embedding
bkmr backfill --clear

# Preview what would be removed
bkmr backfill --prune --dry-run

# Check embedding status and the effective policy
bkmr info
```

**Stale vectors:** versions before 7.9.0 kept the vector when embedding was disabled, so such a bookmark can still appear in semantic and hybrid search. `bkmr backfill --prune` removes those vectors, and any whose bookmark no longer exists. Unlike `--force`, it does not re-embed anything.

Clones keep the setting of their source. `import-files --update` keeps the setting of existing bookmarks; `--embed` and `--no-embed` apply to new files only.

**Changing the policy does not touch existing bookmarks**, except that `always` applies on their next write. To apply a change to existing bookmarks:

```bash
# Remove embeddings from all snippets after setting _snip_ = "off"
ids=$(bkmr search -t _snip_ --json --np | jq -r 'map(.id) | join(",")')
bkmr update "$ids" --no-embed

# Embed memories that were stored without an embedding
ids=$(bkmr search -t _mem_ --json --np | jq -r 'map(select(.embeddable | not).id) | join(",")')
[ -n "$ids" ] && bkmr update "$ids" --embed
```

### Embedding Models

Configure in `~/.config/bkmr/config.toml`:

```toml
[embeddings]
model = "NomicEmbedTextV15"  # default
```

| Model | Dimensions | Notes |
|-------|-----------|-------|
| `NomicEmbedTextV15` | 768 | Default, good general-purpose |
| `NomicEmbedTextV15Q` | 768 | Quantized, faster |
| `AllMiniLML6V2` | 384 | Smaller, faster |
| `BGESmallENV15` | 384 | Good for English |
| `BGEM3` | 1024 | Largest, most accurate |

After changing models, run `bkmr backfill --force` to regenerate all embeddings. Dimension mismatches are detected automatically: `hsearch` then fails and names `bkmr backfill --force`.

### Privacy

All processing happens locally via ONNX Runtime. No API keys, no network calls during embedding or search. Your content never leaves your machine.

## Hybrid Search

Hybrid search (`hsearch`) combines FTS and semantic search into a single query, using **Reciprocal Rank Fusion (RRF)** to merge results from both engines. This gives you the precision of keyword matching and the recall of conceptual similarity in one command.

### Basic Usage

```bash
# Hybrid search (default: both FTS + semantic)
bkmr hsearch "containerized application security"

# Limit results
bkmr hsearch "deploy automation" --limit 5

# JSON output (includes rrf_score)
bkmr hsearch "docker networking" --json

# Non-interactive mode
bkmr hsearch "error handling patterns" --np

# Pick a result in fzf; Enter runs its default action
bkmr hsearch "deploy script" --fzf

# Print the picked content instead, e.g. for a shell wrapper
bkmr hsearch "deploy script" --fzf --stdout

# Enhanced picker style, as in `search`
bkmr hsearch "deploy script" --fzf --fzf-style enhanced
```

The picker keeps the ranking and has the same
[keyboard shortcuts](#keyboard-shortcuts) as `search --fzf`.

`--stdout` only changes what the picker does; without `--fzf` it has no effect. With `--json`, the picker is skipped and JSON is printed.

### Search Modes

```bash
# Hybrid mode (default): FTS + semantic, fused with RRF
bkmr hsearch "kubernetes configuration"

# Exact mode: FTS only, skip semantic search
bkmr hsearch "kubernetes configuration" --mode exact

# Semantic mode: semantic search only, skip FTS
bkmr hsearch "kubernetes configuration" --mode semantic
```

| | `hybrid` (default) | `exact` | `semantic` |
|---|---|---|---|
| Finds | Keyword matches plus the bookmarks closest in meaning, even if they share no words | Keyword matches only | The bookmarks closest in meaning only |
| Multiple words | Keyword side needs all of them; meaning side compares the whole text | All must occur, in any order, not necessarily adjacent | Compares the whole text |
| Unrelated results | Possible: closeness has no cutoff | No | Possible: closeness has no cutoff |
| Needs embedding model | Yes; without embeddings it returns keyword matches only | No | Yes; without embeddings it finds nothing |

### Where a Hit Came From

Every hit reports which search found it, so you can tell real matches from loosely related ones:

| Mode | `keyword_match` | `similarity` |
|------|-----------------|--------------|
| exact | `true` (every hit) | missing |
| hybrid, found by keywords only | `true` | missing |
| hybrid, found by both | `true` | e.g. `0.71` |
| hybrid, found by meaning only | `false` | e.g. `0.64` |
| semantic | missing | e.g. `0.64` |

`similarity` is the cosine similarity between the query and the bookmark (1 = same meaning). It
compares hits within one search well; as an absolute threshold it depends on the embedding model.
The interactive list shows this after the ID, together with the RRF score:

```
1. Kubernetes security [7] (score: 0.0320) [kw] sim 0.701
```

`exact` does not mean exact string or phrase match. It ignores case, punctuation and word endings, so `deploying` finds `deploy` and `c++` finds `c`. For phrases, `AND`/`OR`/`NOT` or `prefix*`, use `bkmr search`.

Any other `--mode` value is an error.

### Tag Filtering

`hsearch` supports the same tag filters as `search`:

```bash
# All-of tag filter (must have both)
bkmr hsearch -t python,security "authentication"

# Exclude if has ALL these tags
bkmr hsearch -T deprecated,archived "microservices"

# Any-of tag filter (must have at least one)
bkmr hsearch -n python,rust "web framework"

# Exclude if has ANY of these tags
bkmr hsearch -N deprecated,old "deployment script"

# Exact tag match
bkmr hsearch -e python,flask "web framework"

# Prefix flags for shell wrappers, see Tag Prefix Filtering
bkmr hsearch --Ntags-prefix _imported_ -N deprecated "deployment script"
```

Tag filters are applied as a **pre-filter** before both search engines run, so both FTS and semantic results are scoped to the matching bookmarks.

### How RRF Fusion Works

The same query string is sent to both search engines independently:

```
Query: "containerized application security"
         │
         ├──► FTS5 engine ──► ranked list by FTS relevance
         │
         └──► Semantic engine ──► ranked list by vector similarity
                    │
                    ▼
            RRF Fusion: score(doc) = Σ 1/(k + rank + 1)
                    │
                    ▼
            Merged results sorted by combined score
```

- Documents appearing in **both** result lists get boosted scores
- Documents appearing in **only one** list still appear, ranked by their single-engine score
- The constant `k=60` dampens the effect of rank position, preventing top-ranked results from dominating

### Query Text Is Literal in Hybrid Search

`hsearch` treats the query as plain text. On the FTS side every whitespace-separated term is quoted, so technical terms match as written instead of failing as FTS5 syntax:

```bash
bkmr hsearch "c++ templates"        # no "syntax error near +"
bkmr hsearch "node.js foo-bar"      # no "no such column: bar"
```

Terms are combined with implicit AND. The semantic engine embeds the original, unquoted query.

FTS5 power syntax — boolean operators, phrase matching, column filters, prefix search (`deploy*`) — is not interpreted by `hsearch`. Use `search` for it:

```bash
bkmr search "docker AND security"
bkmr search '"single-page application"'
bkmr search "deploy*"
```

Why: in hybrid mode the same text is also embedded, where operators like `NOT oauth` would pull semantic results *towards* oauth. Keeping `hsearch` literal makes both engines search for the same thing.

### When to Use Which Search

| Command | Best For |
|---------|----------|
| `search` | Precise keyword/phrase matching, FTS5 power syntax, column-specific queries |
| `hsearch` | General-purpose queries where you want both keyword precision and conceptual recall |
| `hsearch --mode exact` | Same as `hsearch` but skipping semantic search (FTS-only with RRF output format) |
| `hsearch --mode semantic` | Finding conceptually related content when you don't know the exact words |

### Output Formats

```bash
# Interactive (default): numbered list in ranking order, then a prompt
bkmr hsearch "docker networking"

# JSON: structured output with rrf_score, similarity and keyword_match for scripting
bkmr hsearch "docker networking" --json

# Piped: tab-delimited (id, title, url, rrf_score, similarity, keyword_match)
bkmr hsearch "docker networking" | head -5
```

The prompt is the same as for `search`. Numbers are positions in the list, not bookmark IDs:

| Input | Action |
|---|---|
| `1 3` | Run the default action (open URL, copy snippet, run script, ...) |
| `e 1 3` | Edit; `e` alone edits all |
| `d 1 3` | Delete, after confirmation |
| `y 1 3` | Copy URL/content to the clipboard |
| `t 1 3` | Record an access |
| `p 1 3` | Print the bookmark IDs; `p` alone prints all |
| `h` | Help |
| `q` or Enter | Quit |

Unlike `search`, `hsearch` also prompts when there is only one hit: semantic search always returns
the nearest bookmark, even an unrelated one, so it is never opened or run unasked.

Piped output always has one line of six columns per hit. `similarity` and `keyword_match`
(`1`/`0`) are empty where they do not apply, so the layout does not depend on `--mode`. In title
and url, a backslash, tab, newline or carriage return is written as `\\`, `\t`, `\n` or `\r`, so
multi-line snippet or markdown content stays on its line.

## Advanced Search Techniques

### Combining Search Methods

Mix FTS, tags, and filters for precision:

```bash
# FTS + tag filtering
bkmr search -t python,security "authentication OAuth"

# FTS + column-specific + tags
bkmr search -t _snip_ "metadata:docker* desc:compose"

# FTS + multiple tag filters
bkmr search -t python -n deprecated "async await"
```

### Sort and Limit

Control result ordering with `--sort` (field) and `-o`/`-O` (direction):

```bash
# Most recently modified (default: descending for modified)
bkmr search --sort modified --limit 10
bkmr search -o --limit 10          # backward compatible shorthand

# Oldest bookmarks
bkmr search -O --limit 10

# Sort alphabetically by title
bkmr search --sort title

# Sort by title, reverse alphabetical
bkmr search --sort title -o

# Sort by ID descending
bkmr search --sort id -o

# Combine with tag filter
bkmr search -t python --sort modified -O --limit 20
```

The `--sort` flag accepts: `id` (default), `title`, `modified`.
Without `-o`/`-O`, `id` and `title` default to ascending, `modified` defaults to descending.
Using `-o`/`-O` without `--sort` implies `--sort modified` for backward compatibility.
Sorting works consistently across all display modes including `--fzf`.

### Output Formats

Different output modes for different uses:

```bash
# Standard output (default)
bkmr search "python"

# JSON output for scripting
bkmr search --json "python" | jq '.[] | {title, url}'

# No-print mode (just IDs)
bkmr search -t python --np
```

> **Agent integration**: `--json` and `--np` are the primary interface for programmatic consumers. For AI agents, `hsearch --json --np` is the recommended command — it combines keyword precision with semantic recall in a single query. See [Agent Integration](Agent-Integration) for complete patterns.

### Shell Function Examples

Create reusable search functions:

```bash
# Quick snippet finder
snippets() {
    bkmr search --fzf --fzf-style enhanced -t _snip_ "$@"
}

# Find shell scripts
scripts() {
    bkmr search --fzf -t _shell_ "$@"
}

# Search docs
docs() {
    bkmr search --fzf -t _md_ "$@"
}

# Language-specific snippets
py-snip() {
    bkmr search --fzf -t _snip_,python "$@"
}
```

## Search Best Practices

**1. Use Consistent Tagging:**
- Tag by language, technology, and purpose
- Use system tags consistently (`_snip_`, `_shell_`, `_md_`)
- Create tag hierarchies: `python,flask,security`

**2. Leverage FTS Column Search:**
- Use `metadata:term*` for title prefix matching
- Use `tags:term` for tag-specific searches
- Use `url:domain` for domain filtering

**3. Combine Search Methods:**
- Start with tags to narrow content type
- Add FTS for text matching
- Use FZF for final selection

**4. Create Search Aliases:**
```bash
# Add to ~/.bashrc or ~/.zshrc
alias bs='bkmr search --fzf --fzf-style enhanced -t _snip_'
alias bsh='bkmr search --fzf -t _shell_'
alias bmd='bkmr search --fzf -t _md_'
```

**5. Use Prefix Filtering for Workflows:**
```bash
# Snippet search that always excludes imported content
snippet-search() {
    bkmr search --fzf --Ntags-prefix _imported_ --tags-prefix _snip_ "$@"
}
```

## Search Performance Tips

**1. Tag filtering is faster than FTS:**
```bash
# Faster: tag filter first
bkmr search -t python "authentication"

# Slower: FTS without tag pre-filter
bkmr search "python authentication"
```

**2. Use limits for large datasets:**
```bash
bkmr search --limit 50 "docker"
```

**3. Column-specific searches are more efficient:**
```bash
# More efficient
bkmr search "metadata:docker"

# Less efficient
bkmr search "docker"
```

## Troubleshooting

**No results found:**
- Check spelling and try different terms
- Remove tag filters to broaden search
- Use wildcard: `term*`
- Try semantic search for conceptual matches

**Too many results:**
- Add more specific tags
- Use column-specific search
- Add NOT filters to exclude irrelevant content
- Use exact phrase matching with quotes

**FZF not working:**
- Ensure `fzf` is installed: `which fzf`
- Check BKMR_FZF_OPTS environment variable
- Try without custom options

## Related Pages

- **[Core Concepts](Core-Concepts)** - Understanding tags and system tags
- **[Basic Usage](Basic-Usage)** - Common search commands
- **[Advanced Workflows](Advanced-Workflows)** - Power user search patterns
- **[Configuration](Configuration)** - FZF and search configuration
- **[Agent Integration](Agent-Integration)** - JSON output, programmatic access
