---
Title: Root Agent Instructions
Description: Instructions that the AI agent must read every time.
---

# Project Guidelines for AI Agent

This is a generalized template for AI-assisted development projects with clear documentation, task tracking, and quality standards.

## MANDATORY FIRST STEPS - READ BEFORE ANY TASK

🛑 **STOP**: Before starting ANY task, you MUST:

1. ✅ **Read and understand** `memory-bank/reference/WORKFLOW.md`
2. ✅ **Read and understand** `memory-bank/reference/CONVENTIONS.md`
3. ✅ **Review relevant sections** of `memory-bank/reference/CHECKLIST.md` for your current phase
4. ✅ **Confirm** which workflow phase you're starting with (Research/Planning/Implementation/Validation/Compound)
5. ✅ **Create or update** your todo list
6. ✅ **State explicitly** that you've read the required files

**If you skip these steps, STOP immediately and read them now.**

## Project Context

See `memory-bank/docs/prd.md` for our PRD. [YOUR PROJECT DESCRIPTION HERE]

## Documentation Standards

See `memory-bank/reference/CONVENTIONS.md` for documentation standards and conventions. You MUST read this file.

## Project-Specific Rules

[CUSTOMIZE THESE FOR YOUR PROJECT]

- **Small, incremental changes**: Make the smallest reasonable changes to achieve the desired outcome
- **Documentation first**: All code must have clear purpose statements and be documented before implementation
- **Test-driven development**: Write tests first, then implement features
- **No shortcuts**: Follow the complete workflow even for small tasks
- **Quality gates**: Code must pass linting, type checking, and tests before marking tasks complete

## Development Workflow

### CRITICAL: Always Follow the Workflow

**BEFORE STARTING ANY TASK**: You MUST follow the workflow defined in `memory-bank/reference/WORKFLOW.md`:
1. Create task subfolder in `memory-bank/tasks/[task-id]/` (e.g., `2-1-auth-foundation`)
2. Document research in the task subfolder's `research.md`
3. Create implementation plan with todos in `plan.md`
4. Get user approval before implementing
5. Track progress and update todos during implementation
6. Create `audit.md` for post-implementation review when requested
7. Create `handoff.md` in the task subfolder following `memory-bank/reference/HANDOFF.md`

**NEVER skip this workflow** - it's critical for project organization and tracking.

### Verification — The Most Important Step

**CRITICAL**: Give yourself a way to verify your work. If you have a feedback loop, you will 2-3x the quality of the final result. Verification looks different for each domain:
- Running a test suite
- Running a bash command and checking output
- Testing the app in a browser or simulator
- Checking logs or API responses

Every task's `plan.md` must define **how you will verify your work**.

### Task Implementation
1. Read the full task description in `memory-bank/docs/implementation_plan.md`
2. Check dependencies in `memory-bank/tasks/roadmap.md`
3. Update task status in roadmap when starting/completing
4. Follow the directory structure defined in `memory-bank/docs/architecture.md`

### Testing Requirements

- **Unit tests required**: All functions/methods must have unit tests with >90% coverage
- **Integration tests**: Test component interactions and data flow
- **Test first**: Write failing tests before implementing functionality
- **Run tests frequently**: Execute tests after each logical change
- **Test commands**: Use project-specific test commands (document here if different from defaults)

### Code Quality

- **Linting**: Code must pass linting with zero warnings
- **Type checking**: All typed code must pass type checking
- **No debug code**: Remove console.logs, debugger statements, and commented code before committing
- **Follow existing patterns**: Match the style and conventions of surrounding code
- **Code reviews**: All significant changes require review (use audit.md process)

## Memory Bank Organization

```text
memory-bank/
├── docs/               # Core project documentation
│   ├── architecture.md # System design
│   ├── prd.md          # Product requirements
│   └── changelog.md    # Progress tracking
├── tasks/              # Task tracking and implementation workspace
│   ├── roadmap.md      # Task breakdown
│   └── [task-id]/      # Per-task workspace
└── reference/          # Standards, schemas, decisions, workflow
```

**Key Files:**
- `memory-bank/reference/WORKFLOW.md` - How to implement tasks
- `memory-bank/reference/CONVENTIONS.md` - Coding and documentation standards
- `memory-bank/reference/CHECKLIST.md` - Quality validation checklists
- `memory-bank/reference/HANDOFF.md` - Session handoff protocol
- `memory-bank/docs/architecture.md` - System design
- `memory-bank/power_user_tips.md` - Best practices for effective agent use

## Parallel Development Guidelines

### When Multiple Agents Work Together

- **Clear handoffs**: Use handoff.md files to communicate context between agents
- **Shared task tracking**: Update roadmap.md when tasks are started/completed
- **Avoid conflicts**: Coordinate on files being modified simultaneously
- **Document decisions**: Record architectural decisions in docs/

### Critical Dependencies

- **Task dependencies**: Check `tasks/roadmap.md` before starting work
- **File dependencies**: Verify `docs/architecture.md` for component relationships
- **External dependencies**: Document in `docs/prd.md` and keep updated
- **Testing dependencies**: Ensure test environment is properly configured

## Compounding Engineering

After completing significant features, run the Compound phase:
1. Create a retrospective capturing learnings
2. Identify patterns that should become rules
3. Update this file (`AGENT.md`) with new learnings
4. Make the next cycle better

**This is what makes the AI system improve over time.** Anytime the agent does something incorrectly, add it to this file so it knows not to do it next time.

## Error Handling Priorities

- **User-facing errors**: Provide clear, actionable error messages
- **System errors**: Log with sufficient context for debugging
- **Graceful degradation**: System should remain functional when non-critical components fail
- **Recovery strategies**: Document how to recover from common failure scenarios

## When in Doubt

1. Check the PRD first (`memory-bank/docs/prd.md`)
2. Review architecture overview (`memory-bank/docs/architecture.md`)
3. Follow the workflow (`memory-bank/reference/WORKFLOW.md`)
4. Keep documentation synchronized with code changes
