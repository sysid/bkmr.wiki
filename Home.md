# bkmr Documentation

Welcome to the complete bkmr documentation. bkmr is a fast, feature-rich CLI tool for bookmark and snippet management with powerful search and execution capabilities.

## Getting Started

New to bkmr? Start here:

1. **[Quick Start](./Quick-Start.md)** - Get productive in 5 minutes
2. **[Installation](./Installation.md)** - Install bkmr on your system
3. **[Core Concepts](./Core-Concepts.md)** - Understand bookmarks, tags, and content types
4. **[Basic Usage](./Basic-Usage.md)** - Learn common commands and workflows

## Features

### Content Management
- **[Content Types](./Content-Types.md)** - URLs, snippets, shell scripts, markdown, environment variables
- **[File Import & Editing](./File-Import-and-Editing.md)** - Import files with frontmatter and smart editing
- **[Template Interpolation](./Template-Interpolation.md)** - Dynamic content with Jinja2 templates

### Search & Discovery
- **[Search and Discovery](./Search-and-Discovery.md)** - Full-text search, tags, fuzzy finding
- **[Semantic Search](./Semantic-Search.md)** - AI-powered search with OpenAI embeddings

### Shell Integration
- **[Shell Scripts](./Shell-Scripts.md)** - Execute scripts with arguments and create shell stubs

### Editor Integration
- **[Editor Integration](./Editor-Integration.md)** - LSP server, Neovim plugin, IntelliJ plugin

## Configuration & Customization

- **[Configuration](./Configuration.md)** - Settings, environment variables, and customization options
- **[Advanced Workflows](./Advanced-Workflows.md)** - Power user techniques and patterns

## Reference

- **[Troubleshooting](./Troubleshooting.md)** - Common issues and solutions
- **[Development](./Development.md)** - Building from source, testing, contributing

## Quick Command Reference

| Command | Description |
|---------|-------------|
| `bkmr add <url> <tags>` | Add a bookmark |
| `bkmr search <query>` | Search bookmarks |
| `bkmr search --fzf` | Interactive fuzzy search |
| `bkmr open <id>` | Open/execute bookmark |
| `bkmr edit <id>` | Edit bookmark (smart editing) |
| `bkmr tags` | List all tags |

For complete command reference, see [Basic Usage](./Basic-Usage.md).

## External Resources

- [GitHub Repository](https://github.com/sysid/bkmr)
- [Neovim Plugin](https://github.com/sysid/bkmr-nvim)
- [IntelliJ Plugin](https://github.com/sysid/bkmr-intellij-plugin)
- [Crates.io](https://crates.io/crates/bkmr)
