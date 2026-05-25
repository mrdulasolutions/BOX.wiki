# box-mcp-check

Verify the connected Box MCP server. Confirms whether you're on Box's official remote MCP at `mcp.box.com` (recommended; required for Box AI tools) or a community / deprecated Box MCP.

## Usage

```
/box-mcp-check [--detail]
```

## What it checks

1. `who_am_i` — Box MCP identity, user email, enterprise ID, OAuth scopes
2. MCP variant detection:
   - `box-remote-mcp` at `mcp.box.com` → **official** (recommended)
   - `box/mcp-server-box` self-hosted → **deprecated** by Box
   - `hmk/box-mcp-server` or other GitHub community repos → **community**
3. Tool inventory — verifies the official-MCP tools are present:
   - Core: `who_am_i`, `list_folder_content_by_folder_id`, `upload_file`, `get_file_content`, `search_files_keyword`, `create_metadata_template`, `set_file_metadata`
   - Box AI: `box_ai_ask`, `box_ai_extract_structured`, `box_ai_agents_*`
   - Hubs: `list_hubs`, `create_hub`, Hub item management
4. OAuth scopes: `root_readwrite`, `ai.readwrite`, `docgen.readwrite`

## Status verdicts

- **PASS** — official MCP, all Box AI tools available
- **DEGRADED** — alternate MCP works for basics; AI / Hubs / Doc Gen unavailable
- **INCOMPATIBLE** — missing core tools; plugin can't function

## Upgrade flow (if not on official)

When the skill detects a non-official MCP, it surfaces step-by-step instructions:

1. In your platform's settings (Claude Code / Cowork) → Connectors → Box
2. In Box Admin Console → Integrations → enable "Box MCP server" predefined integration
3. Grant scopes: `root_readwrite`, `ai.readwrite`, `docgen.readwrite`
4. Disconnect current Box MCP, then reconnect — new official MCP available

## When to use

- After first install
- When AI-powered skills return "tool not found"
- When troubleshooting 403 errors on Box AI calls
- Periodically (it's cheap; running on session start is fine)

## See also

- [[Box MCP Setup]] — full setup walkthrough
- [[Authentication]] — auth modes for non-Claude agents
- Source: [`skills/box-mcp-check/SKILL.md`](https://github.com/mrdulasolutions/BOX/blob/main/skills/box-mcp-check/SKILL.md)
