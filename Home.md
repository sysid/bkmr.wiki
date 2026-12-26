# bkmr — Knowledge Management for Humans and Agents

bkmr is a unified CLI store for URLs, code snippets, shell scripts, documents, and environment variables — all in one local SQLite database with full-text search, semantic search, and fuzzy finding. It works identically for interactive human use and programmatic agent access.

**Local-first, offline, no API keys needed.**

![bkmr demo](https://raw.githubusercontent.com/sysid/bkmr/main/docs/demo.gif)

## What bkmr Solves

| Problem | How bkmr solves it |
|---------|-------------------|
| Snippets scattered across editors, notes, wikis | One searchable database, accessible from CLI and editors (LSP) |
| Shell scripts lost in dotfiles or history | Store, tag, execute with arguments — generate shell function stubs |
| Can't find that URL you bookmarked months ago | Full-text search, tag filtering, semantic search by meaning |
| Environment configs differ across machines | Store env sets, switch with `eval "$(bkmr open <id>)"` |
| AI agents lack persistent memory across sessions | `_mem_` content type: store/query/deduplicate agent memories |
| An edit or delete went wrong | `bkmr restore --from backup.json`: bring back changed and deleted bookmarks from a `search --json` backup, with diff and selection |

## Two Ways to Use bkmr

| For Humans (Interactive CLI) | For Agents (Programmatic API) |
|---|---|
| Interactive fuzzy search (`--fzf`) | JSON output (`--json --np`) |
| Browser/clipboard actions | stdout output (`--stdout`) |
| Editor integration (LSP server) | Bulk import (`load-json`) |
| Shell script execution with editing | Memory system (`_mem_`) |
| Semantic search (fully offline) | Hybrid search for natural language queries |

## Get Started

1. **[Getting Started](Getting-Started)** — Install and run your first commands
2. **[Core Concepts](Core-Concepts)** — Bookmarks, tags, content types, search methods
3. **[Agent Integration](Agent-Integration)** — Use bkmr as agent memory and knowledge store

## Quick Command Reference

| Command | Description |
|---------|-------------|
| `bkmr add <url> <tags>` | Add a bookmark |
| `bkmr search <query>` | Full-text search |
| `bkmr search --fzf` | Interactive fuzzy search |
| `bkmr hsearch <query>` | Hybrid search (FTS + semantic with RRF) |
| `bkmr hsearch --mode semantic <query>` | Semantic search only (local, offline) |
| `bkmr open <id>` | Open/execute bookmark |
| `bkmr edit <id>` | Edit bookmark (smart editing) |
| `bkmr update <id>` | Change tags, title, description, content, opener or embedding |
| `bkmr show <id>` | Show bookmark details |
| `bkmr delete <id>` | Delete bookmark (`--yes`: no prompt; `--force`: also purge history, permanently) |
| `bkmr history [id] [-p]` | Show saved old states of bookmarks, deleted ones included; `--type mem`: memories only; `-p` as unified diffs |
| `bkmr restore <history-id> [--dry-run]` | Bring back a saved state of a bookmark; `--dry-run` shows the diff only |
| `bkmr restore --from <file>` | Bring back changed and deleted bookmarks from a `search --json` backup |
| `bkmr verify <id>...` | Record that bookmarks were checked against reality |
| `bkmr skill install <dir>` | Install the bkmr-memory agent skill |
| `bkmr tags` | List all tags |
| `bkmr import-files <path>` | Import files with frontmatter |
| `bkmr info` | Show config, embedding, history and image status, and settings per bookmark type |
| `bkmr backfill` | Generate missing embeddings; `--prune` removes stale ones; `--clear` deletes all |
| `bkmr load-json <file>` | Add bookmarks in bulk from a JSON array (skips existing URL/content) |
| `bkmr blob put\|get\|list` | Store, read and list the [images in notes](Content-Types#images-in-notes) |
| `bkmr lsp` | Start LSP server for editor integration |
| `bkmr completion <shell>` | Generate shell completions |

## External Resources

- [GitHub Repository](https://github.com/sysid/bkmr)
- [Neovim Plugin](https://github.com/sysid/bkmr-nvim)
- [IntelliJ Plugin](https://github.com/sysid/bkmr-intellij-plugin)
- [Crates.io](https://crates.io/crates/bkmr)
