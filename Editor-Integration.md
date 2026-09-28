# Editor Integration

bkmr integrates directly into your editor through its built-in Language Server Protocol (LSP) server and specialized plugins, providing intelligent snippet completion without leaving your development environment.

## Overview

Instead of context-switching between editor and terminal to access snippets, bkmr brings your entire snippet library directly into your IDE with:

- **Automatic completion** - Snippets appear in completion popup while typing
- **Language-aware filtering** - Only relevant snippets shown based on file type
- **Universal snippets** - Write once, automatically adapt to any language
- **Template interpolation** - Dynamic content with Jinja2-style templates
- **CRUD operations** - Manage snippets directly from your editor

## Integration Options

bkmr provides three integration paths:

1. **Neovim Plugin (Recommended for Neovim)** - Visual interface with zero configuration
2. **Built-in LSP Server** - Universal integration for VS Code, Vim, Emacs, Sublime, etc.
3. **IntelliJ Platform Plugin** - JetBrains IDEs with seamless LSP integration

## Neovim Plugin (Recommended)

For Neovim users, **[bkmr-nvim](https://github.com/sysid/bkmr-nvim)** provides the best integration experience with a visual interface and zero configuration.

### Features

- **Visual snippet browser** - Telescope/FZF integration for browsing and searching
- **In-editor editing** - Create and edit snippets without leaving Neovim
- **Automatic LSP setup** - Configures bkmr LSP server automatically
- **Custom commands** - `:Bkmr`, `:BkmrEdit`, `:BkmrSearch`
- **Zero configuration** - Works out of the box

### Installation

**With lazy.nvim:**
```lua
{
  "sysid/bkmr-nvim",
  dependencies = { "nvim-lua/plenary.nvim" },
  config = function()
    require("bkmr").setup() -- Zero config required!
  end,
}
```

**With packer.nvim:**
```lua
use {
  'sysid/bkmr-nvim',
  requires = { 'nvim-lua/plenary.nvim' },
  config = function()
    require("bkmr").setup()
  end
}
```

**With vim-plug:**
```vim
Plug 'nvim-lua/plenary.nvim'
Plug 'sysid/bkmr-nvim'

" In your init.vim after plug#end():
lua require("bkmr").setup()
```

### Custom Configuration

```lua
require("bkmr").setup({
  -- LSP configuration
  lsp = {
    cmd = { "bkmr", "lsp" },
    filetypes = { "*" }, -- Enable for all file types
  },

  -- Picker configuration (Telescope or FZF)
  picker = "telescope", -- or "fzf"

  -- Optional: Custom keymaps
  keymaps = {
    search = "<leader>bs",
    edit = "<leader>be",
    insert = "<leader>bi",
  }
})
```

> **The `filetypes` override *replaces* the defaults — it does not merge.** Lua's
> `vim.tbl_deep_extend` does not merge list-like tables, so a `filetypes` list you
> pass to `setup{}` fully replaces bkmr-nvim's built-in list. If you override it,
> include **every** filetype you want: a missing entry (e.g. `make`) means the LSP
> silently never attaches to those buffers and completion looks broken. See
> [bkmr-nvim#1](https://github.com/sysid/bkmr-nvim/issues/1).

### Usage

**Commands:**
- `:Bkmr` - Open snippet browser
- `:BkmrSearch [query]` - Search snippets with optional query
- `:BkmrEdit <id>` - Edit snippet by ID
- `:BkmrCreate` - Create new snippet

**Default Keymaps (customizable):**
- `<leader>bs` - Search snippets
- `<leader>be` - Edit snippet
- `<leader>bi` - Insert snippet at cursor

## Built-in LSP Server

The bkmr binary includes a full Language Server Protocol implementation accessible via `bkmr lsp`, compatible with any LSP client.

### Quick Start

```bash
# Start LSP server (usually configured in your editor)
bkmr lsp

# Start without template interpolation
bkmr lsp --no-interpolation
```

### Triggering Completion

The bkmr LSP server declares **no trigger characters** and only responds to a
**manually-invoked** completion request (LSP `triggerKind = Invoked`). An
automatic, as-you-type request that carries no completion context receives an
empty list (the server logs `Ignoring automatic trigger`, also for a request
without context). What this means per
client:

- **nvim-cmp / blink.cmp**: these request with an `Invoked` context, so bkmr
  snippets appear in the completion menu as you type — no extra action needed.
- **Neovim native completion / `omnifunc` (`<C-x><C-o>`) / `vim.lsp.completion`**:
  invoke completion manually (e.g. `<C-Space>`); `vim.lsp.completion` sends
  `Invoked` by default.
- **VS Code / other LSP clients**: if snippets don't appear while typing, trigger
  completion manually (e.g. `Ctrl+Space`) — the server needs an `Invoked` request.

Snippets are filtered by the buffer's filetype (language id): a snippet must be
tagged `_snip_` **and** one of the language's tag aliases (e.g. `js` or
`javascript` for `javascript`; see [Language Mapping](#language-mapping)), or
`universal`. Tags match exactly: `rust-analyzer` does not match a `rust` buffer. Items are
returned with `InsertTextFormat = Snippet`, so the client's snippet engine
expands the `${1:...}` / `$0` placeholders (see
[Neovim: Snippet Expansion & Placeholder Navigation](#neovim-snippet-expansion--placeholder-navigation)).

### LSP Commands Reference

All commands are executed via `workspace/executeCommand`:

| Command | Parameters | Example argument | Returns | Description |
|---------|------------|------------------|---------|-------------|
| `bkmr.createSnippet` | `url` (required)<br>`title` (required)<br>`description` (optional)<br>`tags` (optional) | `{"url": "console.log('test')", "title": "Log", "tags": ["js"]}` | Created snippet | Creates new snippet with `_snip_` tag |
| `bkmr.updateSnippet` | `id` (required)<br>`url` (optional)<br>`title` (optional)<br>`description` (optional)<br>`tags` (optional) | `{"id": 123, "title": "Updated"}` | Updated snippet | Updates existing snippet |
| `bkmr.getSnippet` | `id` (required) | `{"id": 123}` | Snippet data | Retrieves snippet by ID |
| `bkmr.deleteSnippet` | `id` (required) | `{"id": 123}` | Success status | Deletes snippet |
| `bkmr.listSnippets` | `language` (optional) | `{"language": "rust"}` | `{snippets: []}` | Lists snippets filtered by language (same tag aliases as completion; `universal` not included) |
| `bkmr.insertFilepathComment` | Direct string URI | `"file:///path/to/file.rs"` | WorkspaceEdit | Inserts relative filepath as comment |

**Example Command Usage:**
```json
{
  "command": "bkmr.createSnippet",
  "arguments": [{
    "url": "console.log('test')",
    "title": "JS Log",
    "tags": ["javascript", "js"]
  }]
}
```

### Manual Neovim Configuration

If you prefer manual configuration without the plugin:

```lua
-- ~/.config/nvim/lua/lsp/bkmr.lua
local lspconfig = require('lspconfig')

-- Define the bkmr LSP configuration
lspconfig.configs.bkmr_lsp = {
  default_config = {
    cmd = { "bkmr", "lsp" },
    filetypes = {
      "rust", "python", "javascript", "typescript", "go",
      "java", "c", "cpp", "html", "css", "shell", "yaml",
      "json", "markdown", "vim", "toml", "make"
    },
    root_dir = function(fname)
      return lspconfig.util.find_git_ancestor(fname)
        or vim.fn.getcwd()
    end,
    settings = {},
  },
}

-- Setup with capabilities and custom commands
lspconfig.bkmr_lsp.setup{
  capabilities = require('cmp_nvim_lsp').default_capabilities(),
  on_attach = function(client, bufnr)
    -- Custom command for filepath insertion
    vim.api.nvim_buf_create_user_command(bufnr, 'BkmrInsertPath',
      function()
        vim.lsp.buf.execute_command({
          command = "bkmr.insertFilepathComment",
          arguments = { vim.uri_from_bufnr(bufnr) }
        })
      end,
      { desc = "Insert filepath comment" }
    )

    -- List snippets command
    vim.api.nvim_buf_create_user_command(bufnr, 'BkmrListSnippets',
      function()
        local filetype = vim.bo[bufnr].filetype
        vim.lsp.buf.execute_command({
          command = "bkmr.listSnippets",
          arguments = { { language = filetype } }
        })
      end,
      { desc = "List snippets for current language" }
    )
  end
}
```

### Neovim: Snippet Expansion & Placeholder Navigation

bkmr returns completions as LSP snippets (`InsertTextFormat = Snippet`), so your
completion setup must (a) expand snippets and (b) provide keys to jump between the
`${1}` / `$0` placeholders. This is the client's job — bkmr forwards the
placeholders verbatim.

With **nvim-cmp**, wire a snippet engine and add jump mappings — crucially in
both insert *and* select mode (`{ 'i', 's' }`), since tab-stops are selected in
select mode (a common reason `<Tab>` "does nothing" after expansion):

```lua
cmp.setup({
  snippet = {
    expand = function(args) vim.snippet.expand(args.body) end, -- native, nvim 0.10+
  },
  mapping = cmp.mapping.preset.insert({
    ['<C-Space>'] = cmp.mapping.complete(),        -- manual invoke (Invoked context)
    ['<Tab>'] = cmp.mapping(function(fallback)
      if cmp.visible() then cmp.select_next_item()
      elseif vim.snippet.active({ direction = 1 }) then vim.snippet.jump(1)
      else fallback() end
    end, { 'i', 's' }),
    ['<S-Tab>'] = cmp.mapping(function(fallback)
      if cmp.visible() then cmp.select_prev_item()
      elseif vim.snippet.active({ direction = -1 }) then vim.snippet.jump(-1)
      else fallback() end
    end, { 'i', 's' }),
  }),
})
```

**Placeholder mirroring:** a tab-stop number reused several times (e.g. `$1`
appearing three times) is *one* linked stop — fill it once and every occurrence
updates together. `$0` is the final cursor position. Example (a Makefile target):

```make
.PHONY: $1
$1:  ## $1
	$0
```

Trigger completion, type the target name once (all three `$1` update), press
`<Tab>` to land on the recipe line (`$0`).

### VS Code Configuration

Add to your `settings.json`:

```json
{
  "languageServerExample.servers": {
    "bkmr-lsp": {
      "command": "bkmr",
      "args": ["lsp"],
      "filetypes": ["*"]
    }
  }
}
```

**Note**: Requires an LSP extension like "LSP" or "Language Server Client" to connect custom LSP servers.

### Vim Configuration (vim-lsp)

```vim
if executable('bkmr')
  augroup LspBkmr
    autocmd!
    autocmd User lsp_setup call lsp#register_server({
      \ 'name': 'bkmr-lsp',
      \ 'cmd': {server_info->['bkmr', 'lsp']},
      \ 'allowlist': [
      \   'rust', 'javascript', 'typescript', 'python', 'go',
      \   'java', 'c', 'cpp', 'html', 'css', 'scss', 'ruby',
      \   'php', 'swift', 'kotlin', 'shell', 'yaml', 'json',
      \   'markdown', 'xml', 'vim'
      \ ],
      \ })
  augroup END
endif
```

### Emacs Configuration (eglot)

```elisp
;; Add to your init.el or .emacs
(with-eval-after-load 'eglot
  (add-to-list 'eglot-server-programs
               '((rust-mode python-mode js-mode typescript-mode go-mode) . ("bkmr" "lsp"))))
```

### Sublime Text Configuration (LSP)

Create a configuration in LSP settings:

```json
{
  "clients": {
    "bkmr-lsp": {
      "enabled": true,
      "command": ["bkmr", "lsp"],
      "selector": "source"
    }
  }
}
```

## IntelliJ Platform Plugin

**[bkmr-intellij-plugin](https://github.com/sysid/bkmr-intellij-plugin)** brings bkmr integration to all JetBrains IDEs through the JetBrains Marketplace.

### Features

- **Seamless LSP integration** - Automatic snippet completion with no manual triggers
- **Tab navigation** - Full snippet placeholder support with Tab/Shift+Tab navigation
- **Cross-platform** - Works in all JetBrains IDEs:
  - IntelliJ IDEA
  - PyCharm
  - WebStorm
  - CLion
  - RustRover
  - GoLand
  - PhpStorm
  - Android Studio
- **Filepath comments** - Insert relative filepaths as comments with smart language detection

### Installation

1. Open your JetBrains IDE
2. Go to **Settings/Preferences** → **Plugins**
3. Search for **"bkmr"** in Marketplace
4. Click **Install**
5. Restart IDE

**Or install manually:**
1. Download from [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/xxxx-bkmr)
2. **Settings/Preferences** → **Plugins** → ⚙️ → **Install Plugin from Disk**

### Configuration

The plugin automatically detects the `bkmr` binary in your PATH. For custom locations:

1. **Settings/Preferences** → **Tools** → **bkmr**
2. Set **bkmr Executable Path** to custom location
3. Optionally enable/disable template interpolation

## Language Support and Filtering

The LSP server automatically detects file types and filters snippets accordingly.

### Language Mapping

| Language | Extensions | LSP ID | Tag Aliases | Comment Style |
|----------|------------|--------|-------------|---------------|
| Rust | `.rs` | `rust` | `rust`, `rs` | `//`, `/* */` |
| Python | `.py` | `python` | `python`, `py` | `#` |
| JavaScript | `.js`, `.mjs` | `javascript`, `javascriptreact` | `javascript`, `js` (+ `javascriptreact`, `jsx` for React) | `//`, `/* */` |
| TypeScript | `.ts`, `.tsx` | `typescript`, `typescriptreact` | `typescript`, `ts` (+ `typescriptreact`, `tsx` for React) | `//`, `/* */` |
| Go | `.go` | `go` | `go`, `golang` | `//`, `/* */` |
| Shell | `.sh`, `.bash` | `shellscript`, `shell`, `sh`, `bash`, `zsh` | `shell`, `sh`, `bash`, `zsh`, `shellscript` | `#` |
| Java | `.java` | `java` | `java` | `//`, `/* */` |
| C/C++ | `.c`, `.cpp`, `.h` | `c`, `cpp` | `c`, `cpp` | `//`, `/* */` |
| HTML | `.html` | `html` | `html` | `<!-- -->` |
| CSS | `.css` | `css` | `css` | `/* */` |
| Ruby | `.rb` | `ruby` | `ruby`, `rb` | `#` |
| PHP | `.php` | `php` | `php` | `//`, `/* */` |
| YAML | `.yaml`, `.yml` | `yaml` | `yaml`, `yml` | `#` |
| JSON | `.json` | `json` | `json` | N/A |
| Markdown | `.md` | `markdown` | `markdown`, `md` | `<!-- -->` |
| Makefile | `Makefile` | `make`, `makefile` | `make`, `makefile` | `#` |
| Dockerfile | `Dockerfile` | `dockerfile` | `dockerfile`, `docker` | `#` |

An LSP ID not listed here matches only the tag of the same name (lowercased), e.g.
`objective-c` → `objective-c`. `scss`/`sass` buffers also accept `css` snippets.

### Creating Language-Specific Snippets

```bash
# Language-specific snippets
bkmr add 'println!("{}", ${1:value})' rust,_snip_ --title "Rust Print"
bkmr add 'console.log(${1:message})' javascript,_snip_ --title "JS Log"
bkmr add 'print(f"{${1:var}}")' python,_snip_ --title "Python F-String"

# Multi-language snippets
bkmr add 'if ${1:condition} {\n    ${2:body}\n}' rust,go,_snip_ --title "If Statement"

# Universal snippets (work in any language)
bkmr add '// TODO: ${1:description}' universal,_snip_ --title "TODO Comment"
```

## Universal Snippet System

Universal snippets are bkmr's most powerful feature - write once in Rust syntax, automatically adapt to any language.

### How It Works

Universal snippets stored in Rust syntax are automatically translated to the target language's conventions:

**Original Snippet (Rust syntax):**
```rust
// Function: ${1:name}
// Description: ${2:description}
fn ${1:name}() {
    ${3:// Implementation}
}
```

**Automatically Becomes in Python:**
```python
# Function: ${1:name}
# Description: ${2:description}
def ${1:name}():
    ${3:# Implementation}
```

**Automatically Becomes in JavaScript:**
```javascript
// Function: ${1:name}
// Description: ${2:description}
function ${1:name}() {
    ${3:// Implementation}
}
```

### Comment Translation

**Single-line comments:**
- **Rust/JS/C**: `// comment` (original)
- **Python/Shell/YAML**: `# comment`
- **HTML/XML**: `<!-- comment -->`
- **CSS**: `/* comment */`

**Block comments:**
- **Rust/JS/C**: `/* block */` (original)
- **Python**: `"""block"""` or `'''block'''`
- **HTML**: `<!-- block -->`
- **Ruby**: `=begin\nblock\n=end`

### Indentation Adaptation

- **Rust/Python/Java**: 4 spaces (default)
- **JavaScript/TypeScript**: 2 spaces
- **Go**: Tabs
- **HTML/CSS/YAML**: 2 spaces
- **Makefile**: Tabs (required)

### Universal Snippet Examples

**Function Template:**
```bash
bkmr add '// ${1:Function name}
// ${2:Description}
fn ${1}() {
    ${3:// Implementation}
}' universal,_snip_ --title "Function Template"
```

**Error Handling:**
```bash
bkmr add '// Handle ${1:error type}
match ${1} {
    Ok(val) => ${2:// Success},
    Err(e) => ${3:// Error handling},
}' universal,rust,_snip_ --title "Error Handler"
```

**Documentation Block:**
```bash
bkmr add '// ${1:Component name}
//
// ${2:Description}
//
// Args:
//     ${3:arguments}
//
// Returns:
//     ${4:return type}' universal,_snip_ --title "Doc Block"
```

## Template Interpolation

The LSP server processes Jinja2-style templates before serving snippets.

### Enabling/Disabling Interpolation

```bash
# With interpolation (default)
bkmr lsp

# Without interpolation (raw snippets)
bkmr lsp --no-interpolation
```

### Template Examples

**Date-Stamped Comments:**
```bash
bkmr add '// Generated on {{ current_date | strftime("%Y-%m-%d") }}
// By: {{ env("USER") }}
// Host: {{ "hostname" | shell }}' _snip_ --title "Header"
```

**Dynamic Imports:**
```bash
bkmr add 'import {{ "git branch --show-current" | shell | replace("-", "_") }}' python,_snip_ --title "Branch Import"
```

**Environment-Aware Configuration:**
```bash
bkmr add 'API_URL={{ env("API_URL", "http://localhost:8000") }}
USER={{ env("USER") }}
TIMESTAMP={{ current_date | strftime("%s") }}' _snip_ --title "Config"
```

See **[Template Interpolation](Template-Interpolation)** for complete template documentation.

## Plain Text Snippets

Tag snippets with `plain` to prevent LSP placeholder interpretation:

```bash
# Plain text - literal insertion, no ${} processing
bkmr add 'DATABASE_URL=${DATABASE_URL}' plain,_snip_ --title "Env Template"

# LSP snippet - with placeholders
bkmr add 'DATABASE_URL=${1:localhost}' _snip_ --title "Env Config"
```

**Use Cases for Plain Snippets:**
- Shell scripts with literal `${}` variable syntax
- Configuration templates with environment variables
- Docker Compose files with `${VAR}` syntax
- Helm templates with Go template syntax

## Workflow Examples

### Daily Development Workflow

**1. Quick Snippet Access:**
```
# In your editor, start typing...
Type: "log"
↓
Completion popup shows:
- JS Log: console.log(${1:message})
- Python Log: print(f"{${1:var}}")
- Rust Log: println!("{}", ${1:value})
```

**2. Insert and Fill Placeholders:**
```
Select "JS Log"
↓
Inserts: console.log(█)
↓
Type your message
↓
Press Tab to move to next placeholder (if any)
```

**3. Create Snippets On-The-Fly:**
```
# In Neovim with bkmr-nvim:
:BkmrCreate
↓
Enter snippet content
↓
Tag with language
↓
Immediately available in completion
```

### Code Review Workflow

```bash
# Create review comment snippet
bkmr add '// REVIEW: ${1:issue}
// Suggested fix: ${2:solution}
// Priority: ${3:high|medium|low}' review,_snip_ --title "Review Comment"

# Now available in any code file
# Type "review" → automatic completion → fill placeholders
```

### Documentation Workflow

```bash
# Create function documentation template
bkmr add '/// ${1:Brief description}
///
/// # Arguments
/// * `${2:arg}` - ${3:arg description}
///
/// # Returns
/// ${4:return description}' rust,doc,_snip_ --title "Rust Doc"

# Use in editor:
# Type "doc" above function → select template → fill in details
```

## Troubleshooting

### No Completions Appearing

**Check snippet existence:**
```bash
bkmr search -t _snip_
bkmr search -t _snip_,rust  # Language-specific
```

**Test LSP server** (from a bkmr checkout; the server expects `Content-Length`-framed
JSON-RPC, so piping raw JSON with `echo` only returns a `Parse error`):
```bash
scripts/test/lsp_probe.py capabilities            # server starts and answers
scripts/test/lsp_probe.py complete rust python    # what each languageId gets
```

**Verify bkmr version:**
```bash
bkmr --version
# LSP support available since v4.31.0 (current: v7.x)
```

**Check editor LSP client:**
- Neovim: `:LspInfo` - Verify bkmr_lsp is attached
- VS Code: Check "Output" → "Language Server" logs
- Vim: `:LspStatus` or check vim-lsp logs

### Completion Only Works on Manual Invoke

The server has no trigger characters and requires an `Invoked` completion context
(see [Triggering Completion](#triggering-completion)). If nothing appears while
typing, invoke completion manually (`<C-Space>` / `<C-x><C-o>`). With nvim-cmp,
ensure `cmp.mapping.complete()` is mapped; if `<C-Space>` seems dead, your
terminal may be swallowing the keycode — map an alternate key.

### bkmr-nvim: No Snippets for a Specific Filetype (e.g. Makefile)

If completion works for some languages but not others, the filetype is likely
missing from your `setup{}` `filetypes` override, which *replaces* the defaults
rather than extending them. Verify the LSP attached to the buffer:

```
:LspInfo    " is bkmr_lsp listed for this buffer?
```

If not, add the filetype (e.g. `make`) to the `filetypes` list. See
[bkmr-nvim#1](https://github.com/sysid/bkmr-nvim/issues/1).

### Snippets Not Filtered by Language

**Issue:** All snippets appear regardless of file type

**Solutions:**

1. **Tag snippets with language names:**
```bash
# Ensure snippets have language tags
bkmr add 'content' python,_snip_ --title "Python Snippet"
```

2. **Verify file type detection:**
```bash
# In Neovim
:set filetype?

# Should match language ID (python, rust, javascript, etc.)
```

3. **Check LSP language filtering** (from a bkmr checkout):
```bash
scripts/test/lsp_probe.py complete rust
scripts/test/lsp_probe.py list rust
```

### Template Interpolation Issues

**Templates not resolving:**

```bash
# Start LSP with interpolation explicitly enabled (default)
bkmr lsp

# Or disable if templates conflict with snippet content
bkmr lsp --no-interpolation
```

**Environment variables not expanding:**
```bash
# Check variable exists
echo $VARIABLE_NAME

# Use fallback values in templates
{{ env("VARIABLE", "default-value") }}
```

### Debug Mode

**Enable detailed logging:**
```bash
# Start LSP with debug logging (-d=info, -dd=debug, -ddd=trace)
bkmr -dd lsp 2>/tmp/bkmr-lsp.log

# In another terminal, watch logs
tail -f /tmp/bkmr-lsp.log

# Trigger completion in editor, check logs for errors
```

> **Note:** Logging verbosity is controlled by the `-d` flag count, **not** the
> `RUST_LOG` environment variable — the `bkmr` binary ignores `RUST_LOG` entirely
> (log level comes only from `-d`/`-dd`/`-ddd`). In Neovim the server's stderr is
> captured by the LSP client, not the redirect above — read it with `:LspLog`
> (or `:lua vim.cmd('edit ' .. vim.lsp.get_log_path())`).

**Common log messages:**
- `Completion request for <uri>:<line>,<col>` - LSP client requesting completions
- `Ignoring automatic trigger - only manual completion supported` - request lacked an `Invoked` context (expected for automatic triggers)
- `Document opened: <uri> (language: <lang>)` - filetype/language detection
- `Returning N completion items for query: ...` - snippets being served
- `Template interpolation failed for bookmark <title>` - template error; raw content is served instead

### Testing LSP Commands

Automated LSP tests, the `lsp_probe.py` debugging client and step-by-step manual testing
in Neovim and IntelliJ are described in **[TESTING.md](https://github.com/sysid/bkmr/blob/main/TESTING.md)**.

### IntelliJ Plugin Issues

**Plugin not connecting:**

1. Verify `bkmr` is in PATH:
```bash
which bkmr
bkmr --version
```

2. Check plugin settings:
   - **Settings** → **Tools** → **bkmr**
   - Verify executable path
   - Test connection button

3. Check IDE logs:
   - **Help** → **Show Log in Finder/Explorer**
   - Search for "bkmr" or "LSP" errors

**Snippets not appearing:**

1. Ensure snippets have `_snip_` system tag:
```bash
bkmr search -t _snip_ --json | jq '.[] | {id, title, tags}'
```

2. Verify language tags match file type:
```bash
# For a .rs file, snippets should have "rust" tag
bkmr search -t _snip_,rust
```

## Performance Considerations

### Server-Side Filtering

The LSP server performs all filtering server-side for efficiency:

- **Network traffic**: Only relevant snippets transmitted to editor
- **Client performance**: Minimal processing in editor/IDE
- **Latency**: Fast completions even with thousands of snippets

### Connection Pooling

- **Database access**: Efficient connection pooling via r2d2
- **Stateless operation**: Each request independent for reliability
- **Concurrent access**: Supports multiple editor instances

### Optimization Tips

**1. Tag snippets appropriately:**
```bash
# Good: Specific language tags
bkmr add 'content' rust,async,_snip_ --title "Async Code"

# Avoid: Generic tags that match everything
bkmr add 'content' code,_snip_ --title "Code"
```

**2. Use plain tag when appropriate:**
```bash
# For literals, use plain to skip LSP processing
bkmr add '${VAR}' plain,_snip_ --title "Literal Variable"
```

**3. Limit snippet size:**
- Keep snippets focused and concise
- Large snippets slow down completion popup
- Break complex templates into smaller pieces

## Related Projects and Resources

### Official Plugins
- **[bkmr-nvim](https://github.com/sysid/bkmr-nvim)** - Neovim plugin with visual interface
- **[bkmr-intellij-plugin](https://github.com/sysid/bkmr-intellij-plugin)** - JetBrains IDEs integration

### Testing and Development
- **[TESTING.md](https://github.com/sysid/bkmr/blob/main/TESTING.md)** - automated LSP tests, probe tool, manual editor testing
- **[bkmr CLI](https://github.com/sysid/bkmr)** - Main bkmr project

### LSP Resources
- **[LSP Specification](https://microsoft.github.io/language-server-protocol/)** - Official protocol documentation
- **[tower-lsp](https://github.com/ebkalderon/tower-lsp)** - Rust LSP framework used by bkmr

## Architecture Notes

The bkmr LSP server is built into the binary and provides:

- **Protocol implementation**: tower-lsp for LSP 3.17 specification
- **Service integration**: Direct integration with bkmr's service layer
- **Server-side filtering**: Efficient language-aware snippet filtering
- **Async operations**: tokio runtime for non-blocking I/O
- **Stateless design**: Reliable operation across editor restarts
- **Dependency injection**: Clean architecture with explicit dependencies

**Key Design Decisions:**
- Single binary includes both CLI and LSP functionality
- No separate server process installation required
- Same snippet database used by CLI and LSP
- Templates processed server-side for consistency

## Related Pages

- **[Content Types](Content-Types)** - Understanding snippet system tags
- **[Template Interpolation](Template-Interpolation)** - Dynamic snippet content
- **[Search and Discovery](Search-and-Discovery)** - Finding and managing snippets
- **[Configuration](Configuration)** - LSP and snippet configuration
- **[Basic Usage](Basic-Usage)** - Creating and managing snippets via CLI
