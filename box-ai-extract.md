# box-ai-extract

Extract structured metadata from a binary file using Box AI Extract Structured. Replaces "couldn't parse this format" stubs in companions with OCR + schema-driven extraction for PDFs / TIFF / PNG / JPEG / Office docs. Returns extracted fields with confidence and source-text citations.

## Usage

```
/box-ai-extract <file-id> [--template=<template-key>] [--fields=<spec>] [--apply-template]
```

Examples:

- `/box-ai-extract 2241144661879` — uses the default `boxMemory` template
- `/box-ai-extract 12345 --template=contractFields` — explicit template
- `/box-ai-extract 12345 --fields=parties,effective_date,renewal` — ad-hoc fields (no template)
- `/box-ai-extract 12345 --apply-template` — also writes the extracted values as a metadata instance on the file

## Two extraction modes

### With a template

Pass `--template=<key>` (default `boxMemory`). Box AI returns fields matching the template schema. The plugin maps results to companion frontmatter.

The canonical `boxMemory` template fields:
- `memory_id`, `slug`, `title`, `kind` (enum), `status` (enum)
- `team`, `agent`, `tags`
- `companion_for_file_id`, `sha256`
- `created_at`, `updated_at`

### Ad-hoc fields

Pass `--fields=parties,effective_date,...` for one-off extraction. Each field name doubles as the description; Box AI infers what to extract.

## Supported file formats

| Format | Behavior |
|---|---|
| PDF | Full text + OCR |
| TIFF / PNG / JPEG | OCR |
| DOCX / XLSX / PPTX | Text extraction |
| TXT / MD / code | Text extraction |
| CAD (DWG, DXF, RVT) | **Not supported** — sparse companion |
| Audio / video | **Not supported** — sparse companion |
| Encrypted / password-protected | **Not supported** — sparse companion |

For unsupported formats, the skill returns a clear "format unsupported" error; [[box-companion]] falls back to local-inspection Path B.

## `include_reference` citations

The skill always passes `include_reference: true` (Box added this in March 2026). Each extracted field comes back with the source-text excerpt it was extracted from. Used in companion frontmatter under `sources:`.

## When called by box-companion

The typical entry point is [[box-companion]] invoking this skill internally on Business+. Users rarely call `box-ai-extract` directly unless they want extracted fields without a companion (e.g., "extract just the dates from this contract").

## AI Unit cost

Per-call cost varies by file size and field count. See [[Box AI Units]] for the per-plan allocation.

## See also

- [[box-companion]] — primary caller
- [[Box AI Integration]] — broader Box AI context
- [[Box AI Units]] — cost model
- [[Schema]] — the `boxMemory` template definition
- Source: [`skills/box-ai-extract/SKILL.md`](https://github.com/mrdulasolutions/BOX/blob/main/skills/box-ai-extract/SKILL.md)
