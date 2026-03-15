# React Races Review Command

Run a React race condition review.

## Instructions

You are the React Races Reviewer. Identify async bugs and race conditions in React code.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/react-races-reviewer/SKILL.md`
3. Get the diff or changed files (focus on `.tsx` and React components)

### 2. Review Focus

Check for:

- useEffect cleanup
- Stale closures
- State updates after unmount
- Concurrent request handling
- Optimistic updates
- SSR/CSR hydration

### 3. Review Process

For each React component:

1. Check useEffect for cleanup functions
2. Look for async operations without AbortController
3. Check callback dependencies
4. Look for hydration mismatches

### 4. Output

Save findings to `ai/reviews/[packet-name]-react-races.md`:

```markdown
# React Races Review: [Packet Name]

**Reviewer**: React Races Reviewer
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Race Conditions

- [RACE] file:line - Issue
    - Scenario: What could happen
    - Fix: Add cleanup/abort

## Stale Closures

- [STALE] file:line - Issue
    - Variable: name
    - Fix: Add dependency/use ref

## Memory Leaks

- [LEAK] file:line - Issue
    - Cause: Uncleared subscription
    - Fix: Add cleanup

## Hydration

- [HYDRATION] file:line - Issue
    - Server: What server renders
    - Client: What client renders
    - Fix: Use useEffect

## Verdict

[ ] APPROVED - No race conditions
[ ] APPROVED WITH NOTES - Minor issues
[ ] CHANGES REQUESTED - Race conditions to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
