# Templates

Use these templates when the repository does not already have a stronger review format.

## `theme_mapping.md`

````md
# Theme Mapping

## Metadata
- Source spec:
- Scope:
- Project root:
- Mode:
- Target stack:
- Confidence:

## Current Theme Architecture
- Global style entry:
- Token file:
- Semantic file:
- Tailwind theme file:
- Existing value format:
- shadcn-compatible roles already present:

## Raw Token Mapping
| Source token | Candidate value | Semantic target | Destination | Confidence | Notes |
| --- | --- | --- | --- | --- | --- |
| brand-primary |  | `--primary` | `src/styles/semantic.css` |  |  |
| neutral-bg |  | `--background` | `src/styles/semantic.css` |  |  |
| neutral-text |  | `--foreground` | `src/styles/semantic.css` |  |  |

## Typography Mapping
| Source | Target token | Destination | Notes |
| --- | --- | --- | --- |
| Display |  |  |  |
| H1 |  |  |  |
| Body |  |  |  |

## Spacing / Radius / Shadow Mapping
- Spacing scale:
- Radius set:
- Shadow set:

## File Edit Plan
- File:
  - Why:
  - Change type:

## Risks
- Risk:
- Risk:

## Open Questions
- Question:
- Question:
````

## Minimal Theme Layer Skeleton

Use only if the repository has no stronger existing convention.

### `tokens.css`

```css
:root {
  --brand-50: ;
  --brand-100: ;
  --brand-500: ;
  --neutral-0: ;
  --neutral-50: ;
  --neutral-900: ;

  --radius-sm: ;
  --radius-md: ;
  --radius-lg: ;

  --shadow-sm: ;
  --shadow-md: ;
  --shadow-lg: ;
}
```

### `semantic.css`

```css
:root {
  --background: ;
  --foreground: ;
  --card: ;
  --card-foreground: ;
  --primary: ;
  --primary-foreground: ;
  --muted: ;
  --muted-foreground: ;
  --border: ;
}
```

Convert the placeholders to the repository's existing variable format instead of forcing one format globally.
