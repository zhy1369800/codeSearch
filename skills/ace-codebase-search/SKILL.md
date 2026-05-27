---
name: ace-codebase-search
description: Use when an agent needs semantic codebase retrieval through the ace-tool-rs CLI, especially when file locations are unknown or a natural-language query should locate relevant project code.
---

# Ace Codebase Search

Use the local CLI instead of MCP.

## Setup

If credentials are not already persisted, configure them once:

```bash
ace-tool-rs config set --base-url <API_URL> --token <AUTH_TOKEN>
```

Check the config path when needed:

```bash
ace-tool-rs config path
```

## Search Workflow

Use `search-context` with an absolute project root and a natural-language query:

```bash
ace-tool-rs search-context \
  --project-root /absolute/path/to/project \
  --query "Where is authentication handled? Keywords: login auth session"
```

Prefer this command when the relevant files are unknown or the task needs a high-level codebase map. Use exact text search for known identifiers, literal errors, or all references to a specific symbol.

`search-context` automatically indexes the project before searching. If `--project-root` is omitted, the CLI uses the current working directory.

## Index Only

Index without searching:

```bash
ace-tool-rs index --project-root /absolute/path/to/project
```
