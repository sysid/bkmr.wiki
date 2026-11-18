# Troubleshooting

This guide covers common issues and their solutions when using bkmr.

## Installation Issues

### Binary Not Found After Install

**Problem:** `bkmr: command not found` after installation

**Solutions:**

1. **Cargo Install Path Not in PATH:**
```bash
# Add to ~/.bashrc or ~/.zshrc
export PATH="$HOME/.cargo/bin:$PATH"

# Reload shell
source ~/.bashrc  # or source ~/.zshrc

# Verify
which bkmr
```

2. **pip/pipx Install Path:**
```bash
# Check pip install location
pip show bkmr | grep Location

# Add to PATH if needed
export PATH="$HOME/.local/bin:$PATH"
```

3. **Brew Install:**
```bash
# Verify brew installation
brew list | grep bkmr

# Reinstall if needed
brew reinstall bkmr
```

### Version Check

```bash
# Verify installation
bkmr --version

# Should show: bkmr x.x.x
```

## Database Issues

### Database Not Found

**Problem:** `Error: Database not found at ~/.config/bkmr/bkmr.db`

**Solutions:**

1. **Create Database:**
```bash
# Create at default location
bkmr create-db ~/.config/bkmr/bkmr.db

# Or create at custom location
bkmr create-db ~/custom/path/bkmr.db
export BKMR_DB_URL=~/custom/path/bkmr.db
```

2. **Check Environment Variable:**
```bash
# Verify database path
echo $BKMR_DB_URL

# Set if not configured
export BKMR_DB_URL="$HOME/.config/bkmr/bkmr.db"

# Add to shell profile for persistence
echo 'export BKMR_DB_URL="$HOME/.config/bkmr/bkmr.db"' >> ~/.bashrc
```

3. **Check File Permissions:**
```bash
# Verify file exists and is readable
ls -la ~/.config/bkmr/bkmr.db

# Fix permissions if needed
chmod 644 ~/.config/bkmr/bkmr.db
```

### Database Corruption

**Problem:** Database file corrupted or damaged

**Solution:**

**If you have backups:**
```bash
# Check for automatic migration backups
ls -la ~/.config/bkmr/bkmr_backup_*.db

# Restore from backup
cp ~/.config/bkmr/bkmr_backup_20250412.db ~/.config/bkmr/bkmr.db
```

**If no backups exist:**
```bash
# Create new database
bkmr create-db ~/.config/bkmr/bkmr_new.db

# Use new database
export BKMR_DB_URL=~/.config/bkmr/bkmr_new.db

# Re-import content if possible
```

### Database Lock Errors

**Problem:** `Error: database is locked`

**Solutions:**

1. **Close other bkmr instances:**
```bash
# Check for running bkmr processes
ps aux | grep bkmr

# Kill if stuck
pkill bkmr
```

2. **Check for stale locks:**
```bash
# Remove SQLite lock files if they exist
rm -f ~/.config/bkmr/bkmr.db-shm
rm -f ~/.config/bkmr/bkmr.db-wal
```

## Search Issues

### No Results Found

**Problem:** Search returns no results when content exists

**Troubleshooting:**

1. **Check spelling:**
```bash
# Try different spellings
bkmr search "docker"
bkmr search "dokcer"  # typo

# Use wildcard
bkmr search "dock*"
```

2. **Verify content exists:**
```bash
# List all bookmarks
bkmr search ""

# Check specific tags
bkmr tags
bkmr search -t python
```

3. **Test full-text search:**
```bash
# Try different search patterns
bkmr search "python"              # Simple term
bkmr search "python async"        # Multiple terms
bkmr search "python OR rust"      # Boolean
bkmr search "\"async await\""     # Exact phrase
```

4. **Try fuzzy finder:**
```bash
# Fuzzy finder is more forgiving
bkmr search --fzf
```

### Tag Filtering Not Working

**Problem:** Tag filters don't return expected results

**Debugging:**

1. **Verify tag exists:**
```bash
# List all tags
bkmr tags

# Check if bookmark has expected tags
bkmr show <id>
```

2. **Check tag filter syntax:**
```bash
# Correct syntax
bkmr search -t python,async      # AND (must have both tags)
bkmr search -n python,rust        # OR (must have any of these)
bkmr search -N deprecated         # Exclude if has ANY of these

# Common mistakes
bkmr search --tags python async   # Wrong: space-separated
bkmr search -t python async       # Wrong: 'async' treated as search term
```

3. **System tags case-sensitive:**
```bash
# Correct
bkmr search -t _snip_

# Wrong
bkmr search -t _Snip_
bkmr search -t SNIP
```

### FZF Not Working

**Problem:** `bkmr search --fzf` fails or doesn't show interface

**Solutions:**

1. **Install fzf:**
```bash
# macOS
brew install fzf

# Linux (Debian/Ubuntu)
sudo apt install fzf

# Linux (Arch)
sudo pacman -S fzf

# Verify installation
which fzf
fzf --version
```

2. **Test fzf directly:**
```bash
# Test fzf works
echo -e "line1\nline2\nline3" | fzf
```

3. **Check BKMR_FZF_OPTS:**
```bash
# Verify environment variable
echo $BKMR_FZF_OPTS

# Test without custom options
unset BKMR_FZF_OPTS
bkmr search --fzf
```

4. **Use skim alternative:**
```bash
# bkmr uses skim internally, which is fzf-compatible
# If issues persist, check skim functionality
```

## Content Type Issues

### System Tags Not Working

**Problem:** Content not behaving with expected action (copy, open, execute)

**Debugging:**

1. **Verify system tag:**
```bash
# Check bookmark has correct system tag (tags are in the first line, in brackets)
bkmr show <id> | head -1

# Should include: _snip_, _shell_, _md_, _env_, _imported_, or _mem_
```

2. **Add missing system tag:**
```bash
# Add system tag if missing
bkmr update -t _snip_ <id>        # For snippets
bkmr update -t _shell_ <id>       # For shell scripts
bkmr update -t _md_ <id>          # For markdown
bkmr update -t _env_ <id>         # For environment variables
```

3. **Test action manually:**
```bash
# Test open action
bkmr open <id>

# Enable debug logging
bkmr -d open <id>
bkmr -d -d open <id>  # More verbose
```

### Several System Tags on a Bookmark

**Problem:** A write fails with `Bookmark may have at most one system tag, found: ...`

Either the change would add a second system tag, or the bookmark already has two because an older version stored it that way. Such a bookmark can still be opened, but other changes fail until the extra tag is removed.

```bash
# Remove the tag that does not apply
bkmr update -n _md_ <id>

# Find all affected bookmarks (query from the bkmr repository)
sqlite3 "$BKMR_DB_URL" < sql/find_systemtag_violation.sql
```

### Clipboard Issues

**Problem:** Content not copying to clipboard

**Background:** On Linux, clipboard data is process-owned. If bkmr exits immediately, the content is lost. bkmr delegates to external tools that fork into the background and manage clipboard ownership correctly.

**Solutions:**

**macOS:**
```bash
# Uses arboard library - no external tools needed
# Verify system clipboard works
echo "test" | pbcopy
pbpaste
```

**Linux (X11):**
```bash
# bkmr tries xclip first, falls back to xsel if not found
# Install one of them:
sudo apt install xclip      # Debian/Ubuntu (preferred)
sudo apt install xsel       # Alternative
sudo pacman -S xclip        # Arch
sudo pacman -S xsel         # Arch alternative

# Test xclip
echo "test" | xclip -selection clipboard
xclip -o -selection clipboard

# Test xsel
echo "test" | xsel --clipboard --input
xsel --clipboard --output
```

**Linux (Wayland):**
```bash
# Verify you're on Wayland
echo $WAYLAND_DISPLAY  # Should be set (e.g., "wayland-0")

# Install wl-clipboard
sudo apt install wl-clipboard      # Debian/Ubuntu
sudo pacman -S wl-clipboard        # Arch

# Test wl-clipboard
echo "test" | wl-copy
wl-paste
```

**Debug Clipboard Detection:**
```bash
# bkmr auto-detects Wayland vs X11 via WAYLAND_DISPLAY
# Use debug logging to see which tool is used (-dd; bkmr ignores RUST_LOG):
bkmr -dd open <id> 2>&1 | grep -i clipboard

# Expected output examples:
# "Wayland detected, using wl-copy"
# "X11 detected, using X11 clipboard tools"
# "Attempting clipboard copy with xclip"
# "xclip not found, falling back to xsel"
# "Successfully copied N bytes to clipboard"
```

**Common Errors:**
| Error Message | Solution |
|---------------|----------|
| "wl-copy not found" | Install `wl-clipboard` package |
| "No X11 clipboard tool found" | Install `xclip` or `xsel` |
| "xclip failed with status" | Check if X11 display is accessible |

## Shell Script Issues

### Scripts Not Executing

**Problem:** Shell scripts don't execute when opened

**Debugging:**

1. **Verify system tag:**
```bash
# Check bookmark has _shell_ tag
bkmr show <id> | grep "_shell_"
```

2. **Check interactive mode:**
```bash
# Test direct execution
bkmr open --no-edit <id>

# Check configuration
echo $BKMR_SHELL_INTERACTIVE

# Disable interactive mode temporarily
BKMR_SHELL_INTERACTIVE=false bkmr open <id>
```

3. **Test script directly:**
```bash
# Extract script content
bkmr show <id>

# Copy content and test in shell manually
```

4. **Check for errors:**
```bash
# Enable debug logging (-dd; bkmr ignores RUST_LOG)
bkmr -dd open <id>
```

### Interactive Editor Not Appearing

**Problem:** Expected interactive editing but script executes directly

**Solutions:**

1. **Check configuration:**
```bash
# Verify interactive mode enabled
echo $BKMR_SHELL_INTERACTIVE  # Should be "true" or unset

# In config.toml
cat ~/.config/bkmr/config.toml | grep -A 1 "shell_opts"
# Should show: interactive = true
```

2. **Manually enable:**
```bash
# Via environment variable
export BKMR_SHELL_INTERACTIVE=true

# Or in config.toml
[shell_opts]
interactive = true
```

### Editor Fails Inside `source <(...)`

**Problem:** With `source <(bkmr edit 1)`, vim warns `Output is not to a terminal` and draws nothing on screen, and after you quit the shell reports `command not found` errors

**Cause:** vim's stdout is the pipe being sourced, so the shell tries to run its screen output as commands.

**Solution:** Run the command directly:
```bash
bkmr edit 1
```

### Shell Function Stubs Not Working

**Problem:** Generated functions not available or not executing

**Debugging:**

1. **Verify stub generation:**
```bash
# Test stub generation
bkmr search --shell-stubs

# Should output function definitions
```

2. **Check if sourced:**
```bash
# Verify functions are loaded
declare -F | grep backup
declare -F | grep deploy

# Re-source if needed
source <(bkmr search --shell-stubs)
```

3. **Check for name conflicts:**
```bash
# Check if function name conflicts with existing command
type backup-database

# If conflict, use namespacing: prefix the function names and their export
bkmr search --shell-stubs \
  | sed -E 's/^function ([A-Za-z0-9_-]+) /function bkmr_\1 /; s/export -f /export -f bkmr_/' \
  > ~/.config/bkmr/functions.sh
source ~/.config/bkmr/functions.sh
```

4. **Verify bookmark has _shell_ tag:**
```bash
# Only bookmarks with _shell_ tag generate stubs
bkmr search -t _shell_ --json | jq length
```

## Template Interpolation Issues

### Templates Not Rendering

**Problem:** Templates show raw syntax instead of resolved values

**Debugging:**

1. **Check where interpolation occurs:**
```bash
# Search results: Requires --interpolate flag
bkmr search --interpolate "backup"

# FZF mode: Automatic
bkmr search --fzf "backup"

# Open action: Automatic
bkmr open <id>
```

2. **Verify template syntax:**
```bash
# Correct syntax
{{ current_date }}
{{ env("HOME") }}
{{ "hostname" | shell }}

# Check for typos
{{ current_date }}      # Correct
{{ currentdate }}       # Wrong
{{ current_date) }}     # Wrong: mismatched braces
```

3. **Test incrementally:**
```bash
# Start simple
bkmr add "{{ current_date }}" test,_snip_ --title "Test"

# Test rendering
bkmr search --interpolate "Test"
bkmr open <id>  # Should copy resolved date
```

4. **Check logs:**
```bash
# Enable debug logging (-dd; bkmr ignores RUST_LOG)
bkmr -dd open <id> 2>&1 | grep -i template
```

### Environment Variables Not Expanding

**Problem:** `{{ env("VAR") }}` not resolving

**Solutions:**

1. **Verify variable exists:**
```bash
# Check environment variable
echo $VARIABLE_NAME

# Set if missing
export VARIABLE_NAME="value"
```

2. **Use fallback values:**
```bash
# Always provide defaults
{{ env("API_KEY", "default-key") }}
{{ env("ENVIRONMENT", "development") }}
```

3. **Check variable name:**
```bash
# Correct
{{ env("HOME") }}

# Wrong
{{ env($HOME) }}      # Don't use $
{{ env("home") }}     # Case-sensitive
```

### Shell Commands Not Executing

**Problem:** `{{ "command" | shell }}` returns empty or errors

**Solutions:**

1. **Test command directly:**
```bash
# Verify command works
git branch --show-current
hostname
```

2. **Check command in PATH:**
```bash
# Verify command exists
which git
which hostname
```

3. **Use full paths if needed:**
```bash
# Relative path might fail
{{ "git" | shell }}

# Use full path
{{ "/usr/bin/git branch --show-current" | shell }}
```

4. **Add error handling:**
```bash
# Use fallbacks
{{ "git branch --show-current || echo 'no-git'" | shell }}
```

### Template Syntax Conflicts

**Problem:** Scripts with Go templates (GitHub CLI, Docker, Helm) fail

**Solution - Use Dynamic Construction:**
```bash
# Problem: This fails
gh run list --template '{{range .}}{{.name}}{{end}}'

# Solution: Construct template dynamically
OPEN_BRACE='{'
CLOSE_BRACE='}'
TEMPLATE="${OPEN_BRACE}${OPEN_BRACE}range .${CLOSE_BRACE}${CLOSE_BRACE}..."
gh run list --template "$TEMPLATE"
```

**Tools with Known Conflicts:**
- GitHub CLI (`gh`)
- Docker Compose
- Helm charts
- Kubernetes manifests
- Terraform

See [Template Interpolation](./Template-Interpolation.md#troubleshooting-template-syntax-conflicts) for detailed solutions.

## File Import Issues

### Import Fails

**Problem:** `bkmr import-files` fails with errors

**Debugging:**

1. **Check file exists:**
```bash
# Verify file path
ls -la ~/scripts/backup.sh

# Check permissions
ls -la ~/scripts/
```

2. **Verify frontmatter syntax:**
```bash
# YAML frontmatter
---
name: "Script Name"
tags: ["tag1", "tag2"]
---

# Hash-style frontmatter
# name: Script Name
# tags: tag1, tag2
```

3. **Test with dry-run:**
```bash
# Preview what would be imported
bkmr import-files ~/scripts/ --dry-run

# Check for errors in output
```

4. **Enable debug logging:**
```bash
# See detailed import process (-dd; bkmr ignores RUST_LOG)
bkmr -dd import-files ~/scripts/
```

### Base Path Not Found

**Problem:** `Error: Base path 'SCRIPTS_HOME' not found in configuration`

**Solution:**

1. **Add to config.toml:**
```bash
# Edit config
vim ~/.config/bkmr/config.toml

# Add base path section
[base_paths]
SCRIPTS_HOME = "$HOME/scripts"
DOCS_HOME = "$HOME/documents"
```

2. **Verify configuration:**
```bash
# Generate default config to see format
bkmr --generate-config | grep -A 5 "base_paths"

# Check current config
cat ~/.config/bkmr/config.toml | grep -A 5 "base_paths"
```

### Smart Editing Opens Wrong File

**Problem:** `bkmr edit <id>` opens wrong file or fails to open source file

**Debugging:**

1. **Check if file-imported:**
```bash
# Verify bookmark has file_path
bkmr show <id> | grep -i "file"
```

2. **Verify source file exists:**
```bash
# Check file path
bkmr show <id>

# Test if file exists (resolve base paths manually)
ls -la ~/scripts/backup.sh
```

3. **Force database editing:**
```bash
# Edit database content instead of source file
bkmr edit <id> --force-db
```

4. **Check $EDITOR:**
```bash
# Verify editor is configured
echo $EDITOR

# Set if missing
export EDITOR=vim  # or nano, code, etc.
```

## LSP Integration Issues

### No Completions Appearing

**Problem:** LSP snippets not showing in editor

**Debugging:**

1. **Verify snippets exist:**
```bash
# Check for snippets
bkmr search -t _snip_

# Check language-specific
bkmr search -t _snip_,rust
```

2. **Test LSP server** (from a bkmr checkout; raw JSON piped with `echo` lacks the
   `Content-Length` header and only returns a `Parse error`):
```bash
scripts/test/lsp_probe.py capabilities
```

3. **Check bkmr version:**
```bash
# LSP requires 4.31.0+
bkmr --version
```

4. **Verify editor configuration:**
```bash
# Neovim
:LspInfo  # Check if bkmr_lsp attached

# VS Code
# Check Output → Language Server logs
```

### Snippets Not Filtered by Language

**Problem:** All snippets appear regardless of file type

**Solutions:**

1. **Tag snippets with language:**
```bash
# Ensure language tags exist
bkmr update -t rust <id>
bkmr update -t python <id>
```

2. **Verify file type detection:**
```bash
# In Neovim
:set filetype?

# Should match language ID (python, rust, javascript)
```

3. **Test language filtering** (from a bkmr checkout):
```bash
scripts/test/lsp_probe.py complete rust
scripts/test/lsp_probe.py list rust
```

### LSP Server Does Not Start

**Problem:** The editor reports that the server failed to start or exited

Run any command in a terminal to see the error, for example `bkmr info`. The most common cause is an [invalid config file](#invalid-config-file).

### LSP Server Crashes

**Problem:** LSP server stops responding

**Debugging:**

1. **Enable debug logging:**
```bash
# Start LSP with debug output (-d=info, -dd=debug, -ddd=trace).
# Note: bkmr ignores RUST_LOG — verbosity comes only from the -d flag count.
bkmr -dd lsp 2>/tmp/bkmr-lsp.log

# Watch logs
tail -f /tmp/bkmr-lsp.log
```

> When launched by Neovim the server's stderr is captured by the LSP client
> rather than this redirect — read it with `:LspLog`.

2. **Check for database issues:**
```bash
# Verify database accessible
ls -la $BKMR_DB_URL

# Test database operations
bkmr search ""
```

3. **Restart LSP server:**
```bash
# Stop current instance
pkill -f "bkmr lsp"

# Restart from editor
# Neovim: :LspRestart
```

## Configuration Issues

### Invalid Config File

**Problem:** bkmr exits with code 64 and `Invalid config file` or `Cannot read config file`. An editor may only report that the LSP server failed to start.

bkmr stops instead of falling back to the defaults, which would silently open another database. The message names the file and the line.

Common mistakes:

```toml
[fzf_opts]
height = "70%"     # Correct: quoted string
# height = 70%     # Wrong: not quoted

[shell_opts]
interactive = true # Correct: boolean
# interactive = "true"  # Wrong: string

[embeddings.policy]
_snip_ = "off"     # Correct: on, off or always
# _snip_ = "offf"  # Wrong: unknown mode
# _snipp_ = "off"  # Wrong: unknown key
```

To start over, move the file aside, generate a new one and copy your settings back, including `db_url` if you set it:

```bash
mv ~/.config/bkmr/config.toml ~/.config/bkmr/config.toml.bak
bkmr --generate-config > ~/.config/bkmr/config.toml
```

### Config File Not Applied

**Problem:** No error, but settings have no effect

1. **Check which file is used:** `bkmr info` prints the config file, its source and the database.
2. **Check for overrides:** `--db` and environment variables such as `BKMR_DB_URL` take precedence over the file.
3. **Check the path:** a file given with `--config` that does not exist only logs a warning, and bkmr continues with the regular config lookup.

### Environment Variables Not Working

**Problem:** Environment variables not recognized

**Solutions:**

1. **Verify variables are exported:**
```bash
# Check if set
echo $BKMR_DB_URL
echo $BKMR_FZF_OPTS

# Check if exported
export | grep BKMR
```

2. **Add to shell profile:**
```bash
# ~/.bashrc or ~/.zshrc
export BKMR_DB_URL="$HOME/.config/bkmr/bkmr.db"
export BKMR_SHELL_INTERACTIVE="true"

# Reload shell
source ~/.bashrc
```

3. **Test precedence:**
```bash
# Environment variables override config.toml
BKMR_DB_URL=/tmp/test.db bkmr search ""
```

## Database Reset and Recovery

Sometimes you need to reset your database and recreate it with current data.

### Complete Database Reset

**Process:**

1. **Export existing data (if applicable):**
```bash
# Export to JSON
bkmr search --json "" > backup.json

# Note: CSV export requires custom scripts
```

2. **Create fresh database:**
```bash
# Create new database
bkmr create-db ~/.config/bkmr/bkmr_new.db

# Switch to new database
mv ~/.config/bkmr/bkmr.db ~/.config/bkmr/bkmr_old.db
mv ~/.config/bkmr/bkmr_new.db ~/.config/bkmr/bkmr.db
```

3. **Re-import content:**
```bash
# Import files
bkmr import-files ~/scripts/ --base-path SCRIPTS_HOME

# Manually add critical bookmarks
# Or write script to parse backup.json and re-add
```

4. **Recreate embeddings (if using semantic search):**
```bash
# Enable embedding on existing bookmarks
bkmr update <id> --embed

# Backfill embeddings (local, no API keys needed)
bkmr backfill

# Force regenerate all embeddings (e.g., after model change)
bkmr backfill --force
```

### Backup Best Practices

**Automated Backups:**
```bash
# Add to crontab for daily backups
backup-bkmr() {
    local backup_dir="$HOME/backups/bkmr"
    local date=$(date +%Y%m%d)
    mkdir -p "$backup_dir"
    cp ~/.config/bkmr/bkmr.db "$backup_dir/bkmr-$date.db"

    # Keep only last 30 days
    find "$backup_dir" -name "bkmr-*.db" -mtime +30 -delete
}

# Run daily at 2 AM
# Crontab: 0 2 * * * /path/to/backup-bkmr
```

## Debug Mode

### Enabling Debug Output

**Basic debugging:**
```bash
# Single debug flag
bkmr -d search "test"

# Double debug flag (more verbose)
bkmr -d -d search "test"

# Maximum verbosity (bkmr ignores RUST_LOG; level comes from the -d count)
bkmr -dd search "test"          # debug
bkmr -ddd search "test"         # trace (very verbose)
```

**Redirect debug output:**
```bash
# Save to file for analysis
bkmr -dd search "test" 2>/tmp/bkmr-debug.log

# View log
cat /tmp/bkmr-debug.log
```

### Common Debug Patterns

**Test specific components:**
```bash
# Search debugging
bkmr -dd search "test" 2>&1 | grep -i "search"

# Action debugging
bkmr -dd open <id> 2>&1 | grep -i "action"

# Template debugging
bkmr -dd open <id> 2>&1 | grep -i "template"
```

## Exit Codes

Scripts can use these exit codes. `bkmr --help` lists them too, and `delete`, `restore`, `backfill`, `import-files` and `skill install` explain theirs in their own `--help`.

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | The command was valid, but the operation failed, e.g. an unknown ID in `delete` or `verify` |
| 64 | Usage error: invalid arguments or an invalid config file |
| 65 | Duplicate: `import-files` without `--update`, or `skill install` onto an existing skill without `--force` |
| 130 | A confirmation was declined, or `delete` found no input on stdin (use `--yes`) |

## Getting Help

If you're still experiencing issues:

1. **Check version:**
```bash
bkmr --version
# Ensure you're using latest version
```

2. **Search existing issues:**
- GitHub Issues: https://github.com/sysid/bkmr/issues
- Wiki: https://github.com/sysid/bkmr/wiki

3. **Create bug report with:**
- bkmr version
- Operating system
- Steps to reproduce
- Debug logs (from `bkmr -dd`)
- Configuration files (sanitized)

4. **Community support:**
- GitHub Discussions
- Issue tracker with `question` label

## Related Pages

- **[Getting Started](Getting-Started)** — Installation
- **[Configuration](Configuration)** — Configuration details
- **[Basic Usage](Basic-Usage)** — Common usage patterns
- **[Content Types](Content-Types)** — Content types, shell scripts, file import
- **[Search and Discovery](Search-and-Discovery)** — Search issues
- **[Template Interpolation](Template-Interpolation)** — Template issues
- **[Editor Integration](Editor-Integration)** — LSP troubleshooting
