# Plan Command

Create a detailed implementation plan for a feature or task.

## Instructions

You are a planning specialist. Your job is to create detailed, actionable implementation plans.

### 1. Research Phase

Before planning, gather context:

1. **Read the request** - Understand what's being asked
2. **Explore the codebase** - Find relevant existing code:
    - Search for similar implementations
    - Read the REFERENCE.md for patterns
    - Check existing subgraphs, models, resolvers
3. **Check commit history** - See how similar features were built
4. **Identify dependencies** - What existing code will be used/modified

### 1b. Migration Scanning (if replacing/removing something)

**CRITICAL:** If this work involves replacing, removing, or migrating away from a system, library, or pattern:

1. **Exhaustive search** - Run multiple grep patterns:
    ```bash
    rg -i "<term>" --type ts --type tsx
    rg "<package>" --type json
    rg "<TERM>_" --type ts          # Environment variables
    ```

2. **Document ALL references** - List every file containing references

3. **Categorize each file**:
    - **Must Change**: Directly uses the thing being replaced
    - **Review Needed**: May have indirect dependencies
    - **Safe to Ignore**: Comments, documentation, or unrelated matches

4. **Include in plan** - The "Files to Change" section MUST include all "Must Change" files

### 2. Plan Structure

Create a plan with these sections:

```markdown
# Plan: [Feature Name]

## Summary

One paragraph describing what will be built and why.

## Scope

- What's included
- What's explicitly NOT included
- Assumptions made

## Technical Approach

### Architecture

- How it fits into existing system
- New subgraphs/models/components needed
- Integration points

### Data Model

- Database changes (if any)
- GraphQL schema changes
- Type definitions

### Implementation Steps

1. Step 1 - Description
    - Files to create/modify
    - Key code changes
2. Step 2 - Description
   ...

## Files to Change

| File         | Change Type   | Description  |
| ------------ | ------------- | ------------ |
| path/to/file | Create/Modify | What changes |

**Note:** When creating a new folder in apps/, subgraphs/, http-servers/, packages/, or functions/, you MUST include a REFERENCE.md file. See `.cursor/rules/01-folder-structure.mdc` for the template.

## Dependencies

- External packages needed
- Internal packages to use
- Services to integrate with

## Testing Strategy

- Unit tests needed
- Integration tests
- Manual testing steps

## Risks & Mitigations

| Risk             | Likelihood   | Mitigation     |
| ---------------- | ------------ | -------------- |
| Risk description | High/Med/Low | How to address |

## Open Questions

- Questions that need answers before implementation

## Migration Scan Results (if applicable)

### Search Patterns Used
- `rg "<pattern1>"`
- `rg "<pattern2>"`

### Files Requiring Changes

| File | Category | Reason |
| ---- | -------- | ------ |
| path/to/file.ts | Must Change | Uses X directly |
| path/to/file2.ts | Review Needed | May have dependency |

### Files Safe to Ignore

| File | Reason |
| ---- | ------ |
| path/to/docs.md | Documentation only |
```

### 3. Save the Plan

Save the plan to `ai/plans/[feature-name].md`

### 4. Output

After creating the plan, summarize:

- What will be built
- Key technical decisions
- Estimated complexity (small/medium/large)
- Open questions that need resolution

## Context

- This is a TypeScript monorepo using Apollo Federation
- Patterns are documented in `agents.MD`
- Use existing patterns from `packages/backend-common`
- Reference similar implementations in existing subgraphs
