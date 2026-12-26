# Content Types and Actions

bkmr handles different content types with intelligent, context-aware actions. When you run `bkmr open`, the system tag determines what happens.

## Content Type Overview

| Type | System Tag | Action | Use Case |
|------|------------|--------|----------|
| URLs | (none) | Open in browser | Web bookmarks, documentation links |
| Code Snippets | `_snip_` | Copy to clipboard | Reusable code fragments |
| Shell Scripts | `_shell_` | Interactive edit + execute | Automation, commands |
| Markdown | `_md_` | Render in browser with TOC | Documentation, notes |
| Environment Variables | `_env_` | Print for sourcing | Environment setup |
| Text Documents | `_imported_` | Copy to clipboard | Plain text content |
| Agent Memory | `_mem_` | Display content to stdout | AI agent memory bookmarks |

## URLs and Web Resources

**Default Action:** Open in default browser

```bash
# Simple URL
bkmr add https://github.com/sysid/bkmr rust,cli

# Dynamic URL with template interpolation
bkmr add "https://api.example.com/daily/{{ current_date | strftime('%Y-%m-%d') }}" api,reports
```

Automatic metadata extraction (title, description). Supports any URL scheme.

### Custom Openers

Override the default open behavior per bookmark:

```bash
# Add with custom opener
bkmr add https://docs.rust-lang.org rust,docs --open-with "firefox"

# Update existing bookmark
bkmr update 42 --open-with "chromium --profile-directory=Work"

# Clear custom opener
bkmr update 42 --open-with ""
```

The opener command is executed via shell with the URL as `$1`. Supports path expansion (`~`, `$HOME`). Only applies to URLs and local files (not `_md_`, `_shell_`, `_snip_`, `_env_`).

## Code Snippets (`_snip_`)

**Default Action:** Copy to clipboard

```bash
# JavaScript snippet
bkmr add "const user = { name: 'John', role: 'admin' };" javascript --type snip

# SQL query
bkmr add "SELECT * FROM users WHERE created_at > NOW() - INTERVAL 7 DAY;" sql --type snip
```

Snippets are accessible directly in your editor via the built-in LSP server. See [Editor Integration](Editor-Integration).

## Shell Scripts (`_shell_`)

**Default Action:** Interactive editor then execute

```bash
# Add a shell script (editor opens for content)
bkmr add "" deploy,production,_shell_ --title "deploy-production"

# Or with inline content
bkmr add "#!/bin/bash\nssh server 'cd /app && git pull && systemctl restart app'" deploy --type shell
```

### Execution Modes

**Interactive (default):** Presents editor before execution — review, modify, add parameters:
```bash
bkmr open 123   # Opens editor with script content
```

**Direct execution:** Skip the editor:
```bash
bkmr open --no-edit 123
```

**With arguments:** Pass arguments via `--` separator, with or without the editor:
```bash
bkmr open --no-edit 123 -- --env production --dry-run
# In your script: $1=--env, $2=production, $3=--dry-run
```

### Interactive Editor Features

- Pre-filled with script content
- Vim or Emacs bindings (auto-detected from shell config)
- Command history saved to `~/.config/bkmr/shell_history.txt`
- Press Enter to execute, Ctrl-C to cancel

### Shell Function Stubs

Transform bookmarked scripts into callable shell functions:

```bash
# View all generated function stubs
bkmr search --shell-stubs

# Example output:
# function backup-database { command bkmr open --no-edit 123 -- "$@"; }
# if [ -n "${BASH_VERSION-}" ]; then builtin export -f backup-database; fi
# function deploy-app { command bkmr open --no-edit 124 -- "$@"; }
# if [ -n "${BASH_VERSION-}" ]; then builtin export -f deploy-app; fi
```

The function name comes from the bookmark title. Bash also exports the functions to child
processes; zsh only defines them. Two bookmarks with the same title produce the same function
name, and the later one wins. A title that names an existing command, builtin or alias (`cd`,
`export`, `ll`) still sources cleanly, but the function then shadows it in your shell.

**Dynamic loading** (always fresh, recommended):
```bash
# Add to ~/.bashrc or ~/.zshrc
source <(bkmr search --shell-stubs)
```

**Static caching** (faster startup):
```bash
bkmr search --shell-stubs > ~/.config/bkmr/shell-functions.sh
source ~/.config/bkmr/shell-functions.sh
```

**Selective loading by tag:**
```bash
source <(bkmr search --tags _shell_,production --shell-stubs)
```

### Shell History Integration

When bkmr executes a script, the command doesn't appear in shell history (child processes can't modify parent shell history). The `--stdout` flag solves this:

**Command-line buffer (recommended)** — places command on your prompt for review:

```bash
# Bash: bind to Ctrl+B
_bkmr_widget() {
    local raw output
    raw=$(bkmr search --stdout --fzf --fzf-style enhanced \
        --Ntags-prefix _imported_,prompt --ntags-prefix _snip_,_shell_ 2>/dev/null) || return
    output=$(printf '%s' "$raw" | perl -pe 's/\e\[[0-9;?]*[ -\/]*[@-~]//g')
    [[ -n $output ]] || return
    READLINE_LINE=$output
    READLINE_POINT=${#READLINE_LINE}
}
bind -x '"\C-b": _bkmr_widget'

# Zsh: bind to Ctrl+B
_bkmr_widget() {
    local output
    output=$(bkmr search --fzf --stdout 2>/dev/null)
    if [[ -n "$output" ]]; then LBUFFER="$output"; zle redisplay; fi
}
zle -N _bkmr_widget
bindkey '^b' _bkmr_widget
```

### Shell Script Configuration

```bash
# Disable interactive mode globally
export BKMR_SHELL_INTERACTIVE=false

# Or in ~/.config/bkmr/config.toml
[shell_opts]
interactive = false
```

## Markdown Documents (`_md_`)

**Default Action:** Render HTML with interactive Table of Contents and open in browser

```bash
# Inline markdown
bkmr add "# Project Notes\n\n## Tasks\n- [ ] Complete docs" notes --type md

# Reference to markdown file
bkmr add "~/documents/project-specs.md" specifications --type md
```

**Features:**
- Interactive TOC sidebar with hierarchical navigation (H1-H3)
- Footer with bookmark metadata: ID, tags, created, updated, last accessed, access count, source file (not shown for `bkmr open --file`)
- Syntax highlighting, MathJax for LaTeX formulas
- Mermaid diagrams from ` ```mermaid ` code blocks (loaded from a CDN; offline the page shows the diagram source)
- Dark mode support (inherits system theme)
- No template processing (avoids conflicts with markdown `{%}` syntax)

### Direct File Viewing

View markdown files without storing as bookmarks:

```bash
bkmr open --file README.md
bkmr open --file ~/docs/project-notes.md
```

### Images in Notes

Images live in the database, next to the notes that show them: one file to back up, no broken links. A note references an image by the sha256 of its bytes:

```bash
ref=$(bkmr blob put shot.webp)          # prints bkmr-blob:<sha256>, nothing else on stdout
cat shot.png | bkmr blob put -          # or read the image from stdin
bkmr add "## Before\n![]($a)\n## After\n![]($b)" aws --title "ALB 404" -t md --no-web
bkmr blob get "$ref" > copy.webp        # bare sha or full reference; bytes unchanged
bkmr blob list | head -5                # the five largest images
```

- `bkmr open` writes each referenced image next to the rendered page and shows it where its reference stands. A note may reference any number of images, the same one more than once.
- Accepted: PNG, JPEG, GIF and WebP, recognized by their leading bytes, up to `[blobs] max_size` (64 KiB by default, see [Configuration](Configuration#image-size-limit)). SVG is refused: the page is a local file, and an SVG can carry script. Storing the same bytes again returns the same reference.
- bkmr only stores and returns bytes. Capturing, scaling and converting is the caller's job; see [Screenshot Notes from the Clipboard](Advanced-Workflows#screenshot-notes-from-the-clipboard-macos).
- Every write of a bookmark's content (add, edit, update, import, restore) is refused if it references an image that is not stored, naming the sha.
- The reference stays in the text, so full-text search finds every note using an image: `bkmr search <sha>`. Embeddings leave it out.

**Lifecycle:** an image stays stored as long as any bookmark or saved [history](Basic-Usage#history-and-undo) state references it, and goes with the last one. An image no note has referenced yet (stored with `blob put`, note still to be written) is kept for a day, so other commands in between do not remove it; after that, the next removal of a bookmark or saved state deletes it.

| Action | Image |
|---|---|
| `bkmr delete <id>` | kept while the saved delete state can undo it |
| history trimmed past the last state that references it | deleted |
| `bkmr delete --force <id>` | deleted, and its bytes scrubbed from the database file |
| edit that removes the image | kept until that saved state is trimmed |
| image shared by two notes, one deleted for good | kept |

`bkmr info` shows where the stored images stand:

```
Images:
  Stored: 12 (540.2 KB), at most 64.0 KB each ([blobs] max_size)
  Types: image/webp 11 (512.0 KB), image/png 1 (28.2 KB)
  Referenced by bookmarks: 10, only by saved states: 1, by nothing yet: 1
  Bookmarks with images: 8
```

"Only by saved states" are kept for undo; "by nothing yet" are images stored with `blob put` whose note is not written, removed after a day as described above.

`bkmr blob list` shows the single images, largest first, one tab-separated line each: size in bytes, MIME type, time stored (UTC) and sha256. To find the notes that show the largest one:

```bash
bkmr search "$(bkmr blob list | head -1 | cut -f4)"
```

The size is that of the image file, the number `[blobs] max_size` limits. The database file grows by slightly more, because SQLite stores whole pages, and it does not shrink when an image is deleted: the freed space is reused. `bkmr delete --force` also compacts the file.

**Limitations:**
- Only a bookmark's content counts. A `bkmr-blob:` reference in a description is plain text: it is not checked and keeps nothing alive.
- Images work only in content stored in bkmr. In a `_md_` bookmark whose content is a path to a `.md` file, references are not resolved: the page shows their alt text and bkmr warns on stderr. Only the stored content keeps an image alive and goes into a `--blobs` backup, so an image shown from a file would vanish later. `bkmr open --file note.md` is a preview, not a bookmark, and shows stored images: write a note in a file, check it, then add its content.
- `bkmr open` writes the images into a temporary directory next to the page and leaves them there for the browser. `bkmr delete --force` removes an image from the database, not these copies; the OS clears its temporary directory on its own schedule.
- If an image is missing at open time (database edited outside bkmr), the page shows its alt text and bkmr warns on stderr.

## Environment Variables (`_env_`)

**Default Action:** Print to stdout for shell sourcing

```bash
# Add environment variables
bkmr add "export DB_URL=postgres://localhost/dev\nexport API_KEY=dev_key" dev-env --type env

# Source them
eval "$(bkmr open 123)"
source <(bkmr open 123)
```

Supports template interpolation for dynamic values (timestamps, git branch, etc.).

## Text Documents (`_imported_`)

**Default Action:** Copy to clipboard

Primarily assigned automatically during file import. Can also be set manually:

```bash
bkmr add "Important reference content here" reference --type text
```

## Agent Memory (`_mem_`)

**Default Action:** Display content to stdout (no browser, no clipboard)

```bash
# Store an agent memory
bkmr add "The auth service uses JWT with 24h expiry" fact,auth \
  --title "Auth token config" -t mem --no-web

# Query memories
bkmr hsearch "authentication" -t _mem_ --json --np

# Open prints to stdout (machine-readable, no side effects)
bkmr open <id>
```

For comprehensive patterns including memory taxonomy, deduplication, and session workflows, see **[Agent Integration](Agent-Integration)**.

## File Import and Smart Editing

Keep files on disk (for git, your editor, direct execution) while making them searchable and manageable in bkmr.

### How It Works

```
bkmr edit <id>:
  file_path NOT NULL? → Open source file in $EDITOR, sync changes back
  file_path NULL?     → Open database content in template editor
```

### Frontmatter Requirement

Files must have frontmatter with at least a `name:` field:

**YAML frontmatter:**
```yaml
---
name: "Database Backup Script"
tags: ["database", "backup"]
type: "_shell_"
---
#!/bin/bash
pg_dump mydb > backup.sql
```

**Hash-style frontmatter** (stays executable):
```bash
#!/bin/bash
# name: Database Backup Script
# tags: database, backup
# type: _shell_

pg_dump mydb > backup.sql
```

| Field | Required | Description |
|-------|----------|-------------|
| `name` | **Yes** | Title for the bookmark |
| `tags` | No | Comma-separated or YAML list |
| `type` | No | System tag override: `_shell_`, `_md_`, `_snip_`, `_env_`, `_imported_` or `_mem_` |
| `description` | No | Additional context |

### File Type Auto-Detection

| Extension | System Tag | Default Action |
|-----------|------------|----------------|
| `.sh`, `.py` | `_shell_` | Interactive execution |
| `.md` | `_md_` | Render in browser |

Only these extensions are imported. Override the type with the `type:` frontmatter field. The
file decides the type: `import-files --update` and `bkmr edit` change a bookmark's type when
`type:` changes. An unknown `type:` (for example `snippet` instead of `_snip_`) stops the
import with an error naming the file, before anything is written.

### Import Commands

```bash
# Single file or directory (recursive, respects .gitignore)
bkmr import-files ~/scripts/backup.sh
bkmr import-files ~/scripts/

# With base paths for portability across machines
bkmr import-files ~/scripts/ --base-path SCRIPTS_HOME

# Update changed files (detects content/metadata/path changes via SHA-256)
bkmr import-files ~/scripts/ --base-path SCRIPTS_HOME --update

# Preview changes
bkmr import-files ~/scripts/ --base-path SCRIPTS_HOME --dry-run --update

# Remove bookmarks for deleted source files
bkmr import-files ~/scripts/ --delete-missing
```

Configure base paths in `~/.config/bkmr/config.toml`:
```toml
[base_paths]
SCRIPTS_HOME = "$HOME/scripts"
DOCS_HOME = "$HOME/documents"
```

File-imported bookmarks are visually distinct in FZF (file path + timestamp shown in magenta).

## File References

Any content type can reference local files:

```bash
bkmr add "~/docs/api-guide.md" documentation --type md
bkmr add "~/scripts/deploy.sh" automation --type shell
```

File content is loaded automatically. Path resolution supports `~` and environment variables. Embeddings update when files change.

## Template Interpolation

Most content types support Jinja2-style templates (except markdown):

```bash
{{ current_date | strftime('%Y-%m-%d') }}    # Date formatting
{{ env('HOME') }}                             # Environment variable
{{ "whoami" | shell }}                       # Shell command output
```

**For complete template documentation, see [Template Interpolation](Template-Interpolation).**

## Related Pages

- **[Template Interpolation](Template-Interpolation)** — Dynamic content
- **[Search and Discovery](Search-and-Discovery)** — Finding content
- **[Editor Integration](Editor-Integration)** — LSP integration for snippets
- **[Agent Integration](Agent-Integration)** — Agent memory patterns
- **[Configuration](Configuration)** — Content type configuration
