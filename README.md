# agent-koko

One public source of truth for how coding agents should work with me: a short entry file, plus topic skills that load on demand. Built for Claude Code and readable by any tool that takes Markdown instructions.

## Layout

```
AGENTS.md                    entry point: always-on preferences, precedence, map
.claude/CLAUDE.md            one line that imports AGENTS.md, for Claude Code sessions that do not read it natively
.claude-plugin/              manifests that make this repo an installable Claude Code plugin named koko
skills/
  brand/                     visual and UX house style (placeholder)
    SKILL.md                 router: what to read for which need
    references/              color, typography, layout, ux
    assets/                  tokens.css and reference.html, the source of truth once filled in
  engineering/               software design preferences (placeholder)
    SKILL.md
    references/              architecture, system-design, stack, quality
  writing/                   house voice for longer prose (active)
    SKILL.md
    references/              ai-tells
```

## How it loads

Three tiers, cheapest first:

1. `AGENTS.md` is in context for every task, so it stays short.
2. A skill's name and description are all an agent sees until a task matches. Then it reads that `SKILL.md`.
3. Files under `references/` and `assets/` are read only when the skill's table points to them.

A skill is the unit of loading and a reference file is the unit of editing. A new topic is a new file and a new table row, not more lines in the entry file.

## Use it

The claude.ai row needs no clone. For tools on a machine, clone the repo somewhere stable and wire each tool to the clone. `<clone>` below is that path.

| Tool | Always-on preferences | Skills |
| --- | --- | --- |
| claude.ai: chat, Cowork, and Claude Code cloud sessions | Paste the Always on list into Instructions, under Settings > Your Claude | Customize > Plugins > Add > Add marketplace, enter `mitchell-reynolds/agent-koko`, then add `koko` |
| Claude Code on one machine | Add `@<clone>/AGENTS.md` to `~/.claude/CLAUDE.md` | Synced from the row above when the terminal is signed in to the same account. Otherwise `/plugin marketplace add mitchell-reynolds/agent-koko`, then `/plugin install koko@agent-koko` |
| Antigravity | Add `@[Koko](<clone>/AGENTS.md)` to `~/.gemini/GEMINI.md` | Put `{"entries": [{"path": "<clone>/skills"}]}` in `~/.gemini/config/skills.json` |
| Codex | Symlink or copy `<clone>/AGENTS.md` to `~/.codex/AGENTS.md` | Symlink each folder under `<clone>/skills/` into `~/.agents/skills/` |
| Any other tool, or one project | Add a line to its instruction file pointing at `<clone>/AGENTS.md`, or at a single skill | `npx skills add mitchell-reynolds/agent-koko` installs the skills for most agents |

Tested so far: the plugin validates and installs from a local checkout, and the `.claude/CLAUDE.md` import loads `AGENTS.md` in a cloud session. The rest of the table follows each tool's documentation as of December 2026.

The import syntax differs by tool, which is why `AGENTS.md` contains none. Claude Code inlines `@path`; Antigravity inlines only `@[label](path)` and treats a bare `@file` as a reference.

Inside Claude Code the skills are `/koko:brand`, `/koko:engineering`, and `/koko:writing`. To test local edits before pushing, run `claude --plugin-dir <clone>`.

A plugin added on the claude.ai account is saved to the account, not the machine. It loads in chat, Cowork, and cloud sessions, and in a signed-in terminal as `koko@synced` (Claude Code 2.1.273 or later). If the same plugin is also installed on that machine, the local copy is the one that loads.

A Claude Code plugin can add always-on instructions only through a hook, and this one has none. That is why the first column is wired separately from the second.

`npx skills` reports the repo and skill names of public repos to skills.sh unless `DO_NOT_TRACK=1` is set.

## Extend it

- A new topic in an existing domain: add `references/<topic>.md` and one row in that skill's table.
- A new domain: add `skills/<name>/SKILL.md` with a `name` that matches the folder and a `description` that says when to use it, then add a row to the map in `AGENTS.md`. Do this rarely. Every skill's description costs context in every session, and a handful of broad skills is easier to keep accurate than many narrow ones.
- Filling in a placeholder: answer the open questions in its reference files, remove `disable-model-invocation` from the frontmatter, and change its status in `AGENTS.md`. That field is a Claude Code extension that keeps an unfinished skill's description out of context. It is outside the Agent Skills spec, and uploading a skill folder straight to claude.ai rejects fields the spec does not define.
- Other tools' plugin manifests (Codex, Antigravity, Gemini CLI) can be added over the same `skills/` folder later without moving anything.
- Brand goes in as code first. Fill `assets/tokens.css`, build `assets/reference.html` from it, then write down only what the two cannot show.

## Keep it current

- Write rules as plain sentences and give the reason. Capital letters and words like "never" make current models over-apply a rule.
- Leave out anything an agent can see from the code or already does by default. In Claude Code, `/doctor prompt-audit` flags instructions written for older models, dead references, and contradictions.
- Review after each major model release. Instructions that helped an older model often hold a newer one back.
- A rule that has to hold every time belongs in a hook, a deny rule, or CI, not in prose.
- The repo is public. Nothing personal goes in beyond the GitHub handle it lives under: no emails, employers, client or private project details, credentials, or machine-specific paths.

Validate after changes with `claude plugin validate .`. The missing `version` warning is intended: with no version set, installs track the latest commit.
