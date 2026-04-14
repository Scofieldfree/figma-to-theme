# Chaining Examples

Use this reference when `token-to-theme` consumes the output of `figma-to-spec`.

The goal is to make the handoff predictable: bounded Figma scope first, stable intermediate spec second, theme mapping third.

## Canonical Sequence

Recommended order:

1. Run `figma-to-spec` on a bounded node set
2. Review `design_analysis.md`
3. Run `token-to-theme` in `map` mode
4. Review `theme_mapping.md`
5. Run `token-to-theme` in `apply` mode
6. Run `page-builder` in `plan` or `implement` mode

This prevents theme work from being driven by raw Figma values directly.

## Default Contract Between the Two Skills

`token-to-theme` should primarily consume these sections from `design_analysis.md`:
- `## Metadata`
- `## Scope Summary`
- `## Visual Token Candidates`
- `## Design Risks`
- `## Open Questions`

If `design_analysis.md` came from a multi-frame or multi-section set, that is acceptable.
In fact, it is often better because token candidates and state clues are less fragile.

## Chain Pattern 1: Responsive Page Set

Use this when a single page has desktop, tablet, and mobile variants.

### Step 1: Extract Spec

```text
Use figma-to-spec on these related frames:
- Homepage / Desktop
- Homepage / Tablet
- Homepage / Mobile
Scope: bounded responsive set from one page only.
Mode: full-spec.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate `design_analysis.md` and `page_spec.md`.
Use all three frames together to improve token and responsive extraction accuracy.
Do not write code.
```

### Step 2: Review Mapping

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: map.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
This spec came from desktop, tablet, and mobile frames of the same page.
Generate `theme_mapping.md`.
Prioritize stable semantic roles over one-off responsive values.
Do not edit application code yet.
```

### Step 3: Apply Theme Layer

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: apply.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Apply the reviewed mapping to the project's theme layer only.
Update tokens.css, semantic.css, or the existing shadcn-compatible global theme files as appropriate.
Do not implement page sections.
```

### Step 4: Implement One Section First

```text
Use page-builder.
Source spec: docs/design/homepage/page_spec.md
Supporting files: docs/design/homepage/design_analysis.md, docs/design/homepage/theme_mapping.md
Project root: ./
Scope: Hero section only.
Mode: implement.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Implement only the Hero section first.
```

## Chain Pattern 2: State-Rich Module

Use this when the module has default, expanded, active, loading, or error states.

### Step 1: Extract State-Aware Spec

```text
Use figma-to-spec on this bounded state set:
- Filter Bar / Default
- Filter Bar / Expanded
- Filter Bar / Active Filter
- Filter Bar / Error
Scope: one module across related states only.
Mode: section-spec.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate `design_analysis.md` and `page_spec.md`.
Capture state clues and reusable token candidates, but stop at spec.
```

### Step 2: Theme Review First

```text
Use token-to-theme.
Token source: docs/design/filter-bar/design_analysis.md
Project root: ./
Mode: map.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
The source spec includes several UI states for the same module.
Generate `theme_mapping.md` and identify which states require semantic colors such as destructive or warning.
Do not edit components.
```

### Step 3: Implement the Module

```text
Use page-builder.
Source spec: docs/design/filter-bar/page_spec.md
Supporting files: docs/design/filter-bar/design_analysis.md, docs/design/filter-bar/theme_mapping.md
Project root: ./
Scope: Filter Bar module only.
Mode: implement.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Focus on states and responsive behavior from the spec.
```

## Chain Pattern 3: Multi-Section Landing Page

Use this when token extraction from one section would be too thin.

### Step 1: Extract Across Key Sections

```text
Use figma-to-spec on these related sections from the same landing page:
- Hero
- Feature Grid
- Pricing
- FAQ
Scope: bounded multi-section set from one page only.
Mode: full-spec.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate `design_analysis.md` and `page_spec.md`.
Use the set to improve token and pattern extraction accuracy.
Do not include unrelated pages.
```

### Step 2: Map Theme Layer

```text
Use token-to-theme.
Token source: docs/design/landing-page/design_analysis.md
Project root: ./
Mode: map.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
This token source comes from multiple sections of the same landing page.
Generate `theme_mapping.md` and separate raw design tokens from semantic roles.
```

### Step 3: Implement Bounded Section Pack

```text
Use page-builder.
Source spec: docs/design/landing-page/page_spec.md
Supporting files: docs/design/landing-page/design_analysis.md, docs/design/landing-page/theme_mapping.md
Project root: ./
Scope: Hero + Feature Grid + FAQ.
Mode: implement.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Implement only this bounded section pack.
```

## Review-First Variant

If you want human approval between each stage, use this order:

1. `figma-to-spec` with `full-spec`
2. Approve `design_analysis.md`
3. `token-to-theme` with `map`
4. Approve `theme_mapping.md`
5. `token-to-theme` with `apply`

This is the safest path when the design language is still evolving.

## Fast Path Variant

If the spec is already trusted and the project theme layer is simple:

1. `figma-to-spec` with `full-spec`
2. `token-to-theme` with `apply`

Use this only when:
- scope is well bounded
- existing theme architecture is simple
- the repo already uses semantic variables cleanly

## What Not to Pass Through

Do not treat these as direct theme inputs:
- section order from `page_spec.md`
- page-specific CTA copy
- one-off illustration colors that do not recur
- decorative offsets or isolated layout hacks

Theme mapping should mainly consume reusable visual signals, not page composition details.

## Default Recommendation

If you are unsure, use this exact chain:

### Step 1

```text
Use figma-to-spec on these related frames:
- Homepage / Desktop
- Homepage / Mobile
- Homepage / Open Menu
Scope: bounded multi-frame set from one page only.
Mode: full-spec.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate `design_analysis.md` and `page_spec.md`.
Do not write code.
```

### Step 2

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: map.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate `theme_mapping.md`.
Use the multi-frame spec to derive stable semantic roles, then stop before editing code.
```

### Step 3

```text
Use token-to-theme.
Token source: docs/design/homepage/design_analysis.md
Project root: ./
Mode: apply.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Apply only the reviewed theme-layer changes.
Do not implement sections or components.
```

### Step 4

```text
Use page-builder.
Source spec: docs/design/homepage/page_spec.md
Supporting files: docs/design/homepage/design_analysis.md, docs/design/homepage/theme_mapping.md
Project root: ./
Scope: Hero section only.
Mode: implement.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Implement only the Hero section.
```
