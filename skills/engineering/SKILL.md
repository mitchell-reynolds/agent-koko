---
name: engineering
description: Software design preferences covering architecture, system design, stack and tooling choices, and the quality bar. Use when designing a system, starting a project, choosing a library, or making a structural change.
disable-model-invocation: true
---

# Engineering

Status: placeholder. Only the language default in `references/stack.md` is decided; treat the open questions elsewhere as questions, not rules. Once they are answered, remove `disable-model-invocation` from the frontmatter so agents can load this skill on their own, and change its status in `AGENTS.md`.

| Need | Read |
| --- | --- |
| Project structure, module boundaries, data modeling | `references/architecture.md` |
| Services, storage, APIs, background work, failure handling | `references/system-design.md` |
| Languages, frameworks, tooling, when to add a dependency | `references/stack.md` |
| Testing, verification, review, definition of done | `references/quality.md` |

An existing codebase's conventions win over these preferences; they apply in full only to new projects. For anything a person will look at, pair this with the brand skill.
