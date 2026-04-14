# Usage Examples

Use these prompt patterns to invoke `figma-to-spec` consistently.

The goal is to keep the request bounded, explicit about scope, and clear about the desired output mode.

## Minimal Prompt Formula

```text
Use figma-to-spec.
Source: <Figma file/frame/selection>
Scope: <single page | single frame | single section | bounded frame set | bounded section set>
Mode: <overview | tokens | section-spec | full-spec>
Target stack: <optional>
Output: <design_analysis.md | page_spec.md | both>
```

## Best-Practice Prompt Formula

```text
Use figma-to-spec to analyze this Figma design before coding.
Source: <Figma URL or current selection>
Scope: <exact page/frame/section or bounded multi-node set>
Mode: <overview | tokens | section-spec | full-spec>
Target stack: Vue3 + Tailwind + shadcn/ui + Vite
Please generate stable intermediate specs only, not implementation code.
Write the output as `design_analysis.md` and `page_spec.md`.
If something is uncertain, add it under open questions instead of guessing.
```

## Recommended Prompts

### 1. First-Pass Overview

```text
Use figma-to-spec to inspect the current Figma selection before implementation.
Scope: this single frame only.
Mode: overview.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
I want a compact `design_analysis.md` that summarizes page structure, major sections, primitive inventory, and top-level token candidates.
Do not write code.
```

### 2. Token Extraction Only

```text
Use figma-to-spec.
Source: current Figma frame.
Scope: this frame only.
Mode: tokens.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate `design_analysis.md` focused on color roles, typography scale, spacing rhythm, radius, border, shadow, and motion clues.
Only extract reusable token candidates. Do not output implementation code.
```

### 3. Single Section Deep Dive

```text
Use figma-to-spec to analyze the Hero section from this Figma page.
Scope: Hero section only.
Mode: section-spec.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate both `design_analysis.md` and `page_spec.md` for this section.
I want primitive breakdown, pattern analysis, state clues, and responsive notes.
Stop at spec.
```

### 4. Bounded Full Spec for One Page

```text
Use figma-to-spec on this marketing homepage frame.
Scope: single page only, not the whole Figma file.
Mode: full-spec.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate `design_analysis.md` and `page_spec.md` as stable handoff docs.
Include open questions instead of guessing hidden interactions.
Do not write any Vue or Tailwind code.
```

### 5. Mobile/Desktop Comparison

```text
Use figma-to-spec to compare the desktop and mobile versions of this page.
Scope: these two matching frames only.
Mode: full-spec.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
In `page_spec.md`, emphasize responsive changes, layout shifts, and components that change structure between breakpoints.
Do not implement anything yet.
```

### 6. Bounded Multi-Section Pack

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
Use all four sections together to improve token and pattern extraction accuracy, but do not include unrelated pages from the file.
```

### 7. Component Inventory Pass

```text
Use figma-to-spec.
Scope: this dashboard frame.
Mode: overview.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
I mainly want a reviewable component and pattern inventory.
Please identify likely primitives, repeated patterns, and ambiguous areas that should not be automated blindly.
Output as `design_analysis.md`.
```

## Prompt Variants for Different Intent

### When You Mainly Want Human Review

```text
Use figma-to-spec in overview mode.
Keep the output concise and human-readable.
Prioritize design rationale, structure, and implementation risks over exhaustive enumeration.
```

### When You Want Downstream Chaining

```text
Use figma-to-spec in full-spec mode.
Keep headings stable and follow the output contract exactly.
Separate facts from inference.
Make the output easy for a later token-to-theme or page-builder step to consume.
```

### When You Only Trust Bounded Scope

```text
Use figma-to-spec.
Do not analyze the full file.
Only inspect the selected frame and ignore sibling pages unless I ask.
If the scope is ambiguous, stop and ask.
```

### When One Frame Feels Too Thin

```text
Use figma-to-spec.
Do not rely on a single isolated frame if it hides states or responsive behavior.
Instead, analyze this bounded node set together:
- desktop version
- mobile version
- open state
Keep the output as one spec because these nodes describe the same module.
```

## Good vs Bad Requests

### Good

```text
Use figma-to-spec to analyze the selected Pricing frame.
Mode: section-spec.
Generate `design_analysis.md` and `page_spec.md`.
Stop at spec.
```

Why it works:
- clear scope
- clear mode
- stable outputs
- explicit stopping point

### Bad

```text
Read my Figma and build the page.
```

Why it fails:
- no bounded scope
- analysis and implementation mixed together
- no output contract
- high chance of overreach

## Suggested Follow-Up Sequence

After `figma-to-spec`, a typical workflow is:

1. Review `design_analysis.md`
2. Review `page_spec.md`
3. Run a token/theme-oriented step to map token candidates into the project
4. Run a page or section implementation step on a bounded area

## Default Recommendation

If you are unsure how to start, use this prompt:

```text
Use figma-to-spec to analyze the current Figma selection.
Scope: this single frame only.
Mode: overview.
Target stack: Vue3 + Tailwind + shadcn/ui + Vite.
Generate a concise `design_analysis.md` and stop at spec.
```
