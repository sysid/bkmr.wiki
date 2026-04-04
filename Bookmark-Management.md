# Bookmark Management

This page has been merged into the main documentation. Please see:

- **[Basic Usage](Basic-Usage)** — Adding, searching, editing, deleting bookmarks
- **[Search and Discovery](Search-and-Discovery)** — FTS, tags, fuzzy finder, semantic and hybrid search
- **[Content Types](Content-Types)** — How different content types behave

## Quick Examples

```bash
# FTS examples (https://www.sqlite.org/fts5.html)
bkmr search 'security "single-page"'
bkmr search '"https://securit" *'
bkmr search '^security'
bkmr search 'postgres OR sqlite'
bkmr search 'security NOT keycloak'

# FTS combined with tag filtering
bkmr search -t tag1,tag2 -N notag1 <searchquery>

# Match exact taglist
bkmr search -e tag1,tag2

# Search by any tag and sort by bookmark age ascending
bkmr search -n tag1,tag2 -O

# Give me the 10 oldest bookmarks
bkmr search -O --limit 10

# Bulk updating bookmarks: all bms with tag 'sa' also get tag 'py'
bkmr update -t py $(bkmr search -t sa --np)

# JSON dump of entire database
bkmr search --json

# Semantic Search (local, offline — no API keys needed)
bkmr sem-search "python security"
```

Tags must be separated by comma without blanks.
