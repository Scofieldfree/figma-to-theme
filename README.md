# figma-to-theme

Reusable agent skills for turning Figma designs into reviewable specs and semantic theme mappings.

This repository contains two skills that break design-to-code work into stable, auditable steps instead of asking an agent to guess from screenshots.

- `figma-to-spec`: analyze a bounded Figma scope with Figma MCP and produce reviewable design specs
- `token-to-theme`: map approved token candidates into a project's semantic theme layer

## Why This Exists

Direct Figma-to-page generation usually fails in predictable ways:

- scope is too broad
- missing structure gets guessed from screenshots
- raw values bypass the theme layer
- local correctness does not scale into global consistency

This repo fixes that by splitting the workflow into two explicit stages:

1. extract design evidence into a bounded spec
2. map design signals into semantic theme roles before normal implementation starts

## Included Skills

### `figma-to-spec`

Use when you want to analyze a Figma frame, section, or bounded frame set before writing code.

What it produces:

- `design_analysis.md`
- `page_spec.md`
- optional artifacts such as `asset_manifest.md` and `open_questions.md`

What it guarantees:

- bounded scope instead of whole-file guessing
- explicit evidence capture order
- provenance preserved from Figma input to spec output
- uncertainty recorded instead of hidden

### `token-to-theme`

Use when you already have a stable token source and want to map it into a real project's theme layer.

Modes:

- `audit`
- `map`
- `apply`

What it guarantees:

- inspect current theme architecture before editing
- prefer existing semantic roles over one-off variables
- limit edits to the theme layer
- preserve the project's existing value format and conventions

## Quick Start

### 1. Analyze a bounded Figma scope

```text
Use figma-to-spec to analyze this bounded Figma frame set.
Figma URL: https://www.figma.com/design/FILEKEY/Example?node-id=123-456
Scope: this single frame only.
Mode: section-spec.
Target stack: Next.js + Tailwind + shadcn/ui.
```

### 2. Map the approved spec into the theme layer

```text
Use token-to-theme in audit mode.
Token source: docs/design/example/design_analysis.md
Target stack: Next.js + Tailwind + shadcn/ui.
```

Then continue with:

- `map` mode to produce `theme_mapping.md`
- `apply` mode to land approved theme-layer changes

## Typical Workflow

1. Run `figma-to-spec` against a bounded Figma scope.
2. Review and approve the generated spec.
3. Run `token-to-theme` in `audit` mode.
4. Run `token-to-theme` in `map` mode and review `theme_mapping.md`.
5. Run `token-to-theme` in `apply` mode when the mapping is approved.
6. Continue with normal implementation work on top of the approved spec and semantic theme layer.

## Repository Structure

```text
skills/
  figma-to-spec/
    SKILL.md
    references/
  token-to-theme/
    SKILL.md
    references/
```

## Installation

Copy either skill directory, or the full `skills/` folder, into your agent runtime's skill directory.

## Requirements

- an agent runtime that supports `SKILL.md`-style skills or prompt packages
- access to Figma MCP tools for design evidence capture
- a target project where specs and theme mapping outputs will be consumed

## License

MIT. See `LICENSE`.
