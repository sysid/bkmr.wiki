**bkmr Documentation**

<details open>
<summary><b>Getting Started</b></summary>

- [Home](Home)
- <details open><summary><a href="Quick-Start">Quick Start</a></summary>

  - [Installation](Quick-Start#installation)
  - [Initial Setup](Quick-Start#initial-setup)
  - [Your First Bookmark](Quick-Start#your-first-bookmark)
  - [Essential Workflows](Quick-Start#essential-workflows)
  </details>

- <details open><summary><a href="Installation">Installation</a></summary>

  - [Prerequisites](Installation#prerequisites)
  - [Installation Methods](Installation#installation-methods)
  - [Initial Configuration](Installation#initial-configuration)
  - [Upgrading](Installation#upgrading)
  </details>

- <details open><summary><a href="Core-Concepts">Core Concepts</a></summary>

  - [Bookmarks](Core-Concepts#bookmarks)
  - [Tags](Core-Concepts#tags)
  - [Content Types](Core-Concepts#content-types)
  - [Smart Actions](Core-Concepts#smart-actions)
  - [Search Methods](Core-Concepts#search-methods)
  </details>

</details>

<details open>
<summary><b>User Guide</b></summary>

- <details open><summary><a href="Basic-Usage">Basic Usage</a></summary>

  - [Adding Content](Basic-Usage#adding-content)
  - [Searching Content](Basic-Usage#searching-content)
  - [Using Content (Open Command)](Basic-Usage#using-content-open-command)
  - [Editing Content](Basic-Usage#editing-content)
  - [Managing Tags](Basic-Usage#managing-tags)
  - [File Import](Basic-Usage#file-import)
  - [Template Interpolation](Basic-Usage#template-interpolation)
  </details>

- <details open><summary><a href="Content-Types">Content Types</a></summary>

  - [Content Type Overview](Content-Types#content-type-overview)
  - [URLs and Web Resources](Content-Types#urls-and-web-resources)
  - [Code Snippets](Content-Types#code-snippets-_snip_)
  - [Shell Scripts](Content-Types#shell-scripts-_shell_)
  - [Markdown Documents](Content-Types#markdown-documents-_md_)
  - [Environment Variables](Content-Types#environment-variables-_env_)
  - [File References](Content-Types#file-references)
  </details>

- <details open><summary><a href="Search-and-Discovery">Search and Discovery</a></summary>

  - [Full-Text Search (FTS)](Search-and-Discovery#full-text-search-fts)
  - [Tag-Based Filtering](Search-and-Discovery#tag-based-filtering)
  - [Interactive Fuzzy Search (FZF)](Search-and-Discovery#interactive-fuzzy-search-fzf)
  - [Semantic Search](Search-and-Discovery#semantic-search)
  - [Advanced Search Techniques](Search-and-Discovery#advanced-search-techniques)
  </details>

- <details open><summary><a href="Shell-Scripts">Shell Scripts</a></summary>

  - [Execution Modes](Shell-Scripts#execution-modes)
  - [Shell Function Stubs](Shell-Scripts#shell-function-stubs)
  - [Shell History Integration](Shell-Scripts#shell-history-integration)
  - [Configuration](Shell-Scripts#configuration)
  - [Examples](Shell-Scripts#examples)
  </details>

- <details open><summary><a href="File-Import-and-Editing">File Import and Editing</a></summary>

  - [Why File Import?](File-Import-and-Editing#why-file-import)
  - [How Smart Editing Works](File-Import-and-Editing#how-smart-editing-works)
  - [Requirements for File Import](File-Import-and-Editing#requirements-for-file-import)
  - [Importing Files](File-Import-and-Editing#importing-files)
  - [Smart Editing in Practice](File-Import-and-Editing#smart-editing-in-practice)
  </details>

</details>

<details open>
<summary><b>Advanced Features</b></summary>

- <details open><summary><a href="Template-Interpolation">Template Interpolation</a></summary>

  - [When Templates Are Interpolated](Template-Interpolation#when-templates-are-interpolated)
  - [Content Type Support](Template-Interpolation#content-type-support)
  - [Template Syntax Reference](Template-Interpolation#template-syntax-reference)
  - [Practical Examples](Template-Interpolation#practical-examples)
  - [Workflow Examples](Template-Interpolation#workflow-examples)
  </details>

- <details open><summary><a href="Semantic-Search">Semantic Search</a></summary>

  - [How It Works](Semantic-Search#how-it-works)
  - [Requirements](Semantic-Search#requirements)
  - [Basic Usage](Semantic-Search#basic-usage)
  - [Managing Embeddable Content](Semantic-Search#managing-embeddable-content)
  - [Technical Details](Semantic-Search#technical-details)
  </details>

- <details open><summary><a href="Advanced-Workflows">Advanced Workflows</a></summary>

  - [Tag Prefix Filtering](Advanced-Workflows#tag-prefix-filtering)
  - [Content-Aware Action Workflows](Advanced-Workflows#content-aware-action-workflows)
  - [Shell Function Stubs](Advanced-Workflows#shell-function-stubs---direct-script-access)
  - [FTS Column Filtering](Advanced-Workflows#fts-column-filtering)
  - [Advanced Environment Variable Management](Advanced-Workflows#advanced-environment-variable-management)
  - [Building a Knowledge Management System](Advanced-Workflows#building-a-knowledge-management-system)
  - [Advanced File Import Patterns](Advanced-Workflows#advanced-file-import-patterns)
  - [Integration with Other Tools](Advanced-Workflows#integration-with-other-tools)
  </details>

- <details open><summary><a href="Editor-Integration">Editor Integration</a></summary>

  - [Integration Options](Editor-Integration#integration-options)
  - [Neovim Plugin](Editor-Integration#neovim-plugin-recommended)
  - [Built-in LSP Server](Editor-Integration#built-in-lsp-server)
  - [IntelliJ Platform Plugin](Editor-Integration#intellij-platform-plugin)
  - [Language Support and Filtering](Editor-Integration#language-support-and-filtering)
  - [Universal Snippet System](Editor-Integration#universal-snippet-system)
  </details>

</details>

<details open>
<summary><b>Agent & Automation</b></summary>

- <details open><summary><a href="Agent-Integration">Agent Integration</a></summary>

  - [CLI as API](Agent-Integration#cli-as-api)
  - [Programmatic Output Flags](Agent-Integration#programmatic-output-flags)
  - [Agent Memory (_mem_)](Agent-Integration#agent-memory-with-_mem_)
  - [Bulk Import](Agent-Integration#bulk-import)
  - [Integration Patterns](Agent-Integration#integration-patterns)
  - [JSON Schema Reference](Agent-Integration#json-schema-reference)
  </details>

</details>

<details open>
<summary><b>Reference</b></summary>

- <details open><summary><a href="Configuration">Configuration</a></summary>

  - [Configuration Methods](Configuration#configuration-methods)
  - [Configuration File](Configuration#configuration-file)
  - [Environment Variables](Configuration#environment-variables)
  - [FZF Configuration](Configuration#fzf-configuration)
  - [Shell Script Configuration](Configuration#shell-script-configuration)
  - [Base Paths Configuration](Configuration#base-paths-configuration)
  - [Command-Line Options](Configuration#command-line-options)
  - [Database Configuration](Configuration#database-configuration)
  </details>

</details>

<details open>
<summary><b>Support</b></summary>

- <details open><summary><a href="Troubleshooting">Troubleshooting</a></summary>

  - [Installation Issues](Troubleshooting#installation-issues)
  - [Database Issues](Troubleshooting#database-issues)
  - [Search Issues](Troubleshooting#search-issues)
  - [Content Type Issues](Troubleshooting#content-type-issues)
  - [Shell Script Issues](Troubleshooting#shell-script-issues)
  - [Template Interpolation Issues](Troubleshooting#template-interpolation-issues)
  - [File Import Issues](Troubleshooting#file-import-issues)
  - [LSP Integration Issues](Troubleshooting#lsp-integration-issues)
  - [Debug Mode](Troubleshooting#debug-mode)
  </details>

- <details open><summary><a href="Development">Development</a></summary>

  - [Getting Started](Development#getting-started)
  - [Project Structure](Development#project-structure)
  - [Running Tests](Development#running-tests)
  - [Development Commands](Development#development-commands)
  - [Contributing](Development#contributing)
  - [Release Process](Development#release-process)
  - [Architecture Details](Development#architecture-details)
  </details>

</details>
