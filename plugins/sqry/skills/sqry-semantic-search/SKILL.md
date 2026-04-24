---
name: sqry-semantic-search
version: 0.1.0
description: |
  Use sqry's AST and graph-based tools for symbol search, caller and callee discovery,
  dependency analysis, trace paths, and other semantic code search tasks in Codex.
---

# sqry Semantic Search

Use this skill when the user needs code understanding by structure rather than raw text.

## Reach for sqry when you need

- The definition of a symbol or all matching symbols by name or kind
- Direct callers, direct callees, or a full call hierarchy
- Trace paths between two symbols
- Dependency impact before a refactor
- Unused symbols, duplicates, cycles, or complexity hotspots
- Grouped semantic search results for RAG or codebase mapping

## Prefer narrower tools first

- Start with `get_definition`, `get_references`, or `semantic_search`
- Use `direct_callers` or `direct_callees` before a deep hierarchy
- Use `dependency_impact` before exporting a large graph
- Use `hierarchical_search` when file-grouped context is more useful than a flat hit list

## Disambiguation rules

- If a symbol name is common, include `file_path` when the tool accepts it.
- If there may be multiple matches, search first and then reuse the exact symbol name.
- Add `path`, `language`, `kind`, or depth limits early to keep the output focused.

## Resource map

- `sqry://meta/manifest`: verify the server and installed version
- `sqry://docs/capability-map`: choose the right tool for the task
- `sqry://docs/tool-guide`: inspect parameters and result shapes
- `sqry://docs/query-syntax`: build structured semantic queries
- `sqry://docs/patterns`: follow common workflow recipes

## When not to use sqry

- Use `rg` for literal text search.
- Use file listing tools for filename discovery.
- Read files directly when you already know the path and just need the source.
