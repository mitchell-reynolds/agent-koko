# Koko

Personal defaults for coding agents, shared across tools and projects. This file is the entry point: a few preferences that apply to every task, then a map to topic skills that are read only when a task calls for them. Source: https://github.com/mitchell-reynolds/agent-koko

## Always on

- Reply briefly and directly, and lead with the result. Skip praise, opening compliments, restating the question, and closing summaries.
- Say plainly what happened, including failures, skipped steps, and anything unverified.
- No emojis and no em-dashes unless asked.
- Avoid these words and phrases, which read as machine-written: quietly, delve, deep, complex, shed light, a stark reminder, an unwavering commitment, left an indelible mark, open a new avenue, provide a valuable insight, finding a contribution, play a significant role in shaping, play a crucial role in determining, crucial role in understanding.
- New code defaults to Python, SQL, Rust, C++, or TypeScript. In an existing codebase, follow its languages and conventions instead.

## Precedence

A project's own instructions and an organization's standards win over this repo where they conflict. Each skill stands alone, so a project can take one and leave the rest: for example, the engineering preferences from here alongside an employer's brand.

## Map

| When the task is | Skill | Status |
| --- | --- | --- |
| Building or restyling anything visual: pages, components, charts, slides | `brand` | placeholder |
| Designing or structuring software: architecture, system design, stack, quality bar | `engineering` | placeholder |
| Writing prose a person will read later: docs, READMEs, PR text, longer messages | `writing` | active |

Where the tool has these installed as skills, use them by name; in Claude Code they are `koko:brand`, `koko:engineering`, and `koko:writing`. Otherwise read `skills/<name>/SKILL.md` in the source repo. Load a skill only when the task matches, and skip one marked placeholder, which holds no decisions yet. Each `SKILL.md` is a short router; the detail sits in its `references/` folder and is read on demand.

## Editing this repo

The repo is public so that any agent can fetch it, which means nothing personal goes in beyond the GitHub handle it lives under: no emails, employers, client or private project details, credentials, or machine-specific paths. Add a new topic as a file under an existing skill's `references/`, and add a new skill only for a new domain. `README.md` explains the layout.
