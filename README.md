# Code Search Tools Bundle

This bundle collects the four code-search components referenced by the local rules:

- `fast-context`
- `semble-search`
- `ace-codebase-search`
- `CodeGraph MCP`

## Contents

- `skills/fast-context`
- `skills/semble-search`
- `skills/ace-codebase-search`
- `mcp/codex-codegraph.toml`
- `mcp/claude-mcp-codegraph.json`
- `mcp/claude-settings-codegraph-permissions.json`

## GitHub Links

- `fast-context`: https://github.com/oulkurt/fast-context-skill
- `fast-context` upstream core: https://github.com/SammySnake-d/fast-context-mcp
- `semble-search`: https://github.com/MinishLab/semble
- `ace-codebase-search`: https://github.com/jswysnemc/ace-tool-rs
- `CodeGraph MCP`: https://github.com/colbymchenry/codegraph

## Install

Copy the three skill directories into the target skills directory:

```sh
cp -a skills/fast-context skills/semble-search skills/ace-codebase-search ~/.claude/skills/
```

Add the CodeGraph MCP snippet from `mcp/codex-codegraph.toml` to `~/.codex/config.toml` when using Codex.

For Claude-style MCP configuration, merge `mcp/claude-mcp-codegraph.json` into the relevant `.mcp.json`.

If the host uses Claude Code tool permissions, merge the `allow` entries from `mcp/claude-settings-codegraph-permissions.json` into `~/.claude/settings.json`.

## Environment

`fast-context` expects `WINDSURF_API_KEY` to be available in the shell environment.

```sh
export WINDSURF_API_KEY="<your-windsurf-api-key>"
```
