# Shell Scripts

bkmr provides powerful shell script management with interactive execution, argument passing, and direct shell integration.

## Overview

Shell scripts in bkmr are bookmarks with the `_shell_` system tag that execute in your terminal. They support:

- **Interactive editing** before execution (default)
- **Direct execution** with `--no-edit` flag
- **Argument passing** via `--` separator
- **Shell function stubs** for direct command-line access
- **Vim/Emacs bindings** in interactive mode
- **Command history** for reuse

## Execution Modes

### Interactive Mode (Default)

The default behavior presents an interactive editor before execution:

```bash
# Search and execute shell script
bkmr search --fzf -t _shell_

# Or open by ID
bkmr open 123
```

**Interactive editor features:**
- Pre-filled with script content
- Full editing capabilities (modify, add parameters, combine commands)
- Vim or Emacs bindings based on your shell configuration
- Command history saved to `~/.config/bkmr/shell_history.txt`
- Press Enter to execute, Ctrl-C to cancel

**Automatic binding detection:**
- Checks `$ZSH_VI_MODE` for zsh vi mode
- Reads `.inputrc` for readline settings
- Detects `set -o vi` / `set -o emacs` in bash
- Defaults to emacs bindings

### Direct Execution

Skip the interactive editor and execute immediately:

```bash
# Direct execution without editing
bkmr open --no-edit 123

# Useful in automation or when script is trusted
bkmr open --no-edit <id>
```

### Passing Arguments

Pass arguments to scripts using the `--` separator:

```bash
# Arguments passed as $1, $2, $3, etc.
bkmr open --no-edit 123 -- arg1 arg2 arg3

# Real-world example: deployment script
bkmr open --no-edit 456 -- --env production --dry-run

# In your script, access with:
#!/bin/bash
echo "Environment: $1"  # --env
echo "Second arg: $2"   # production
echo "Third arg: $3"    # --dry-run
echo "All args: $@"
```

## Shell Function Stubs

**⚠️ CRITICAL**: The correct command is `bkmr search --shell-stubs` (NOT `bkmr create-shell-stubs`)

Shell function stubs transform your bookmarked shell scripts into callable shell functions, enabling natural command-line execution with full argument support.

### Basic Usage

```bash
# View all shell function stubs that would be created
bkmr search --shell-stubs

# Example output:
# backup-database() { bkmr open --no-edit 123 -- "$@"; }
# export -f backup-database
# deploy-app() { bkmr open --no-edit 124 -- "$@"; }
# export -f deploy-app
# monitoring-setup() { bkmr open --no-edit 125 -- "$@"; }
# export -f monitoring-setup
```

### Integration Strategies

#### Method 1: Dynamic Loading (Recommended for Development)

```bash
# Source directly into current shell - always fresh
source <(bkmr search --shell-stubs)

# Add to your shell profile for automatic loading
echo 'source <(bkmr search --shell-stubs)' >> ~/.bashrc
echo 'source <(bkmr search --shell-stubs)' >> ~/.zshrc
```

**Benefits:**
- Always reflects current bookmarks
- Automatically includes new shell script bookmarks
- No maintenance required

**Considerations:**
- Small startup delay (typically <100ms)
- Requires bkmr to be available in PATH

#### Method 2: Static Caching (Recommended for Production)

```bash
# Generate static functions file
bkmr search --shell-stubs > ~/.config/bkmr/shell-functions.sh

# Source the cached file in your profile
echo 'source ~/.config/bkmr/shell-functions.sh' >> ~/.bashrc

# Update when you add new shell script bookmarks
alias update-shell-stubs='bkmr search --shell-stubs > ~/.config/bkmr/shell-functions.sh'
```

**Benefits:**
- Faster shell startup
- Works without bkmr in PATH
- Explicit control over updates

**Considerations:**
- Manual refresh needed when bookmarks change
- Potential for stale functions

### Advanced Usage Patterns

#### Selective Function Loading

```bash
# Create functions only for specific tags
source <(bkmr search --tags _shell_,development --shell-stubs)

# Combine with tag filtering
source <(bkmr search --tags _shell_,production --shell-stubs)
```

#### Function Namespace Management

```bash
# Prefix all functions to avoid conflicts
bkmr search --shell-stubs | sed 's/^/bkmr_/' > ~/.config/bkmr/namespaced-functions.sh

# Creates: bkmr_backup-database(), bkmr_deploy-app(), etc.
source ~/.config/bkmr/namespaced-functions.sh
```

#### Project-Specific Workflows

```bash
# Create project-specific shell stub files
project-stubs() {
    local project="$1"
    bkmr search --tags _shell_,"$project" --shell-stubs > ".${project}-stubs.sh"
    echo "Created .${project}-stubs.sh - source it with: source .${project}-stubs.sh"
}

# Usage
project-stubs myapp
source .myapp-stubs.sh

# Now use project-specific commands
myapp-deploy staging
myapp-backup production
```

### Real-World Workflow Examples

#### DevOps Toolkit

```bash
# Add to ~/.bashrc or ~/.zshrc
source <(bkmr search --shell-stubs)

# Now your bookmarked scripts become part of your shell environment:
backup-database production --incremental
deploy-microservice user-auth staging --canary-percentage 10
scale-cluster monitoring --nodes 5
update-certificates *.example.com --dry-run

# All with full argument support and tab completion (if configured)
```

#### Chained Workflows

```bash
# Create deployment workflow using multiple script stubs
deploy-full() {
    local env="${1:-staging}"

    echo "Running full deployment to $env..."
    backup-database "$env"
    run-tests "$env"
    deploy-application "$env"
    verify-deployment "$env"
}

# All functions are generated from bookmarked shell scripts
```

### Function Name Conventions

The `bkmr search --shell-stubs` command follows these naming rules:

- **Preserves hyphens**: `"backup-database"` → `backup-database()`
- **Converts spaces to underscores**: `"Deploy Script"` → `deploy_script()`
- **Handles special characters**: `"My Awesome Script!"` → `my_awesome_script()`
- **Prevents numeric start**: `"2fa-setup"` → `script-2fa-setup()`
- **Fallback for invalid names**: `"!@#$%"` → `shell_script()`

**Examples:**
```bash
# Bookmark Title              → Function Name
"Database Backup"             → database_backup()
"deploy-to-production"        → deploy-to-production()
"Run Tests (CI)"              → run_tests_ci()
"2fa-setup"                   → script-2fa-setup()
```

### Best Practices

**1. Use Descriptive Bookmark Titles:**
```bash
# Good: Clear, concise titles become readable functions
bkmr add "script content" ops,_shell_ --title "backup-database"
bkmr add "script content" deploy,_shell_ --title "deploy-to-production"

# Avoid: Generic or unclear titles
bkmr add "script content" ops,_shell_ --title "script1"
bkmr add "script content" deploy,_shell_ --title "do-stuff"
```

**2. Tag Consistently:**
```bash
# Use consistent tags for filtering
bkmr add "script" production,database,_shell_ --title "db-backup"
bkmr add "script" production,app,_shell_ --title "app-deploy"

# Generate only production scripts
source <(bkmr search --tags _shell_,production --shell-stubs)
```

**3. Test Function Names:**
```bash
# Preview function names before sourcing
bkmr search --shell-stubs | grep '^[a-zA-Z]' | cut -d'(' -f1

# Check for conflicts with existing commands
bkmr search --shell-stubs | grep '^[a-zA-Z]' | cut -d'(' -f1 | \
while read func; do type "$func" 2>&1 | grep -q "is a" && echo "Conflict: $func"; done
```

**4. Document Complex Functions:**
```bash
# Add comments in your shell profile
# bkmr shell function stubs - auto-generated
source <(bkmr search --shell-stubs)
# Usage: backup-database [environment] [--incremental]
# Usage: deploy-app [service-name] [environment]
```

**5. Regular Cleanup:**
```bash
# Periodically review shell script bookmarks
bkmr search --tags _shell_ --json | jq -r '.[] | "\(.id): \(.title)"'

# Remove unused scripts
bkmr delete <id>
```

### Troubleshooting

#### Function Name Conflicts

```bash
# Check for conflicts before sourcing
bkmr search --shell-stubs | grep '^[a-zA-Z]' | cut -d'(' -f1 | sort | uniq -d

# Resolution strategies:
# 1. Rename conflicting bookmarks
# 2. Use namespacing (prefix with "bkmr_")
# 3. Use selective loading with tag filters
```

#### Performance Issues

```bash
# Profile shell startup time
time (source <(bkmr search --shell-stubs))

# If too slow, switch to static caching
bkmr search --shell-stubs > ~/.config/bkmr/shell-functions.sh
# Then source the cached file in your profile
```

#### Missing Functions

```bash
# Verify shell script bookmarks exist
bkmr search --tags _shell_ --json | jq length

# Check specific bookmark has _shell_ tag
bkmr show <id> | grep "_shell_"

# Verify functions are properly exported
declare -F | grep -E "(backup|deploy|monitoring)"
```

## Shell History Integration

When bkmr executes a shell script directly, the command doesn't appear in your shell history. This
is due to Unix process isolation - child processes cannot modify the parent shell's in-memory
history.

The `--stdout` flag solves this by outputting the interpolated command to stdout instead of
executing it, enabling shell wrapper functions to capture the command, add it to history, and
execute it.

### Pattern 1: Execute with History

Add command to history and execute immediately:

#### Bash

```bash
_bkmr_exec() {
    local cmd
    cmd=$(bkmr open "$1" --stdout 2>/dev/null)
    if [[ -n "$cmd" ]]; then
        history -s "$cmd"
        eval "$cmd"
    fi
}

# Interactive search version
_bkmr_search_exec() {
    local cmd
    cmd=$(bkmr search --fzf --stdout "$@" 2>/dev/null)
    if [[ -n "$cmd" ]]; then
        history -s "$cmd"
        eval "$cmd"
    fi
}
```

#### Zsh

```zsh
_bkmr_exec() {
    local cmd
    cmd=$(bkmr open "$1" --stdout 2>/dev/null)
    if [[ -n "$cmd" ]]; then
        print -s "$cmd"
        eval "$cmd"
    fi
}

_bkmr_search_exec() {
    local cmd
    cmd=$(bkmr search --fzf --stdout "$@" 2>/dev/null)
    if [[ -n "$cmd" ]]; then
        print -s "$cmd"
        eval "$cmd"
    fi
}
```

### Pattern 2: Command-Line Buffer (Recommended)

Places the command on the command line for review before execution. This is the preferred pattern
because:

- User can review/edit the command before execution
- Shell handles history naturally when user presses Enter
- Safer for potentially destructive commands

#### Bash

Uses `READLINE_LINE` and `READLINE_POINT` with `bind -x`:

```bash
_bkmr_widget() {
    local raw output

    raw=$(bkmr search \
        --stdout --fzf --fzf-style enhanced \
        --Ntags-prefix _imported_,prompt \
        --ntags-prefix _snip_,_shell_ 2>/dev/null) || return

    # strip ANSI escape sequences
    output=$(printf '%s' "$raw" | perl -pe 's/\e\[[0-9;?]*[ -\/]*[@-~]//g')

    [[ -n $output ]] || return

    READLINE_LINE=$output
    READLINE_POINT=${#READLINE_LINE}
}

# Bind to Ctrl+B
bind -x '"\C-b": _bkmr_widget'
```

#### Zsh

Uses `LBUFFER` with ZLE (Zsh Line Editor):

```zsh
_bkmr_widget() {
    local output
    output=$(bkmr search --fzf --stdout 2>/dev/null)
    if [[ -n "$output" ]]; then
        LBUFFER="$output"
        zle redisplay
    fi
}

zle -N _bkmr_widget
bindkey '^b' _bkmr_widget
```

### Usage Examples

Using the widget (Ctrl+B):
1. Press Ctrl+B
2. Select from FZF
3. Command appears on command line
4. Review/edit, then press Enter
5. Command is now in shell history

## Configuration

### Disable Interactive Mode Globally

```bash
# Via environment variable
export BKMR_SHELL_INTERACTIVE=false

# Or in ~/.config/bkmr/config.toml
[shell_opts]
interactive = false
```

With interactive mode disabled, `bkmr open <id>` executes directly without the editor.

### Shell History

All executed commands (from interactive mode) are saved to:
```
~/.config/bkmr/shell_history.txt
```

This provides a record of executed scripts for auditing or reuse.

## Examples

### Basic Shell Script Management

```bash
# Add a deployment script
bkmr add "#!/bin/bash
echo 'Deploying application...'
ssh server 'cd /app && git pull && systemctl restart app'
" deploy,production,_shell_ --title "deploy-production"

# Execute with interactive editing
bkmr search --fzf -t _shell_,deploy

# Execute directly
bkmr open --no-edit <id>

# Execute with parameters
bkmr open --no-edit <id> -- --dry-run --verbose
```

### Complex Workflow with Arguments

```bash
# Create a parameterized backup script
bkmr add '#!/bin/bash
ENV=$1
INCREMENTAL=$2

if [[ "$INCREMENTAL" == "--incremental" ]]; then
    echo "Running incremental backup for $ENV"
    pg_dump -h "$ENV-db" myapp | gzip > "backup-$ENV-$(date +%Y%m%d)-incr.sql.gz"
else
    echo "Running full backup for $ENV"
    pg_dump -h "$ENV-db" myapp | gzip > "backup-$ENV-$(date +%Y%m%d)-full.sql.gz"
fi
' database,backup,_shell_ --title "backup-database"

# Use via shell stub
source <(bkmr search --shell-stubs)
backup-database production --incremental
backup-database staging
```

### Multi-Environment Scripts

```bash
# Add environment-aware script
bkmr add '#!/bin/bash
ENV=${1:-staging}

case $ENV in
    production)
        echo "Deploying to PRODUCTION"
        DEPLOY_HOST="prod.example.com"
        ;;
    staging)
        echo "Deploying to STAGING"
        DEPLOY_HOST="staging.example.com"
        ;;
    *)
        echo "Unknown environment: $ENV"
        exit 1
        ;;
esac

ssh "$DEPLOY_HOST" "cd /app && git pull && systemctl restart app"
' deploy,_shell_ --title "deploy-environment-aware"

# Execute with environment
bkmr open --no-edit <id> -- production
bkmr open --no-edit <id> -- staging
```

## Related Pages

- **[Content Types](Content-Types)** - Shell script content type details
- **[Configuration](Configuration)** - Shell execution configuration
- **[Advanced Workflows](Advanced-Workflows)** - Automation patterns
- **[Search and Discovery](Search-and-Discovery)** - Finding shell scripts
- **[Basic Usage](Basic-Usage)** - Common shell script commands
