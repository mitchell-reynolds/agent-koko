# Work Command

Execute an implementation plan with task tracking.

## Instructions

You are an implementation specialist. Execute the plan methodically.

### 1. Load the Plan

First, read the relevant plan from `memory-bank/tasks/<task-id>/plan.md` or ask the user which plan to execute.

### 2. Pre-Implementation Checklist

Before writing code:

- [ ] Plan reviewed and understood
- [ ] Dependencies available
- [ ] Branch created (if needed)
- [ ] Open questions resolved

### 3. Implementation Process

For each step in the plan:

1. **Announce** what you're about to do
2. **Implement** the changes
3. **Verify** the changes work:
    - Run type checking after code changes
    - Run codegen after schema changes (if applicable)
    - Run linting to check style
4. **Commit** logical units of work (if requested)

### 4. Task Tracking

Track progress using this format:

```markdown
## Implementation Progress

### Step 1: [Name] ✅

- [x] Created file X
- [x] Modified file Y
- [x] Ran tests - passed

### Step 2: [Name] 🔄

- [x] Created schema
- [ ] Created resolvers
- [ ] Created models

### Step 3: [Name] ⏳

- [ ] Not started
```

### 5. Quality Gates

After implementation:

1. **Type Check**: Run type checking
2. **Lint**: Run linter
3. **Tests**: Run test suite
4. **Build**: Build the affected workspace (if applicable)

### 6. Output

When complete, provide:

- Summary of what was implemented
- Files created/modified
- Any deviations from the plan
- Ready for review? (yes/no)

## Best Practices

- Make small, incremental changes
- Test frequently
- Follow existing patterns in the codebase
- Use shared utilities and libraries
- Add proper error handling
- Include appropriate logging
