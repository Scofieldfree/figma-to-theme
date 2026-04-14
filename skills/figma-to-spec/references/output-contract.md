# Output Contract

Use this contract to keep Figma analysis human-readable and stable enough for downstream automation.

## Recommended Location

Default output directory:

```text
docs/design/<scope_slug>/
```

Examples:

```text
docs/design/homepage/
docs/design/pricing-page/
docs/design/hero-section/
```

If the repository already has an established folder for specs or design docs, use that instead of forcing a new path.

## Required Files

| File | Required | Purpose |
| --- | --- | --- |
| `design_analysis.md` | Yes | Visual system, primitive inventory, pattern inventory, risks |
| `page_spec.md` | Yes for `section-spec` and `full-spec`; optional for `tokens` | Page or section behavior, structure, states, responsive notes |
| `asset_manifest.md` | Optional | Images, icons, illustrations, missing assets, export requirements |
| `open_questions.md` | Optional | Unknowns that block implementation or reduce confidence |

## Metadata Block

Each output file should start with a stable metadata section near the top.

```md
## Metadata
- Source: Figma MCP
- Mode: full-spec
- Scope: Marketing Homepage / Hero
- Input scope: responsive set
- Figma URLs:
  - https://www.figma.com/design/FILEKEY/Growth-Site-v2?node-id=123-456
  - https://www.figma.com/design/FILEKEY/Growth-Site-v2?node-id=123-789
- Figma file: Growth Site v2
- Figma fileKey: `FILEKEY`
- Figma nodes:
	- Hero / Desktop
	- Hero / Tablet
	- Hero / Mobile
- Figma nodeIds:
  - `123:456`
  - `123:789`
- Captured via MCP tools:
  - `get_design_context`
  - `get_metadata`
  - `get_screenshot`
- Screenshot references:
  - `docs/design/homepage/figma-hero-desktop.png`
- Evidence completeness: desktop + tablet + mobile; no hover states
- Target stack: Vue3 + Tailwind + shadcn/ui + Vite
- Confidence: medium
- Handoff safety: safe for token-to-theme; not safe for direct page-builder implement
```

Use `high`, `medium`, or `low` confidence.
If confidence is not high, explain why in the file body.

The metadata block is required provenance, not optional decoration.
If the originating Figma URL(s), `fileKey`, or `nodeId` set cannot be preserved, the output is not implementation-ready.

## Stable Section Contract

### `design_analysis.md`

Required top-level sections:
1. `# Design Analysis`
2. `## Metadata`
3. `## Evidence Summary`
4. `## Scope Summary`
5. `## Visual Token Candidates`
6. `## Primitive Inventory`
7. `## Pattern Inventory`
8. `## Design Risks`
9. `## Open Questions`
10. `## Handoff Safety`

### `page_spec.md`

Required top-level sections:
1. `# Page Spec`
2. `## Metadata`
3. `## Evidence Summary`
4. `## Page Goal`
5. `## User Path`
6. `## Section Structure`
7. `## State Model`
8. `## Responsive Notes`
9. `## Implementation Notes`
10. `## Handoff Safety`

### `asset_manifest.md`

Required top-level sections:
1. `# Asset Manifest`
2. `## Metadata`
3. `## Required Assets`
4. `## Export Notes`
5. `## Missing or Ambiguous Assets`

## Scope Rules

- `overview`: may produce only one combined spec if the user prefers brevity
- `overview`: may cover a bounded multi-frame or multi-section set when the nodes belong to the same page or flow
- `tokens`: must still include `## Metadata` and `## Scope Summary`
- `tokens`: usually benefits from comparing repeated or related frames instead of one isolated node
- `section-spec`: `page_spec.md` can describe a single section instead of a full page, and may compare multiple states or breakpoints of that same section
- `section-spec`: do not use a single workspace-sized composite frame as the only evidence without first narrowing to a bounded internal module or related state set
- `full-spec`: should produce both primary files unless the user explicitly asks for inline output only
- `full-spec`: may use a bounded frame set from one page, but should not silently absorb unrelated pages from the same file
- responsive conclusions require responsive evidence; otherwise mark them as inference
- state conclusions require state evidence; otherwise mark them as inference
- `medium` or `low` confidence output with missing state or breakpoint evidence must not be marked safe for direct implementation

## Naming Rules

Keep filenames stable:
- `design_analysis.md`
- `page_spec.md`
- `asset_manifest.md`
- `open_questions.md`

Do not invent new filenames unless the user asks.
Stable filenames make downstream chaining simpler.

## Writing Rules

- Prefer bullets, tables, and short paragraphs over long narrative prose
- Separate facts from inference
- Mark uncertainty explicitly
- Avoid implementation code in these files
- Prefer semantic names over raw Figma node names, but preserve node names where traceability matters
- Preserve the user's original frame URL(s) whenever available
- Record the MCP tools actually used, not just "Figma MCP"
