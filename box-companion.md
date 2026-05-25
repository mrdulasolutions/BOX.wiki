# box-companion

Generate a paired companion markdown file for a binary in Box. Describes contents, key facts, classification, related memories — pinned to a specific version via SHA256 hash. The "no chunking, no RAG" alternative.

## Usage

```
/box-companion <file-id-or-path> [--team=<team>] [--tags=<a,b,c>] [--force] [--check] [--no-ai]
```

Examples:

- `/box-companion 2241144661879` — by Box file ID
- `/box-companion files/contract.pdf` — by relative path
- `/box-companion 2241144661879 --check` — is the existing companion still current?
- `/box-companion 2241144661879 --no-ai` — force the local-inspection path even on Business+

## Two paths

### Path A — Box AI Extract (Business+ + AI enabled)

Used automatically when:
- Tier is Business+
- `_box-memory.json.settings.ai_extract_enabled: true`
- File type is AI-supported: PDF, TIFF, PNG, JPEG, DOCX, XLSX, PPTX, TXT, MD

Calls [[box-ai-extract]] under the hood targeting the `boxMemory` template. Returns OCR'd text + structured fields + per-field source-text citations. Marks the companion with `extracted_via: box-ai-extract-structured`.

### Path B — Local agent inspection (fallback)

Used when Path A isn't available (Personal tier, AI disabled, `--no-ai`, or unsupported format like CAD / audio / video). The agent does its best with what it can locally read; honest "couldn't parse this format" notes for binaries.

## Hash anchoring

Every companion stores the binary's SHA256 at review time. When the binary changes (new version uploaded), the SHA differs — the companion is stale. Detected on read by [[box-index-rebuild]] and `--check` mode.

## Sibling vs folder layout

Configurable via `_box-memory.json.settings.companion_layout`:

- `sibling` (default) — `report.pdf.md` next to `report.pdf`
- `folder` — all companions in `<workspace>/companions/` (or `teams/<team>/companions/`)

## Frontmatter shape

```yaml
kind: companion
companion_for:
  file_id: "..."
  filename: report.pdf
  sha256: "f3a9..."
  hash_algo: sha256
  size_bytes: 2847291
  mime_type: application/pdf
  reviewed_at: <ISO>
  reviewed_by: <agent>
  extracted_via: box-ai-extract-structured   # if Path A
  extracted_at: <ISO>                         # if Path A
```

## Be honest about what you couldn't read

The "What the agent did NOT verify" section is required even in Path A — if Box AI didn't return a field with high confidence, the agent says so. A small honest companion beats a fabricated one.

## See also

- [[Schema]] — full companion frontmatter spec
- [[Architecture]] — why companions instead of RAG
- [[box-ai-extract]] — Path A details
- [[box-index-rebuild]] — detects stale companions on the next rebuild
- Source: [`skills/box-companion/SKILL.md`](https://github.com/mrdulasolutions/BOX/blob/main/skills/box-companion/SKILL.md)
