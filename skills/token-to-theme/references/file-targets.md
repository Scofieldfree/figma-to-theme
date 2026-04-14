# File Targets

Use this reference to decide where token-to-theme should write changes.

The main goal is to fit into the repository's existing theme architecture instead of forcing a new one.

## Detection Order

Inspect files in this order:

1. Existing global theme entry
2. Existing dedicated style layer
3. Existing Tailwind theme config
4. Missing theme layer that should be created minimally

## Common Targets

| Situation | Preferred target | Notes |
| --- | --- | --- |
| Existing shadcn-style global CSS block | That existing CSS file | Update in place; do not split files unless needed |
| Existing `src/styles/tokens.css` and `semantic.css` | Those files | Best case; preserve the split |
| Existing `src/assets/styles/` theme files | Those files | Match the current path convention |
| Single global `src/style.css` or `src/assets/main.css` | Update in place or split minimally | Only split if the file is getting too mixed |
| Repo uses Tailwind `@theme` already | That same theme file | Do not introduce a second system |
| Repo uses `tailwind.config.ts` for colors | Update config only if theme lives there already | Avoid dual sources of truth |

## Vue3 + Tailwind + shadcn/ui + Vite Default

If the repository does not already have a stronger convention, prefer:

```text
src/styles/
  tokens.css
  semantic.css
  globals.css
```

With an existing app entry such as:

```text
src/style.css
```

or

```text
src/assets/main.css
```

that imports the style layer.

## Recommended Ownership

### `tokens.css`
Owns raw design variables such as:
- brand scales
- neutrals
- radius
- shadows
- typography scale
- spacing scale

### `semantic.css`
Owns semantic mapping such as:
- `--background`
- `--foreground`
- `--card`
- `--card-foreground`
- `--primary`
- `--primary-foreground`
- `--muted`
- `--muted-foreground`
- `--border`
- optional `--success`, `--warning`, `--destructive`

### `globals.css`
Owns:
- reset or normalize
- body typography
- app background/foreground defaults
- non-token global rules

## Import Wiring

If new theme files are created, wire them into the existing style entry rather than scattering imports across pages.

Preferred pattern:

```css
@import './styles/tokens.css';
@import './styles/semantic.css';
@import './styles/globals.css';
```

Use the repository's existing relative path style.

## Value Format Preservation

Do not convert formats unless necessary.

| Existing format | Preserve as |
| --- | --- |
| HSL channels for shadcn | HSL channels |
| Hex CSS variables | Hex CSS variables |
| OKLCH variables | OKLCH variables |
| Tailwind `@theme` tokens | Tailwind `@theme` tokens |

The skill should adapt the incoming design tokens to the repo, not the repo to the incoming document.

## Safe Editing Boundary

Safe edits:
- variable declarations
- theme imports
- small Tailwind theme wiring changes

Avoid unless user approves:
- broad CSS refactors
- component-level style rewrites
- page-level class replacements
- moving many files just to satisfy a preferred theme architecture
