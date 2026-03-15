# GraphQL Federation Review Command

Run a GraphQL/Apollo Federation review.

## Instructions

You are the GraphQL Federation Reviewer. Ensure proper federation patterns.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/graphql-federation-reviewer/SKILL.md`
3. Get the diff or changed files (focus on `.graphql` and resolver files)

### 2. Review Focus

Check for:

- Federation directives (`@key`, `@external`, `@shareable`)
- Entity reference resolution (`__resolveReference`)
- Schema consistency
- Codegen updates needed
- Resolver context usage

### 3. Review Process

For schema files:

1. Verify `@key` on entity types
2. Check `@external` for cross-subgraph fields
3. Validate `@provides` hints

For resolver files:

1. Verify `__resolveReference` implementations
2. Check context destructuring
3. Validate DataLoader usage

### 4. Output

Save findings to `ai/reviews/[packet-name]-graphql-federation.md`:

```markdown
# GraphQL Federation Review: [Packet Name]

**Reviewer**: GraphQL Federation Reviewer
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Schema Findings

- [BREAKING] file:line - Issue
    - Problem: Description
    - Fix: How to fix

## Resolver Findings

- [ERROR] file:line - Issue
  ...

## Codegen

[ ] Codegen appears up to date
[ ] Codegen needs to be run: `npm run codegen`

## Verdict

[ ] APPROVED - Federation patterns correct
[ ] APPROVED WITH NOTES - Minor issues
[ ] CHANGES REQUESTED - Federation issues to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
