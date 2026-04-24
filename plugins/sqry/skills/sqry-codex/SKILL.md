---
name: sqry-codex
version: 0.1.0
description: |
  Configure and use sqry semantic code search with Codex. Covers install, MCP wiring,
  indexing, and the fastest way to reach the right sqry tools and resources.
---

# sqry for Codex

Use this skill when you want Codex to use sqry for semantic code search instead of relying
only on literal text search.

## What this plugin gives you

- A local `sqry-mcp` server definition in the plugin's `.mcp.json`
- A Codex-specific setup guide for connecting sqry
- A companion semantic-search skill for choosing the right sqry tool

## Setup

Install sqry and its MCP binary, then index the workspace you want to inspect:

```bash
curl -fsSL https://raw.githubusercontent.com/verivus-oss/sqry/main/scripts/install.sh | bash -s -- --component all
cd /path/to/project
sqry index
```

If you prefer the built-in sqry helper, you can also let sqry register itself with Codex:

```bash
sqry mcp setup --tool codex
sqry mcp status
```

## Codex workflow

- Start Codex from the repository you want sqry to analyze.
- Use `rg` for exact text and filename lookups.
- Use sqry when the question is about symbols, structure, callers, callees, dependencies, or paths.
- Pair this with the `sqry-semantic-search` skill for tool-selection guidance.

## Quick routing

- Read `sqry://meta/manifest` first to confirm the server is connected.
- Read `sqry://docs/capability-map` when you need help picking the right sqry tool.
- Read `sqry://docs/tool-guide` when you need parameter details.
- Read `sqry://docs/query-syntax` when you want to build a structured query.

## Troubleshooting

- If tools do not appear, restart Codex after configuring sqry.
- If results are empty or stale, rerun `sqry index`.
- If the workspace changed heavily after an upgrade, rebuild the snapshot before searching again.
