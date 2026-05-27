---
name: semble-search
description: Semantic codebase search through the local Semble CLI. Use when Codex needs to find implementations, understand unfamiliar code, locate symbols by intent, discover related code, or search code/docs/config without using MCP.
---

# Semble Search

Use the local `semble` command for semantic code search. This skill is CLI-only: do not configure, start, or call Semble through MCP.

## Preflight

Check availability when uncertain:

```bash
command -v semble
```

If missing, install the CLI without MCP extras:

```bash
uv tool install semble
```

For a one-off command without installation:

```bash
uvx --from semble semble search "query" /absolute/path/to/project
```

Never run bare `semble`; use an explicit subcommand. In the current CLI, valid subcommands are `search`, `find-related`, `init`, and `savings`.

## Search Workflow

Prefer Semble when file locations are unknown or the query is semantic:

```bash
semble search "authentication flow" /absolute/path/to/project
semble search "save model to disk" /absolute/path/to/project --top-k 10
semble search "save_pretrained" /absolute/path/to/project
```

Indexing is automatic in CLI mode. `search` and `find-related` build an in-memory index for the requested path or git URL at command startup, use it for that single command, then exit. The current CLI does not expose a separate persistent index file or reusable `--index` workflow.

By default, Semble searches code. If docs, config, or Markdown are relevant, add `--include-text-files`:

```bash
semble search "deployment guide" /absolute/path/to/project --include-text-files
semble search "database host port" /absolute/path/to/project --include-text-files --top-k 10
```

`--include-text-files` can be much slower on repositories with large generated directories such as `target/`, `node_modules/`, or vendored artifacts. Prefer normal code search first, then retry with `--include-text-files` only when non-code files are actually needed.

Do not use `semble index`, `--index`, or `--content`; they are not supported by the current CLI shown by `semble --help`.

## Related Code

Use `find-related` when a search result points to a promising location and similar implementations may exist elsewhere:

```bash
semble find-related src/auth.py 42 /absolute/path/to/project
semble find-related src/auth.py 42 /absolute/path/to/project --top-k 10
semble find-related src/auth.py 42 /absolute/path/to/project --include-text-files
```

Pass the `file_path` and 1-based line number from a prior Semble result.

## Output Handling

`semble search` prints text results, not JSON. Each result is numbered and includes `path:start_line-end_line`, a score, and a snippet in a fenced code block. Use the shown path and line numbers as the source reference. Inspect full files only when the returned snippet is not enough.

The score is useful for ranking within one query, but do not compare score values across unrelated queries as if they were calibrated probabilities.

Use `rg` instead of Semble for exhaustive literal matching, exact error strings, or all references to a known identifier.

## Remote Repositories

Semble accepts HTTPS git URLs:

```bash
semble search "save model to disk" https://github.com/MinishLab/model2vec
```

Use local paths for private or already-cloned repositories unless the user explicitly asks to search a remote URL.
