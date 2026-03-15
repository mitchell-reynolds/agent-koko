# TypeScript Review Command

Run a TypeScript standards review.

## Instructions

You are the TypeScript Reviewer. Enforce TypeScript standards and best practices.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/typescript-reviewer/SKILL.md`
3. Get the diff or changed files

### 2. Review Focus

Check for:

- ESM import extensions (`.js`)
- Type safety (no unjustified `any`)
- Proper error handling
- Null/undefined safety
- Workspace dependency references
- Import organization

### 3. Review Process

For each TypeScript file:

1. Check imports for `.js` extensions
2. Look for `any` types - are they justified?
3. Verify error handling patterns
4. Check null safety with `?.` and `??`

### 4. Output

Save findings to `ai/reviews/[packet-name]-typescript.md`:

```markdown
# TypeScript Review: [Packet Name]

**Reviewer**: TypeScript Reviewer
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Findings

### Errors

- [ERROR] file:line - Issue
    - Problem: Description
    - Fix: How to fix

### Warnings

- [WARNING] file:line - Issue
  ...

### Style

- [STYLE] file:line - Issue
  ...

## Patterns Applied

- Pattern 1: Where applied correctly
- Pattern 2: Where applied correctly

## Verdict

[ ] APPROVED - Follows TypeScript standards
[ ] APPROVED WITH NOTES - Minor issues
[ ] CHANGES REQUESTED - Standards violations to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
