---
name: brand
description: Visual and UX house style covering color, typography, spacing and layout, and interaction flow. Use when building or restyling anything a person will look at, such as pages, components, charts, slides, and documents.
disable-model-invocation: true
---

# Brand

Status: placeholder. Nothing here is decided yet, so do not treat the open questions in the reference files as rules. Once they are answered, remove `disable-model-invocation` from the frontmatter so agents can load this skill on their own, and change its status in `AGENTS.md`.

The source of truth is code, not prose. `assets/tokens.css` holds the values and `assets/reference.html` shows them in use; read those first and copy from them. The reference files cover what the code cannot show: the reasons, and the rules for choosing between options.

| Need | Read |
| --- | --- |
| Palette, contrast, light and dark themes | `references/color.md` |
| Typefaces, scale, weights, line length | `references/typography.md` |
| Spacing scale, grid, breakpoints, density | `references/layout.md` |
| Navigation, flows, states, motion, interface copy | `references/ux.md` |

When a project or organization has its own brand, that brand wins and this skill does not apply. For how an interface is built (framework, components, testing), see the engineering skill.
