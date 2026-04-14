# Analysis Signals

Use these heuristics when reading a Figma design. Extract stable evidence, not guesses.

## Signal Mapping

| Figma signal | What it can tell you | Where to record it | What not to assume |
| --- | --- | --- | --- |
| Repeated fills and text styles | Token candidates | `design_analysis.md` → `## Visual Token Candidates` | Final theme naming is not yet decided |
| Component sets and variants | Primitive inventory, states | `design_analysis.md` → `## Primitive Inventory` | Final component API |
| Auto layout direction, gap, padding | Spacing rhythm and layout rules | `design_analysis.md`, `page_spec.md` | Exact CSS implementation |
| Constraints and alternate frames | Responsive clues | `page_spec.md` → `## Responsive Notes` | Fully validated breakpoints |
| Repeated grouped structures | Pattern candidates | `design_analysis.md` → `## Pattern Inventory` | Whether they should become one code component |
| Prototype links and overlays | Interaction hints | `page_spec.md` → `## State Model` | Full behavior logic or data flow |
| Asset layers and export flags | Asset requirements | `asset_manifest.md` | Final optimization pipeline |

## Confidence Heuristics

Use `high` confidence when:
- the same signal repeats in multiple places
- component variants are explicit
- desktop and mobile frames both exist
- naming and structure are consistent

Use `medium` confidence when:
- the pattern is visually strong but not named cleanly
- only one frame exists but layout logic is still obvious
- states are partially visible

Use `low` confidence when:
- interactions are implied but not shown
- responsive behavior is absent
- the scope mixes multiple unfinished concepts
- the design is inconsistent across sibling frames

## Extraction Rules

### Token Rules
- Promote a value to token candidate only if it is repeated or clearly semantic
- Prefer semantic roles like `background`, `primary`, `muted`, `border`
- Do not create token candidates for every one-off decorative value

### Primitive Rules
- Treat explicit component instances and recurring low-level UI as primitives
- Keep primitives small: button, input, badge, card, tabs, avatar, dialog trigger
- Do not label a full hero section or pricing block as a primitive

### Pattern Rules
- A pattern is a repeated composition of primitives with a stable purpose
- Good examples: hero, filter toolbar, stat card row, FAQ block, pricing tier card
- If a structure appears once and carries page-specific content, record it as a page section first, not a reusable pattern by default

### Page Rules
- Record section order, user path, CTA strategy, and page-level states
- Preserve Figma traceability with node names when it helps later implementation
- Keep page goals and user tasks explicit

## Failure Modes to Avoid

- Converting every raw pixel value into a token candidate
- Confusing a page section with a reusable pattern
- Inferring hover, focus, or loading states from style imagination alone
- Writing implementation code inside the spec
- Treating a whole file as one scope when the user only needs one frame
