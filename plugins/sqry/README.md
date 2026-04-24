# sqry Codex Plugin

Local Codex plugin scaffold for wiring [sqry](https://github.com/verivus-oss/sqry) into Codex as a semantic code-search plugin.

## Contents

- `.codex-plugin/plugin.json`: plugin manifest
- `.mcp.json`: local stdio MCP registration for `sqry-mcp`
- `skills/sqry-codex/SKILL.md`: Codex-specific setup and workflow guidance
- `skills/sqry-semantic-search/SKILL.md`: semantic-search routing and usage guidance

## Quick start

```bash
curl -fsSL https://raw.githubusercontent.com/verivus-oss/sqry/main/scripts/install.sh | bash -s -- --component all
cd /path/to/project
sqry index
```

Then either:

- install this plugin via your local marketplace, or
- register sqry globally with `sqry mcp setup --tool codex`

## Notes

- This plugin assumes `sqry-mcp` is available on `PATH`.
- `sqry` is best for semantic questions about symbols and relationships.
- Keep using `rg` for exact text search.
- The primary docs entrypoint is `https://sqry.dev/docs/`.
