# Installation

## Prerequisites

- No dependencies required for basic functionality
- Semantic search works offline — no API keys needed (model downloaded on first use, ~130MB)

### Linux Clipboard Dependencies

On Linux, bkmr uses external clipboard tools (it cannot use the system clipboard directly because clipboard data is process-owned and would be lost when bkmr exits):

| Display Server | Required Package | Install Command |
|----------------|------------------|-----------------|
| Wayland | `wl-clipboard` | `sudo apt install wl-clipboard` |
| X11 | `xclip` or `xsel` | `sudo apt install xclip` |

bkmr auto-detects Wayland vs X11 via `WAYLAND_DISPLAY`. For X11, it tries xclip first, then falls back to xsel if xclip is not installed.

## Installation Methods

### Cargo (Recommended for Rust users)

```bash
cargo install bkmr
```

### pip/pipx (Python package managers)

```bash
# Via pip
pip install bkmr

# Via pipx (isolated environment)
pipx install bkmr

# Via uv (fast Python package installer)
uv tool install bkmr
```

### Homebrew (macOS/Linux)

```bash
brew install bkmr
```

### From Source

```bash
# Clone the repository
git clone https://github.com/sysid/bkmr.git
cd bkmr

# Build release version
cargo build --release

# Binary will be at: target/release/bkmr
```

## Initial Configuration

After installation:

```bash
# 1. Generate default configuration
bkmr --generate-config > ~/.config/bkmr/config.toml

# 2. Create database
bkmr create-db ~/.config/bkmr/bkmr.db

# 3. Set environment variable (optional, can also configure in config.toml)
export BKMR_DB_URL=~/.config/bkmr/bkmr.db
```

Add the environment variable to your shell profile (`.bashrc`, `.zshrc`, etc.) for persistence.

## Verification

Verify installation:

```bash
# Check version
bkmr --version

# View help
bkmr --help

# Create test database
bkmr create-db /tmp/test.db
```

## Upgrading

### Automatic Migrations

When upgrading to a new version, bkmr will automatically:
1. Check if database migrations are needed
2. Create a timestamped backup of your current database
3. Apply necessary migrations

Backups are saved with date suffix (e.g., `bkmr_backup_20250406.db`).

### Manual Upgrade

```bash
# Via cargo
cargo install bkmr --force

# Via pip
pip install --upgrade bkmr

# Via homebrew
brew upgrade bkmr
```

## Troubleshooting Installation

For more issues, see [Troubleshooting](Troubleshooting).

## Next Steps

- **[Quick Start](Quick-Start)** - Get productive in 5 minutes
- **[Configuration](Configuration)** - Customize bkmr settings
- **[Basic Usage](Basic-Usage)** - Learn common commands
