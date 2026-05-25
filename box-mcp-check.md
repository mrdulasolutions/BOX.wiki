# box-mcp-check

Verify the connected Box MCP server. Confirms whether you're on Box's official remote MCP at `mcp.box.com` (recommended; required for Box AI tools) or a community / deprecated Box MCP. As of v0.1.1, also surfaces harness-specific OAuth setup walkthroughs for non-Claude harnesses (Hermes, OpenClaw, Codex, Cursor, custom).

## Usage

```
/box-mcp-check [--detail] [--harness=auto|claude|hermes|generic]
```

Examples:
- `/box-mcp-check` — quick summary, auto-detect harness
- `/box-mcp-check --detail` — full tool inventory + scope diff vs official MCP
- `/box-mcp-check --harness=hermes` — Hermes-specific OAuth setup walkthrough
- `/box-mcp-check --harness=generic --detail` — generic non-Claude harness flow

### `--harness` flag

Controls which setup narrative the skill surfaces when the MCP is misconfigured. Useful when OAuth fails or `who_am_i` returns 401.

| Value | Use when |
|---|---|
| `auto` (default) | You don't know your harness, or it's working. Skill probes and reports. |
| `claude` | Running under Claude Code or Cowork. Surfaces Settings → Connectors → Box. |
| `hermes` | Running under Hermes. Surfaces Box dev console + `~/.hermes/config.yaml` setup + `auth: oauth` gotcha. |
| `generic` | OpenClaw / Codex / Cursor / custom. Asks for your harness's redirect URI + config path, then walks through. |

If `--harness=auto` detects 401 / `Auth: none` patterns, the skill suggests re-running with the specific harness flag.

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

## Harness-specific behavior

### `--harness=hermes`

Surfaces the Hermes setup, highlighting:

1. **Box doesn't support DCR.** Auto-registration against `mcp.box.com` returns 401. Pre-create a Box Custom App.
2. **`auth: oauth` is required** in `~/.hermes/config.yaml` *in addition to* the `oauth:` credentials block. Without it, `hermes mcp test` reports `Auth: none` and 401s silently — even though credentials parsed.
3. **Post-OAuth reload required.** Hermes loads MCP tools at session start (prompt caching). After OAuth, in-session box-* skills won't see the toolset until `/new` or `/reload-mcp`.

Required redirect URI: `http://127.0.0.1:8723/callback` (exact in the Box dev console).

### `--harness=generic`

Asks three questions before walking through setup:

1. What's your harness's OAuth redirect URI?
2. Where does your harness's MCP config file live?
3. Does your harness need an explicit auth-type flag separate from credentials?

Then runs the Box dev-console flow with the user-provided redirect URI substituted.

### Model floor for setup

OAuth setup involves dev-console navigation, copying credentials, editing YAML, debugging silent failures. **Claude 4.5+ verified.** Weaker models may stall on Hermes's `auth: oauth` gotcha. Workaround: do one-time setup in a Claude 4.5+ session; any model can use the connection afterwards.

## When to use

- After first install
- When AI-powered skills return "tool not found"
- When OAuth fails — 401, `Auth: none`, "client not registered", or any auth error
- When troubleshooting 403 errors on Box AI calls
- When setting up under Hermes, OpenClaw, Codex, Cursor, or any non-Claude harness
- Periodically (it's cheap; running on session start is fine)

## See also

- [[Box MCP Setup]] — full setup walkthrough
- [[Authentication]] — auth modes for non-Claude agents (incl. Hermes section)
- [`references/harness-oauth-setup.md`](https://github.com/mrdulasolutions/BOX/blob/main/references/harness-oauth-setup.md) — per-harness source of truth
- Source: [`skills/box-mcp-check/SKILL.md`](https://github.com/mrdulasolutions/BOX/blob/main/skills/box-mcp-check/SKILL.md)
