# Search and Discovery

bkmr provides multiple powerful search methods to help you quickly find the content you need.

## Search Methods Overview

bkmr supports four complementary search approaches:

1. **Full-Text Search (FTS)** - SQLite FTS5-powered search across all content
2. **Tag-Based Filtering** - Precise filtering using tags
3. **Interactive Fuzzy Search** - Visual interface with fzf
4. **Semantic Search** - AI-powered conceptual search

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

| Option | Description | Example |
|--------|-------------|---------|
| `--tags` / `-t` | Must have ALL these tags | `-t python,security` |
| `--Tags` / `-T` | Must have ANY of these tags | `-T python,rust` |
| `--ntags` / `-n` | Must NOT have any of these tags | `-n deprecated,old` |
| `--Ntags` / `-N` | Must NOT have all of these tags | `-N beginner,tutorial` |

### Tag Filtering Examples

```bash
# Find bookmarks with both python AND security tags
bkmr search -t python,security "authentication"

# Find bookmarks with python OR rust
bkmr search -T python,rust

# Find bookmarks WITHOUT deprecated or old tags
bkmr search -n deprecated,old

# Combine: python OR rust, but NOT beginner
bkmr search -T python,rust -n beginner

# Match exact tag list
bkmr search -e tag1,tag2

# Search by any tag and sort by age
bkmr search -T python,javascript -O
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

# Find snippets or markdown, but not shell scripts
bkmr search -T _snip_,_md_ -n _shell_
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
- `--tags-prefix`: Combined with `--tags` (all must match)
- `--ntags-prefix`: Combined with `--ntags` (any may match)
- `--Tags-prefix`: Combined with `--Tags` (none must match)
- `--Ntags-prefix`: Combined with `--Ntags` (none may match)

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
| **Ctrl-O** | Copy URL/content to clipboard (context-aware) |
| **Ctrl-E** | Edit bookmark |
| **Ctrl-D** | Delete bookmark |
| **Ctrl-Y** | Copy to clipboard (alternative) |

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

AI-powered search using OpenAI embeddings to find conceptually similar content.

```bash
# Semantic search (requires OPENAI_API_KEY)
bkmr --openai sem-search "containerized application security"

# Limit results
bkmr --openai sem-search "deploy automation" --limit 5
```

**See [Semantic Search](Semantic-Search) for complete documentation.**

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
- **[Semantic Search](Semantic-Search)** - AI-powered search
- **[Configuration](Configuration)** - FZF and search configuration
