# Development

This guide covers development setup, testing, and the technical architecture of bkmr for developers who want to contribute or understand the codebase.

## Overview

bkmr is built with:
- **Language**: Rust 2021 edition
- **Database**: SQLite with Diesel ORM + rusqlite (for sqlite-vec)
- **Search**: FTS5 full-text search + sqlite-vec vector similarity search
- **Embeddings**: fastembed (ONNX Runtime, local, offline)
- **CLI Framework**: Clap v4
- **LSP**: tower-lsp with async tokio runtime
- **Testing**: Cargo test with shared database strategy

## Getting Started

### Prerequisites

**Required:**
- Stable Rust
- Git

**Optional (for full development):**
- fzf (for fuzzy finder testing)
- Python 3.8+ (for LSP test scripts)
- jq (for JSON processing in examples)

### Clone and Build

```bash
# Clone repository
git clone https://github.com/sysid/bkmr.git
cd bkmr

# Build debug version (includes all functionality)
cargo build

# Build release version (optimized)
cargo build --release

# Binary location
ls -la target/debug/bkmr        # Debug
ls -la target/release/bkmr      # Release
```

### Development Setup

**1. Create test database:**
```bash
# Create at standard test location
./target/debug/bkmr create-db ../db/bkmr.db

# Set environment variable
export BKMR_DB_URL=../db/bkmr.db
```

**2. Verify build:**
```bash
# Check version
./target/debug/bkmr --version

# Test basic functionality
./target/debug/bkmr add "https://example.com" test
./target/debug/bkmr search "test"
```

**3. Configure editor:**
```bash
# For code navigation and development
# Rust Analyzer recommended for VS Code/Neovim
```

## Project Structure

```
bkmr/
├── bkmr/                    # Main Rust project
│   ├── src/
│   │   ├── main.rs          # Entry point, CLI routing
│   │   ├── cli/             # CLI commands and handlers
│   │   ├── application/     # Use cases and business logic
│   │   ├── domain/          # Core entities and traits
│   │   ├── infrastructure/  # External systems (DB, HTTP, embeddings)
│   │   └── lsp/             # LSP server implementation
│   ├── migrations/          # Diesel database migrations
│   ├── tests/               # Integration tests
│   └── Cargo.toml           # Dependencies and configuration
├── docs/                    # Documentation (to be deprecated)
├── bkmr.wiki/               # GitHub wiki (main documentation)
├── scripts/                 # Utility scripts
│   └── lsp/                 # LSP testing scripts
├── Makefile                 # Development commands
└── README.md                # Project overview
```

### Architecture Overview

bkmr follows **Clean Architecture** principles:

**Layer Structure:**
1. **Domain** (`src/domain/`) - Core business entities and traits
   - No external dependencies
   - Pure business logic
   - Entity definitions (Bookmark, Tag, etc.)

2. **Application** (`src/application/`) - Use cases and orchestration
   - Service traits and implementations
   - Depends only on Domain interfaces
   - Business workflow coordination

3. **Infrastructure** (`src/infrastructure/`) - External systems
   - SQLite repository implementations (Diesel + rusqlite for sqlite-vec)
   - Local embeddings via fastembed (ONNX Runtime)
   - sqlite-vec virtual table for vector storage and similarity search
   - HTTP client for metadata fetching
   - Clipboard operations

4. **CLI** (`src/cli/`) - User interface
   - Command parsing (Clap)
   - Command handlers
   - Output formatting

5. **LSP** (`src/lsp/`) - Editor integration
   - tower-lsp protocol implementation
   - Async/sync bridging
   - Language-aware filtering

**Dependency Injection:**
- ServiceContainer pattern for dependency wiring
- All services accept dependencies via constructors
- No global state (eliminated in v4.31+)
- Arc<dyn Trait> for shared service ownership

## Running Tests

```bash
make test        # all unit + integration tests, single-threaded (also runs in CI)
```

Everything else — why tests must run single-threaded, test layout and conventions,
ignored tests, scenario suites (hsearch), fixtures and manual editor testing — is in
**[TESTING.md](https://github.com/sysid/bkmr/blob/main/TESTING.md)**, the single source for testing.

## Development Commands

### Makefile Targets

```bash
# Build
make build              # Build release version
make                    # List all targets (help)

# Testing (see TESTING.md)
make test               # L1: unit + integration tests (single-threaded)
make test-scenarios     # L2: hsearch scenario checks
make test-env           # L3: seed a throwaway DB for manual editor testing

# Code Quality
make format             # Format code with cargo fmt
make lint               # Run clippy linter with auto-fix

# Maintenance
make clean              # Clean build artifacts
make install            # Install to ~/bin/ with version suffix
```

### Manual Commands

**Format code:**
```bash
cargo fmt
cargo fmt --check  # Check without modifying
```

**Linting:**
```bash
cargo clippy --all-targets --all-features
cargo clippy --fix  # Auto-fix warnings
```

**Build variations:**
```bash
# Debug build (fast compile, unoptimized)
cargo build

# Release build (optimized)
cargo build --release

# With specific features (no longer needed, all features always enabled)
cargo build --release
```

**Run from source:**
```bash
# Debug binary
./target/debug/bkmr search "test"

# Release binary
./target/release/bkmr search "test"

# Or use cargo run
cargo run -- search "test"
cargo run --release -- search "test"
```

## Database Management

### Schema Changes

**Create new migration:**
```bash
# Install diesel CLI
cargo install diesel_cli --no-default-features --features sqlite

# Create migration
diesel migration generate add_new_column

# Edit generated files in migrations/
# - up.sql: Schema changes
# - down.sql: Rollback changes

# Apply migration
diesel migration run

# Rollback if needed
diesel migration revert
```

**Migration Best Practices:**
1. Always create backup before schema changes
2. Test migrations on copy of production database
3. Write both up.sql and down.sql
4. Document complex migrations in comments

### Test Database

`make test` deletes and recreates `db/bkmr.db`; see [TESTING.md](https://github.com/sysid/bkmr/blob/main/TESTING.md).

## Debugging

### Debug Logging

Log level comes only from `-d` / `-dd` / `-ddd`; the binary ignores `RUST_LOG`. Details,
including LSP server logs, in [TESTING.md › Debug logging](https://github.com/sysid/bkmr/blob/main/TESTING.md#debug-logging).

### Common Debug Scenarios

**Search not working:**
```bash
# Debug search execution (global -dd, narrowed with grep)
cargo run -- -dd search "test" 2>&1 | grep -i search
```

**Template not interpolating:**
```bash
# Debug template rendering (global -dd, narrowed with grep)
cargo run -- -dd open <id> 2>&1 | grep -i template
```

**Database issues:**
```bash
# Debug database operations (global -dd, narrowed with grep)
cargo run -- -dd search "test" 2>&1 | grep -i database
```

## Contributing

See [CONTRIBUTING.md](https://github.com/sysid/bkmr/blob/main/CONTRIBUTING.md) for setup, workflow and the release process.

## Architecture Details

### Clean Architecture Layers

**Domain Layer** (innermost):
```rust
// Pure business logic, no external dependencies
pub trait BookmarkRepository: Send + Sync {
    fn get_bookmark(&self, id: i32) -> DomainResult<Bookmark>;
    fn add_bookmark(&self, bookmark: &Bookmark) -> DomainResult<i32>;
}
```

**Application Layer:**
```rust
// Use cases and orchestration
pub trait BookmarkService: Send + Sync {
    fn get_all_bookmarks(&self, limit: Option<i32>, offset: Option<i32>)
        -> ApplicationResult<Vec<Bookmark>>;
}
```

**Infrastructure Layer:**
```rust
// External system implementations
pub struct SqliteBookmarkRepository {
    pool: Pool<ConnectionManager<SqliteConnection>>,
}

impl BookmarkRepository for SqliteBookmarkRepository {
    fn get_bookmark(&self, id: i32) -> DomainResult<Bookmark> {
        // SQLite-specific implementation
    }
}
```

### Dependency Flow

```
main.rs
  ↓
ServiceContainer (composition root)
  ↓ Creates all services with dependencies
CLI Commands
  ↓ Receives ServiceContainer + Settings
Application Services
  ↓ Business logic orchestration
Domain Entities
  ↓ Pure business logic
Infrastructure
  ↓ External systems
```

### Error Handling Strategy

See [ERROR_HANDLING.md](https://github.com/sysid/bkmr/blob/main/ERROR_HANDLING.md) for the error types, rules and exit codes.

## Advanced Topics

### LSP Implementation

**Architecture:**
- `BkmrLspBackend` - Main LSP server
- tower-lsp for protocol handling
- tokio runtime for async operations
- Sync bkmr services wrapped in `spawn_blocking`

**Key Files:**
- `src/lsp/backend.rs` - LSP backend implementation
- `src/lsp/services/` - LSP-specific services
- `src/lsp/domain/` - Language registry and mappings

### Testing Philosophy

See [TESTING.md](https://github.com/sysid/bkmr/blob/main/TESTING.md): tests are specifications (`given_X_when_Y_then_Z`, Arrange/Act/Assert),
dependencies are injected via `TestServiceContainer`, the LSP server is tested black-box
over stdio.

### Performance Considerations

**Database:**
- Connection pooling (r2d2, max_size=15)
- FTS5 for efficient search
- Indexed columns for common queries

**Memory:**
- Arc<dyn Trait> for shared ownership
- Lazy loading for large content
- Efficient string handling

**Concurrency:**
- Single-threaded database access (SQLite limitation)
- Arc for thread-safe sharing
- No global mutable state

## Community

**Resources:**
- GitHub: https://github.com/sysid/bkmr
- Issues: https://github.com/sysid/bkmr/issues
- Discussions: https://github.com/sysid/bkmr/discussions
- Wiki: https://github.com/sysid/bkmr/wiki

**Getting Help:**
- Check wiki for documentation
- Search existing issues
- Open new issue with details
- Join discussions

## Related Pages

- **[Getting Started](Getting-Started)** - Installation instructions
- **[Basic Usage](Basic-Usage)** - Using bkmr
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Configuration](Configuration)** - Configuration details
- **[Editor Integration](Editor-Integration)** - LSP implementation
