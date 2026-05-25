# box-ai-recall

Semantic Q&A over memory contents using Box AI. Wraps Box's `/2.0/ai/ask` endpoint — multi-doc Q&A across up to 25 files (Business+) or Hub-indexed Q&A across up to 20,000 files (Enterprise Plus). Returns answers with citations.

## Usage

```
/box-ai-recall <question> [--scope=<team|workspace|file-ids>] [--mode=multi-doc|hub] [--limit=<n>]
```

Examples:

- `/box-ai-recall what did we decide about JWT vs sessions?` — whole-workspace Q&A
- `/box-ai-recall summarize open tasks --scope=team --team=engineering`
- `/box-ai-recall --file-ids=12345,67890 what are the consistent themes?`
- `/box-ai-recall --mode=hub which contracts mention force-majeure?` — Hubs Q&A (Enterprise Plus)

## Prerequisites

1. Business+ tier (gated by AI Units)
2. `_box-memory.json.settings.ai_recall_enabled: true` — opt-in (default `false`)
3. Official Box MCP at `mcp.box.com` ([[Box MCP Setup]])
4. OAuth scope `ai.readwrite` granted

## Routing

| Workspace type | Tier | Path |
|---|---|---|
| Folder-backed | Business+ | Multi-doc Q&A, up to 25 files |
| Hub-backed | Enterprise Plus | Hubs Q&A, up to 20,000 files (no DIY chunking) |

If `--mode=hub` is requested but tier doesn't support → falls back to multi-doc with a clear message.

## Hub warm-up window

A freshly-created Hub or recently-added items take ~10 minutes to index before AI Ask returns non-empty results ([[Operational Notes]] Note 7). The skill detects via `hub.created_at` / `last_item_added_at` and auto-falls-through to multi-doc Q&A when in the warm-up window.

## File set construction (multi-doc mode)

1. Apply scope filter (`--scope=`, `--team=`)
2. Walk the relevant `_index.json` for matching entries
3. Apply additional filters (`--kind=`, `--tag=`)
4. Cap at 25 files (Box's hard limit for multi-doc Ask)
5. If exceeds 25, sort by `updated_at` desc and take top 25; inform user

## Returns

- Answer with citations (`include_citations: true` always set)
- Per-citation: `file_id` → mapped back to memory ID + title via index reverse-lookup
- AI Unit consumed (if API surfaces it)
- Model used

## AI Unit cost

Each call consumes at least 1 unit. Cost scales with input file count + prompt complexity. Specific rate not publicly published — see [[Box AI Units]] for the per-plan allocation matrix.

## When NOT to use

- Exact ID / wikilink / slug lookup → use [[box-recall]] (free, instant)
- Personal tier → no AI access; falls back gracefully to local recall
- Opted out (`ai_recall_enabled: false`)
- Cross-folder query over a Hub-backed workspace during warm-up window — auto-falls-through

## See also

- [[Hubs Workspaces]] — how Hub-mode routing works
- [[Box AI Integration]] — broader context on Box AI in this plugin
- [[Box AI Units]] — cost model
- [[box-recall]] — the local-only alternative
- Source: [`skills/box-ai-recall/SKILL.md`](https://github.com/mrdulasolutions/BOX/blob/main/skills/box-ai-recall/SKILL.md)
