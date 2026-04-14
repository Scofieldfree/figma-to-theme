# Templates

Use these templates directly unless the repository already has a stronger spec format.

## `design_analysis.md`

````md
# Design Analysis

## Metadata
- Source: Figma MCP
- Mode:
- Scope:
- Input scope:
- Figma URLs:
- Figma file:
- Figma fileKey:
- Figma nodes:
- Figma nodeIds:
- Captured via MCP tools:
- Screenshot references:
- Evidence completeness:
- Target stack:
- Confidence:
- Handoff safety:

## Evidence Summary
- Observed directly from Figma:
- Inferred for implementation:
- Missing evidence:

## Scope Summary
- Design type:
- Primary objective:
- Main frames analyzed:
- Notes on completeness:

## Visual Token Candidates

### Color Roles
| Role | Candidate value | Usage | Confidence |
| --- | --- | --- | --- |
| background |  |  |  |
| foreground |  |  |  |
| card |  |  |  |
| primary |  |  |  |
| muted |  |  |  |
| border |  |  |  |
| success |  |  |  |
| warning |  |  |  |
| destructive |  |  |  |

### Typography
- Display:
- H1:
- H2:
- H3:
- Body:
- Small:
- Caption:

### Spacing Rhythm
- Page gutters:
- Section spacing:
- Card padding:
- Common gaps:
- Notes:

### Radius / Border / Shadow / Motion
- Radius candidates:
- Border treatment:
- Shadow levels:
- Motion or state clues:

## Primitive Inventory
| Primitive | Found | Figma evidence | Reuse note |
| --- | --- | --- | --- |
| Button |  |  |  |
| Input |  |  |  |
| Card |  |  |  |
| Badge |  |  |  |
| Tabs |  |  |  |
| Dialog / Sheet |  |  |  |

## Pattern Inventory
| Pattern | Purpose | Built from | Repeats | Notes |
| --- | --- | --- | --- | --- |
| Header |  |  |  |  |
| Hero |  |  |  |  |
| Feature Grid |  |  |  |  |
| CTA Section |  |  |  |  |

## Design Risks
- Risk:
- Risk:

## Open Questions
- Question:
- Question:

## Handoff Safety
- Safe for `token-to-theme`:
- Safe for `page-builder` plan mode:
- Safe for `page-builder` implement mode:
- Required follow-up:
````

## `page_spec.md`

````md
# Page Spec

## Metadata
- Source: Figma MCP
- Mode:
- Scope:
- Input scope:
- Figma URLs:
- Figma file:
- Figma fileKey:
- Figma nodes:
- Figma nodeIds:
- Captured via MCP tools:
- Screenshot references:
- Evidence completeness:
- Target stack:
- Confidence:
- Handoff safety:

## Evidence Summary
- Observed directly from Figma:
- Inferred for implementation:
- Missing evidence:

## Page Goal
- Page type:
- Business goal:
- Primary CTA:
- Secondary CTA:

## User Path
1. User sees:
2. User understands:
3. User interacts with:
4. User completes:

## Section Structure
| Order | Section | Purpose | Key primitives | Key patterns | Figma node |
| --- | --- | --- | --- | --- | --- |
| 1 | Header |  |  |  |  |
| 2 | Hero |  |  |  |  |
| 3 | Feature Section |  |  |  |  |

## State Model

### Component States
- Button:
- Input:
- Card / Item:
- Tabs / Filters:

### Page States
- Loading:
- Empty:
- Error:
- Success:

## Responsive Notes
- Desktop behavior:
- Tablet behavior:
- Mobile behavior:
- Structural changes:

## Implementation Notes
- Likely reusable pieces:
- Likely custom pieces:
- Areas requiring manual judgment:
- Areas safe for downstream automation:

## Handoff Safety
- Safe for `token-to-theme`:
- Safe for `page-builder` plan mode:
- Safe for `page-builder` implement mode:
- Required follow-up:
````

## `asset_manifest.md`

````md
# Asset Manifest

## Metadata
- Source: Figma MCP
- Scope:
- Input scope:
- Figma URLs:
- Figma file:
- Figma fileKey:
- Figma nodes:
- Figma nodeIds:
- Captured via MCP tools:
- Screenshot references:

## Required Assets
| Asset | Type | Used in | Export needed | Notes |
| --- | --- | --- | --- | --- |
| Logo | SVG | Header | Yes |  |
| Hero illustration | PNG / SVG | Hero | Yes |  |

## Export Notes
- Preferred formats:
- Resolution or density notes:
- Transparent background requirements:

## Missing or Ambiguous Assets
- Asset:
- Asset:
````
