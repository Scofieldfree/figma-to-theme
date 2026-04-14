# Usage Examples

Use these prompts to invoke `token-to-theme` consistently.

The key is to provide both a token source and a target project.

## Minimal Prompt Formula

```text
Use token-to-theme.
Token source: <design_analysis.md or token list>
Project root: <app path>
Mode: <audit | map | apply>
Target stack: <optional>
```

## Best-Practice Prompt Formula

```text
Use token-to-theme to map my design tokens into the project theme layer.
Token source: docs/design/<scope>/design_analysis.md
Project root: <app path>
Mode: apply
Target stack: Vue3 + Tailwind + shadcn/ui + Vite
Only modify the theme layer.
Preserve the repository's current variable format and existing shadcn-compatible roles.
If needed, also generate theme_mapping.md so I can review the mapping.
```

## Recommended Prompts

### 1. Audit Existing Theme Layer

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: audit.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
I want to know where the current theme layer lives, what variable format it uses, and what gaps exist before applying any changes.
Do not edit files.
```

### 2. Review Mapping Before Editing

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: map.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate theme_mapping.md first.
Do not touch components or pages.
```

### 3. Apply Theme Tokens to a Vue3 Project

```text
Use token-to-theme to apply the token mapping.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: apply.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Only update tokens.css, semantic.css, global theme files, and required imports.
Do not implement page sections.
```

### 4. Update Existing shadcn Variable Block

```text
Use token-to-theme.
Token source: docs/design/pricing/design_analysis.md
Project root: ./
Mode: apply.
The project already has shadcn-style CSS variables in a global CSS file.
Map the incoming design tokens into the existing semantic roles instead of creating a new token system.
```

### 5. Create a Minimal Theme Layer If Missing

```text
Use token-to-theme.
Token source: docs/design/hero/design_analysis.md
Project root: ./
Mode: apply.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
If the project has no dedicated theme layer yet, create the smallest maintainable setup for tokens.css and semantic.css, then wire them into the existing style entry.
```

### 6. Keep It Reviewable

```text
Use token-to-theme.
Token source: docs/design/dashboard/design_analysis.md
Project root: ./
Mode: apply.
Also generate theme_mapping.md.
Separate raw tokens from semantic roles and tell me exactly which files own each layer.
```

## Good vs Bad Requests

### Good

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: apply.
Only modify the theme layer.
```

Why it works:
- clear source of truth
- clear code target
- clear editing boundary

### Bad

```text
Take the Figma colors and restyle the whole app.
```

Why it fails:
- no stable token source
- no bounded edit scope
- implementation and theme mapping mixed together

## Suggested Sequence

A reliable sequence is:

1. Run `figma-to-spec`
2. Review `design_analysis.md`
3. Run `token-to-theme`
4. Review `theme_mapping.md` if generated
5. Start page or section implementation

For a fixed end-to-end recipe, especially when `design_analysis.md` came from multiple related frames or sections, see [chaining-examples.md](chaining-examples.md).

## Default Recommendation

If you are unsure, start here:

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: map.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate theme_mapping.md and stop before editing code.
```
