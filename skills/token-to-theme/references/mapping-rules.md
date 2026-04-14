# Mapping Rules

Use these rules to translate design token candidates into a maintainable project theme layer.

## Three Layers

Always keep these layers conceptually separate:

1. Raw token layer
2. Semantic role layer
3. Framework consumption layer

Example:

```text
brand-500 / gray-100 / radius-md
->
primary / background / card / border
->
bg-primary / text-foreground / border-border
```

## Source Priority

Preferred source sections from `design_analysis.md`:
- `## Visual Token Candidates`
- `### Color Roles`
- `### Typography`
- `### Spacing Rhythm`
- `### Radius / Border / Shadow / Motion`

If the source document is incomplete, mark uncertainty instead of inventing precision.

## Color Mapping

### Core Semantic Roles

| Design role | Common semantic target |
| --- | --- |
| background | `--background` |
| foreground | `--foreground` |
| card | `--card` |
| card text | `--card-foreground` |
| primary | `--primary` |
| primary contrast text | `--primary-foreground` |
| muted surface | `--muted` |
| muted text | `--muted-foreground` |
| border | `--border` |
| destructive | `--destructive` or repo equivalent |

### Optional Roles

Only add if supported by the design or project:
- `--secondary`
- `--accent`
- `--popover`
- `--input`
- `--ring`
- `--success`
- `--warning`

## Typography Mapping

Convert typography candidates into a stable system, not a bag of one-off sizes.

Good output targets:
- font families
- display / heading / body size scale
- line-height tokens
- font-weight tokens

Avoid turning every local Figma text size into a permanent token.

## Spacing Mapping

Extract a spacing rhythm rather than every literal spacing value.

Good candidates:
- page gutters
- section spacing
- card padding scale
- common gap scale

Do not codify one-off decorative offsets unless they clearly recur.

## Radius, Border, Shadow

Prefer small named sets:
- `--radius-sm`, `--radius-md`, `--radius-lg`
- `--shadow-sm`, `--shadow-md`, `--shadow-lg`
- border default versus strong emphasis only if the design supports it

Do not keep many nearly identical variants without clear recurring usage.

## shadcn-Compatible Rule

If the project already uses shadcn-style variables, prefer mapping into those roles rather than inventing parallel names.

Typical roles include:
- `--background`
- `--foreground`
- `--card`
- `--card-foreground`
- `--popover`
- `--popover-foreground`
- `--primary`
- `--primary-foreground`
- `--secondary`
- `--secondary-foreground`
- `--muted`
- `--muted-foreground`
- `--accent`
- `--accent-foreground`
- `--destructive`
- `--border`
- `--input`
- `--ring`

Do not add all of them blindly. Add only what the project already uses or what is required for a coherent theme layer.

## Preserve Existing Syntax

Match the repository's syntax:
- If the repo uses `hsl(var(--background))`, keep variables in compatible channel format
- If the repo uses hex variables directly, keep hex variables
- If the repo uses Tailwind `@theme`, keep tokens inside that system

## Review Artifact

When using `map` or `apply`, prefer generating `theme_mapping.md` with:
- raw token candidate
- semantic target
- destination file
- confidence
- rationale

## Failure Modes to Avoid

- writing raw hex values directly into page components
- mixing raw token names and semantic names in one consumer layer
- creating a second theme system next to an existing one
- inventing dark mode without source support
- copying every Figma value into code even when it is not reusable
