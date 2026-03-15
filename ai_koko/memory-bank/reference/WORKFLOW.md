---
title: "Optimized Project Workflow for Agent"
description: "Overall guidelines for AI agents on how to implement a task"
---

## Project Structure

Planning docs and guidelines are kept in `memory-bank/`:
```
memory-bank/
├── docs/                   # Project-wide documentation
│   ├── architecture.md     # System design & component docs
│   ├── prd.md              # Product requirements & tech stack
│   ├── implementation_plan.md # Overall implementation roadmap
│   └── changelog.md        # Progress tracking & decisions
├── tasks/                  # Task implementation workspace
│   ├── roadmap.md          # High-level task breakdown
│   ├── backlog.md          # Issues discovered but not yet in roadmap
│   └── [task-id]/          # Per-task workspace
│       ├── research.md     # Research notes on the task
│       ├── plan.md         # Implementation plan & todos
│       ├── audit.md        # Post-implementation review
│       └── handoff.md      # Living document for session handoffs
└── reference/              # Standards, references, guidelines
    ├── WORKFLOW.md          # This file - how we work together
    ├── CONVENTIONS.md       # Coding and documentation standards
    ├── CHECKLIST.md         # Quality validation checklists
    └── HANDOFF.md           # Session handoff protocol
```

## Task Workflow

### Phase 1: Research
🔍 **CHECKPOINT**: Review "Pre-Implementation Checklist" in `reference/CHECKLIST.md`
- Read relevant docs in `memory-bank/docs/` and existing code if any. Search internet if relevant.
- Use parallel research agents for complex discovery tasks
- Ask clarifying questions upfront — batch them together
- Document understanding in `tasks/<task-id>/research.md`; create that `<task-id>` subfolder if it doesn't exist yet, and make sure the task-id name includes the number first then a short semantic label (e.g. `1-1-bootstrap`)

### Phase 2: Planning
📋 **CHECKPOINT**: Review "Pre-Implementation Checklist" in `reference/CHECKLIST.md`
- Given the `research.md` and high-level docs (e.g. `memory-bank/docs/implementation_plan.md`), come up with a plan for implementing the user request. Reuse existing patterns, components and code where possible.
- Write the comprehensive plan to `plan.md` in the task subfolder. The plan should include all context required for an engineer to implement the feature.
- Create todo checklist within the same document
- Include "What we're NOT doing" section to prevent scope creep
- **Define how you will verify your work** — every plan must include a verification strategy
- Get user approval before implementation

### Phase 3: Implementation (Main work)
💻 **CHECKPOINT**: Review "During Implementation Checklist" in `reference/CHECKLIST.md`
- Execute against the todo list, updating status inline
- Document discoveries, blockers, and decisions in `plan.md`
- Run tests and linting after each logical component
- Commit frequently with descriptive messages

### Phase 4: Validation
✅ **CHECKPOINT**: Review "Post-Implementation Checklist" in `reference/CHECKLIST.md`
- Run full test suite and address any failures
- Quick self-review for code quality and consistency
- **CRITICAL**: Update `tasks/<task-id>/plan.md` to check off all completed todos and success criteria — this provides an audit trail
- Update `docs/changelog.md` if the change is significant, or if you have discovered any learnings
- **MANDATORY**: Complete "Task Completion Checklist" in `reference/CHECKLIST.md`
- Mark task as complete
- With user's go-ahead (no need for very simple tasks), do an audit/code review:
  - Send list of completed todos to a SEPARATE auditor agent to conduct a review of your work, it should write to a new `audit.md` file in the `<task-id>` subfolder
  - Review the `audit.md`, if the issues are valid and important, add them as new todos to the same task and fix them now; if valid and not important, add to `backlog.md` instead
- Stop here with a summary of how the user can test this manually (what they should expect to see) so they can manually review the task has been successfully completed
- After user approves, write a concise but clear handoff.md file in the `<task-id>` subfolder, following `reference/HANDOFF.md`.

### Phase 5: Compound
🔄 **CHECKPOINT**: Run after merging a significant feature
- Create a retrospective in `tasks/<task-id>/retro.md`
- Identify patterns that should become rules
- Suggest updates to review skills
- Update `AGENT.md` with any new learnings
- Make the next cycle better

**This is what makes the system improve over time.**

## Compounding Principle

Each cycle should make the next cycle easier by:
1. **Catching issues earlier** — Better review checklists
2. **Reducing mistakes** — Clearer rules and patterns
3. **Speeding up work** — Better examples and templates
4. **Sharing knowledge** — Documentation updates

## Key Principles

- **Documentation Quality**: All docs should start with a clear purpose statement (frontmatter at top for markdown files)
- **Living Documentation**: Update architecture docs and other core docs when making significant changes
- **Focus on Value**: Prefer working code over extensive documentation processes
- **Quality Built-In**: Test and lint during development, not as separate phases
- **Verification First**: Every task must define how the agent verifies its work — this 2-3x the quality of the final result

## Task Documentation Template

Each `tasks/<task-id>/plan.md` should follow this structure:

```markdown
# [Task Name]

**Parallel-Safe:** (Yes or No)
**Blocks:** ...
**Blocked By:** ...
**Touches Files:**

## Understanding
- Current state
- Requirements
- Key constraints/patterns found

## Plan
- Implementation approach
- What we're NOT doing (scope boundaries)

## Verification Strategy
- How we will verify this works
- Test commands, manual steps, etc.

## Todos
- [ ] Step 1
- [ ] Step 2
- [x] Completed step

## Success Criteria (check off on validation)
- [ ] Feature works as specified
- [ ] Unit tests passing
- [ ] Integration with existing code verified

## Implementation Notes
- Discoveries made during implementation
- Blockers encountered and solutions
- Decisions made and rationale
```
