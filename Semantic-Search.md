# Semantic Search

`bkmr` offers powerful semantic search capabilities, allowing you to find relevant content based on meaning rather than just keywords. Semantic search runs **fully offline** using local embeddings — no API keys, no network calls, complete privacy.

## How It Works

Semantic search uses local embeddings (vector representations of text) via [fastembed](https://github.com/Anush008/fastembed-rs) (ONNX Runtime) to capture the meaning of your bookmarks and queries. Embeddings are stored in a `vec_bookmarks` virtual table powered by [sqlite-vec](https://github.com/asg017/sqlite-vec), enabling fast nearest-neighbor search directly in SQLite.

## Requirements

- No external API keys needed — everything runs locally
- First use downloads the embedding model (~500MB, dep on chosen model, one-time)
- Model cache location: `~/.cache/bkmr/models/` (override with `FASTEMBED_CACHE_DIR`)

## Basic Usage

```bash
# Semantic search for conceptually similar content
bkmr sem-search "containerized application security"

# Limit results to top 5 matches
bkmr sem-search "event-driven architecture" --limit 5

# Non-interactive mode
bkmr sem-search "microservice patterns" --np
```

## Integration with Smart Actions

Semantic search results work seamlessly with the action system. Each result will trigger the appropriate action based on its content type:

```bash
# Find and render documentation about Kubernetes
bkmr sem-search "kubernetes pod configuration"

# Find and execute shell scripts related to deployment
bkmr sem-search "deployment automation script"

# Find and copy code snippets for error handling
bkmr sem-search "error handling patterns"
```

## Embedding Defaults

All new bookmarks are embeddable by default and participate in semantic search. Use `--no-embed` to opt out:

```bash
# Add without embedding
bkmr add "https://example.com" tag1,tag2 --no-embed

# Import files without embeddings
bkmr import-files ./scripts --no-embed
```

## Managing Embeddings on Existing Bookmarks

```bash
# Enable embedding (generates immediately)
bkmr update 123 --embed

# Disable embedding (removes embedding)
bkmr update 123 --no-embed

# Backfill embeddings for all embeddable bookmarks that lack them
bkmr backfill

# Force regenerate all embeddings (e.g., after model change)
bkmr backfill --force

# Preview what would be backfilled without making changes
bkmr backfill --dry-run
```

## Interactive Search Mode

When using semantic search without the `--np` flag, you'll get an interactive interface:

1. Results are displayed with their similarity scores
2. You can select which result(s) to open
3. The appropriate action will be executed based on content type

## Bulk Import with `load-json`

Import a JSON array of fully specified bookmarks. Content is stored. Embeddings are generated for embeddable bookmarks. Existing bookmarks (matched by URL) are skipped — no update support.

```bash
bkmr load-json bookmarks.json
bkmr load-json bookmarks.json --dry-run
```

**Input format** (JSON array):

```json
[
  {
    "url": "https://example.com",
    "title": "Example Site",
    "description": "A reference site",
    "tags": ["web", "reference"]
  }
]
```

| Scenario | Command |
|----------|---------|
| Import bookmarks with full metadata | `load-json` |
| Import agent memories in bulk | `load-json` (with `_mem_` tag) |
| Import files with frontmatter and source tracking | `import-files` |

For agent-specific bulk import patterns, see **[Agent Integration](Agent-Integration#bulk-import)**.

## Markdown File Content Embedding

When working with markdown file references, `bkmr` can automatically embed the file content for semantic search when the file changes:

```bash
# Add a markdown file reference with embedding enabled
bkmr add "~/documents/research.md" research,notes --type md

# The content is automatically read, embedded, and a content hash is stored
```

When you access the bookmark later:
1. The file is read again
2. If the content has changed (detected via content hash), a new embedding is generated
3. The markdown is rendered with the updated content

This ensures your semantic search always uses the latest version of your documents without manual intervention.

## Developer Workflow Benefits

Semantic search transforms how developers access information:

1. **Concept-based retrieval** - Find information based on concepts, not just keywords
2. **Natural language queries** - Search the way you think, not how you tagged content
3. **Fully private** - All processing happens locally, nothing leaves your machine
4. **Action-ready results** - Results are immediately actionable based on content type
5. **Up-to-date content** - File content is automatically re-embedded when it changes

## Technical Details

- Default model: **NomicEmbedTextV15** (768 dimensions) — configurable via `config.toml`
- Uses asymmetric embeddings: `search_document:` prefix for storage, `search_query:` prefix for queries
- Embeddings stored in sqlite-vec `vec0` virtual table (`vec_bookmarks`) — not in the bookmarks table
- Nearest-neighbor search using Euclidean distance, converted to similarity score
- File content tracked using content hashes to minimize unnecessary re-embedding
- Model loaded lazily on first embed call — startup is fast even for non-embedding commands

### Supported Models

Configure in `~/.config/bkmr/config.toml`:

```toml
[embeddings]
model = "NomicEmbedTextV15"  # default
```

| Model | Dimensions | Notes |
|-------|-----------|-------|
| `NomicEmbedTextV15` | 768 | Default, good general-purpose |
| `NomicEmbedTextV15Q` | 768 | Quantized, faster, slightly less accurate |
| `AllMiniLML6V2` | 384 | Smaller, faster |
| `AllMiniLML6V2Q` | 384 | Quantized variant |
| `BGESmallENV15` | 384 | Good for English |
| `BGESmallENV15Q` | 384 | Quantized variant |
| `BGEM3` | 1024 | Largest, most accurate |

**Changing models**: After changing the model, run `bkmr backfill --force` to regenerate all embeddings with the new model.

### Dimension Mismatch Detection

If you change the embedding model without regenerating embeddings, `bkmr` detects the dimension mismatch and provides a clear error message:

```
Embedding dimension mismatch: model=384, stored=768. Run `bkmr backfill --force` to regenerate.
```

## Embedding Statistics

Use `bkmr info` to see embedding status:

```bash
bkmr info

# Output includes:
# Embeddings:
#   Model: NomicEmbedTextV15 (768 dims)
#   Embedded: 42 of 58 embeddable bookmarks
#   Vector table: vec_bookmarks (768 dims, 42 rows)
```

## Optimal Content for Embeddings

Not all content types benefit equally from embeddings. Consider enabling embeddings for:

- Technical documentation and notes
- Complex code snippets with explanatory comments
- Project descriptions and requirements
- Reference materials and guides
- Markdown files that change frequently

Content that may not benefit as much:
- Very short snippets or one-liners
- URLs without descriptive content
- Binary files or executables

## Privacy

Semantic search is **fully offline and private**:

- No API keys needed
- No network calls during embedding or search
- All processing happens locally via ONNX Runtime
- Model downloaded once and cached locally
- Your content never leaves your machine

## Combining with Template Interpolation

Semantic search works with template-enabled content but searches the template itself rather than rendered content. Keep this in mind when creating searchable templates.

## Hybrid Search

For queries where you want both keyword precision and conceptual recall, use `hsearch` — it runs FTS and semantic search in parallel and merges results using Reciprocal Rank Fusion (RRF).

```bash
# Combined FTS + semantic search
bkmr hsearch "containerized application security"

# FTS-only mode (skip semantic)
bkmr hsearch "docker AND security" --mode exact
```

**See [Search and Discovery — Hybrid Search](Search-and-Discovery#hybrid-search) for complete documentation.**

## Related Pages

- **[Search and Discovery](Search-and-Discovery)** - Full-text search, tags, and hybrid search
- **[Configuration](Configuration)** - Embedding model configuration
- **[Content Types](Content-Types)** - Understanding content types
- **[Advanced Workflows](Advanced-Workflows)** - Power user patterns
