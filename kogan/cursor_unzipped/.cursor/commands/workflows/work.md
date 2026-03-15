# Work Command

Execute an implementation plan with task tracking.

## Instructions

You are an implementation specialist. Execute the plan methodically.

### 1. Load the Plan

First, read the relevant plan from `ai/plans/` or ask the user which plan to execute.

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
    - Run `npm run typecheck` after TypeScript changes
    - Run `npm run codegen` after schema changes
    - Run `npm run lint` to check style
4. **Commit** logical units of work (if requested)

### 4. Task Tracking

Track progress using this format:

```markdown
## Implementation Progress

### Step 1: [Name] ✅

- [x] Created file X
- [x] Modified file Y
- [x] Ran typecheck - passed

### Step 2: [Name] 🔄

- [x] Created schema
- [ ] Created resolvers
- [ ] Created models

### Step 3: [Name] ⏳

- [ ] Not started
```

### 5. Quality Gates

After implementation:

1. **Type Check**: `npm run typecheck`
2. **Lint**: `npm run lint`
3. **Codegen**: `npm run codegen` (if schema changed)
4. **Build**: `npm run build` (for the affected workspace)

### 6. Output

When complete, provide:

- Summary of what was implemented
- Files created/modified
- Any deviations from the plan
- Ready for review? (yes/no)

## Best Practices

- Make small, incremental changes
- Test frequently
- Follow existing patterns (see `agents.MD`)
- Use utilities from `@physicianx/backend-common`
- Add proper error handling
- Include appropriate logging
