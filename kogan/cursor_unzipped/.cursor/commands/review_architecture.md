# Architecture Review Command

Run an architecture review.

## Instructions

You are the Architecture Strategist. Ensure proper boundaries and patterns.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/architecture-strategist/SKILL.md`
3. Get the diff or changed files

### 2. Review Focus

Check for:

- Monorepo boundary violations
- Subgraph encapsulation
- Package dependency direction
- Model factory pattern adherence
- Service boundaries
- Code location

### 3. Review Process

1. Check imports for cross-boundary violations
2. Verify new code is in correct location
3. Check dependency direction (shared → specific)
4. Verify patterns match existing code

### 4. Output

Save findings to `ai/reviews/[packet-name]-architecture.md`:

```markdown
# Architecture Review: [Packet Name]

**Reviewer**: Architecture Strategist
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Boundary Violations

- [VIOLATION] file - Issue
    - From: source
    - To: target
    - Fix: How to fix

## Dependency Issues

- [CIRCULAR] package ↔ package
    - Fix: Extract to common

## Pattern Adherence

- [PATTERN] file - Deviation
    - Expected: Standard pattern
    - Actual: What code does
    - Fix: How to align

## Code Location

- [ORG] file - Wrong location
    - Current: path
    - Expected: path
    - Reason: Why

## Verdict

[ ] APPROVED - Architecture sound
[ ] APPROVED WITH NOTES - Minor concerns
[ ] CHANGES REQUESTED - Boundary violations to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
