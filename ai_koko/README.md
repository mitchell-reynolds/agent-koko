# Koko — AI Agent Template

A **technology-agnostic workflow template** for effective human-AI collaboration on mid-to-large software projects. This template provides workflow structure and documentation standards that work with any AI coding tool.

## What This Template Is

This template provides **workflow structure and documentation standards** for working with AI agents on larger projects that require:
- **Multiple coordinated tasks** with clear handoffs between sessions
- **Persistent context management** across development phases
- **Structured planning and documentation** that stays synchronized with code
- **Quality gates and validation** to ensure consistent standards
- **Parallel development coordination** when multiple features are in flight
- **Compounding engineering** — each cycle improves the next

It follows a clear **RESEARCH → PLAN → IMPLEMENT → VALIDATE → COMPOUND** loop. See [WORKFLOW.md](./memory-bank/reference/WORKFLOW.md) for details.

## What This Template Is NOT

This template is **deliberately unopinionated** about:
- **Programming languages** (Python, TypeScript, Rust, Go, etc.)
- **Frameworks and tech stacks** (React, Django, Express, etc.)
- **Project types** (web apps, CLI tools, libraries, scripts, etc.)
- **Code organization** (no `src/` structure imposed)
- **Build systems or tooling** (works with any project setup)

Instead, it focuses on the **meta-process** of how humans and AI agents can collaborate effectively on software projects that span multiple features, require careful planning, and benefit from structured documentation.

## 🚀 Quick Start

### For New Projects
```bash
# 1. Copy template structure
cp -r koko/ my-new-project/
cd my-new-project/

# 2. Rename AGENT.md for your tool (see Tool Mapping below)
# 3. Customize for your project
# 4. Start first task following memory-bank/reference/WORKFLOW.md
```

### For Existing Projects
```bash
# 1. Copy memory-bank/ folder and AGENT.md to your existing project
cp -r koko/memory-bank/ your-project/
cp koko/AGENT.md your-project/

# 2. Copy commands/ and skills/ for workflow automation
cp -r koko/commands/ your-project/
cp -r koko/skills/ your-project/

# 3. Customize AGENT.md and memory-bank/docs/ for your project
# 4. Begin using workflow for new features
```

## 🔧 Tool Mapping

This template uses `AGENT.md` as a generic name. Map it to your specific tool:

| Tool | Root Instructions File | Commands | Skills/Agents |
|------|----------------------|----------|---------------|
| **Claude Code** | Rename to `CLAUDE.md` | Place in `.claude/commands/` | Place in `.claude/agents/` |
| **Cursor** | Place content in `.cursor/rules/` as `.mdc` files | Place in `.cursor/commands/` | Place in `.cursor/skills/` |
| **Antigravity (Gemini)** | Place in `.agents/workflows/` or root | Place in `.agents/workflows/` | Place in `.agents/workflows/` |
| **OpenAI Codex** | Use as `AGENTS.md` or system prompt | Adapt as needed | Adapt as needed |
| **Google Jules** | Include as project context | Adapt as needed | Adapt as needed |

## 📁 Template Structure

```
koko/
├── README.md                     # This file
├── AGENT.md                      # ✏️ CUSTOMIZE: Root agent instructions
│
├── memory-bank/                  # 📋 AI workflow and documentation
│   ├── docs/                     # ✏️ CUSTOMIZE: Project documentation
│   │   ├── prd.md                # ✏️ REQUIRED: Product requirements
│   │   ├── architecture.md       # ✏️ FILL: System design
│   │   ├── implementation_plan.md # ✏️ FILL: Overall roadmap
│   │   └── changelog.md          # 📦 AUTO: Progress tracking
│   ├── tasks/                    # 📦 AUTO: Task management workspace
│   │   ├── roadmap.md            # ✏️ FILL: Task breakdown
│   │   └── _example/             # 📦 REFERENCE: Example task folder
│   │       ├── research.md
│   │       ├── plan.md
│   │       └── handoff.md
│   ├── reference/                # 📦 KEEP: Workflow standards
│   │   ├── WORKFLOW.md           # 📦 KEEP: 5-phase workflow
│   │   ├── CONVENTIONS.md        # 📦 KEEP: Standards
│   │   ├── CHECKLIST.md          # 📦 KEEP: Quality gates
│   │   └── HANDOFF.md            # 📦 KEEP: Session transitions
│   └── power_user_tips.md        # 📖 READ: Best practices
│
├── commands/                     # ⚡ Workflow automation
│   ├── plan.md                   # Plan a feature
│   ├── work.md                   # Execute a plan
│   ├── review.md                 # Multi-agent code review
│   └── compound.md               # Post-ship learning capture
│
└── skills/                       # 🔍 Specialized reviewers
    ├── code-simplicity.md
    ├── security-sentinel.md
    ├── architecture-strategist.md
    ├── performance-oracle.md
    ├── data-integrity-guardian.md
    ├── pattern-recognition.md
    ├── typescript-reviewer.md
    ├── graphql-federation.md
    ├── react-races.md
    ├── deployment-verification.md
    ├── data-migration-expert.md
    └── agent-native.md
```

**Legend:**
- ✏️ **CUSTOMIZE**: Must be updated for your project
- 📦 **KEEP/AUTO**: Use as-is or auto-generated by workflow
- 📋 **WORKFLOW**: Core template structure

## 🤖 Core Workflow: The 5 Phases

```
┌──────────┐    ┌──────────┐    ┌──────────────┐    ┌──────────┐    ┌──────────┐
│ RESEARCH │  → │   PLAN   │  → │  IMPLEMENT   │  → │ VALIDATE │  → │ COMPOUND │
└──────────┘    └──────────┘    └──────────────┘    └──────────┘    └──────────┘
      │              │                │                   │               │
      ▼              ▼                ▼                   ▼               ▼
  Gather          Design &        Execute plan       Tests, review    Document
  context         get approval    with tracking      & handoff        learnings
```

See [WORKFLOW.md](./memory-bank/reference/WORKFLOW.md) for the full workflow specification.

## 💡 Power User Tips

See [power_user_tips.md](./memory-bank/power_user_tips.md) for curated best practices on running parallel agent sessions, planning effectively, maintaining living documentation, and more.
