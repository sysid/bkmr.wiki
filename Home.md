# bkmr Documentation

Welcome to the complete bkmr documentation. bkmr is a fast, feature-rich CLI tool for bookmark and snippet management with powerful search and execution capabilities.

## Getting Started

New to bkmr? Start here:

1. **[Quick Start](Quick-Start)** - Get productive in 5 minutes
2. **[Installation](Installation)** - Install bkmr on your system
3. **[Core Concepts](Core-Concepts)** - Understand bookmarks, tags, and content types
4. **[Basic Usage](Basic-Usage)** - Learn common commands and workflows

## Features

### Content Management
- **[Content Types](Content-Types)** - URLs, snippets, shell scripts, markdown, environment variables
- **[File Import & Editing](File-Import-and-Editing)** - Import files with frontmatter and smart editing
- **[Template Interpolation](Template-Interpolation)** - Dynamic content with Jinja2 templates

### Search & Discovery
- **[Search and Discovery](Search-and-Discovery)** - Full-text search, tags, fuzzy finding
- **[Semantic Search](Semantic-Search)** - Local offline semantic search with fastembed

### Shell Integration
- **[Shell Scripts](Shell-Scripts)** - Execute scripts with arguments and create shell stubs

### Editor Integration
- **[Editor Integration](Editor-Integration)** - LSP server, Neovim plugin, IntelliJ plugin

### Agent & Programmatic Integration
- **[Agent Integration](Agent-Integration)** - AI agent memory, JSON output, bulk import, integration patterns

## Configuration & Customization

- **[Configuration](Configuration)** - Settings, environment variables, and customization options
- **[Advanced Workflows](Advanced-Workflows)** - Power user techniques and patterns

## Reference

- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Development](Development)** - Building from source, testing, contributing

## Quick Command Reference

| Command | Description |
|---------|-------------|
| `bkmr add <url> <tags>` | Add a bookmark |
| `bkmr search <query>` | Full-text search |
| `bkmr search --fzf` | Interactive fuzzy search |
| `bkmr hsearch <query>` | Hybrid search (FTS + semantic with RRF) |
| `bkmr sem-search <query>` | Semantic search (local, offline) |
| `bkmr open <id>` | Open/execute bookmark |
| `bkmr edit <id>` | Edit bookmark (smart editing) |
| `bkmr update <id>` | Update tags or custom opener |
| `bkmr show <id>` | Show bookmark details |
| `bkmr delete <id>` | Delete bookmark |
| `bkmr tags` | List all tags |
| `bkmr import-files <path>` | Import files with frontmatter |
| `bkmr info` | Show config and embedding status |
| `bkmr load-json <file>` | Import bookmarks from JSON array |
| `bkmr lsp` | Start LSP server for editor integration |
| `bkmr completion <shell>` | Generate shell completions |

For complete command reference, see [Basic Usage](Basic-Usage).

## External Resources

- [GitHub Repository](https://github.com/sysid/bkmr)
- [Neovim Plugin](https://github.com/sysid/bkmr-nvim)
- [IntelliJ Plugin](https://github.com/sysid/bkmr-intellij-plugin)
- [Crates.io](https://crates.io/crates/bkmr)
