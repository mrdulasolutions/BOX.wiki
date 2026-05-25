# box-index-rebuild

Rebuild a folder's `_index.json` (or the workspace-root rollup) from source memory files. Also detects stale companions whose binary hash no longer matches and frontmatter parse errors.

## Usage

```
/box-index-rebuild [<folder-path>] [--check] [--companions-only] [--team=<name>]
```

Examples:
- `/box-index-rebuild` — rebuild every per-folder index + rollup
- `/box-index-rebuild memories/` — single folder only
- `/box-index-rebuild --check` — diagnostic mode; don't write
- `/box-index-rebuild --companions-only` — check companion freshness only
- `/box-index-rebuild --team=engineering` — team subtree only

## What gets rebuilt

For each target folder:
1. List folder contents via Box MCP
2. Parse YAML frontmatter from every `*.md` (excluding `README.md` and `_*.json`)
3. Extract: `id`, `slug`, `title`, `kind`, `status`, `team`, `tags`, `related`, `companion_for`, `sha256`, `created_at`, `updated_at`
4. Build new entry list + inverted maps (`by_id`, `by_slug`, `by_wikilink`, `by_kind`, `by_tag`, `by_status`, `by_companion_for`)
5. Write new `_index.json` as a new version (Box keeps history)
6. After per-folder rebuilds: regenerate workspace-root rollup `_index.json`

## What it detects

- **Stale companions** — companion's stored sha256 differs from binary's current. Marks as `stale: true`; suggests `/box-companion <file_id>` to regenerate.
- **Orphan companions** — binary deleted; companion's `companion_for.file_id` doesn't resolve.
- **Frontmatter parse failures** — captured in `orphans[]` with the specific error.
- **ID collisions** — two files with the same `id` (shouldn't happen; manual editing risk).
- **Slug collisions** — same `slug` across two `status: active` memories.

## Check mode

`--check` does the same scan but doesn't write. Reports drift:
- Entries in current index that don't exist in source (deleted)
- Entries in source missing from current (added)
- Entries with frontmatter that doesn't match current (modified)

Useful before committing to a full rebuild.

## When to use

- After bulk Box-side changes (manual file uploads via web UI, file deletions)
- After detecting recall returning stale/missing results
- After Box AI Extract was run separately and updated memory frontmatter
- Periodically (e.g., weekly cron via your own automation)

## Performance

- One Box GET per file. 200 memories → ~200 GETs. Fast.
- Rollup-only rebuild is much cheaper than full rebuild.
- For 1000+ memory workspaces, run folder-by-folder.

## Don't

- Don't modify memory files during rebuild — index is derived; sources are authoritative.
- Don't delete orphan or frontmatter-error files automatically — surface for user decision.

## See also

- [[Schema]] — the index structure
- [[Operational Notes]] — drift causes (search lag, Box Drive sync, etc.)
- Source: [`skills/box-index-rebuild/SKILL.md`](https://github.com/mrdulasolutions/BOX/blob/main/skills/box-index-rebuild/SKILL.md)
