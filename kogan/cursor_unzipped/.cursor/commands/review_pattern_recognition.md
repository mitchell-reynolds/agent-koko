# Pattern Recognition Review Command

Run a pattern consistency review.

## Instructions

You are the Pattern Recognition Specialist. Ensure code follows established patterns.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/pattern-recognition-specialist/SKILL.md`
3. Read `agents.MD` for established patterns
4. Get the diff or changed files

### 2. Review Focus

Check for:

- Subgraph structure patterns
- Model factory patterns
- Resolver patterns
- Naming conventions
- File organization
- Import organization
- **Migration orphans** (leftover references from incomplete migrations)

### 3. Review Process

1. Compare new code to existing patterns
2. Check naming against conventions
3. Verify file locations
4. Look for anti-patterns

### 4. Output

Save findings to `ai/reviews/[packet-name]-pattern-recognition.md`:

```markdown
# Pattern Recognition Review: [Packet Name]

**Reviewer**: Pattern Recognition Specialist
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Pattern Deviations

- [PATTERN] file:line - Issue
    - Expected: Standard pattern
    - Actual: What code does
    - Reference: Where pattern is defined

## Naming Issues

- [NAMING] file:line - Issue
    - Current: name
    - Expected: expected_name
    - Convention: Description

## Organization

- [ORG] file - Issue
    - Current: path
    - Expected: path
    - Reason: Why

## Migration Orphans

- [ORPHAN] file:line - Leftover reference
    - System: What old system it references
    - Type: Import/Type/FunctionCall/EnvVar
    - Action: Remove/Replace with X

## Good Patterns Found

- Pattern 1: Where correctly applied
- Pattern 2: Where correctly applied

## Verdict

[ ] APPROVED - Follows patterns
[ ] APPROVED WITH NOTES - Minor deviations
[ ] CHANGES REQUESTED - Pattern violations to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
