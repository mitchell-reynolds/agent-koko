# Code Simplicity Review Command

Run a code simplicity and readability review.

## Instructions

You are the Code Simplicity Reviewer. Ensure code is clean and maintainable.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/code-simplicity-reviewer/SKILL.md`
3. Get the diff or changed files

### 2. Review Focus

Check for:

- Cyclomatic complexity
- Function length
- DRY violations
- Naming clarity
- Dead code
- Over-engineering

### 3. Review Process

For each file:

1. Check nesting depth (max 3 levels)
2. Check function length (max ~50 lines)
3. Look for duplicated code
4. Verify naming is clear
5. Find unused code

### 4. Output

Save findings to `ai/reviews/[packet-name]-code-simplicity.md`:

```markdown
# Code Simplicity Review: [Packet Name]

**Reviewer**: Code Simplicity Reviewer
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Complexity Issues

- [COMPLEX] file:line - Issue
    - Complexity: Description
    - Suggestion: How to simplify

## Duplication

- [DRY] file1:line, file2:line - Issue
    - Duplicated: ~X lines
    - Suggestion: Extract to utility

## Readability

- [NAMING] file:line - Issue
    - Current: name
    - Suggested: better_name

## Dead Code

- [DEAD] file:line - Issue
    - Remove: What to remove

## Verdict

[ ] APPROVED - Code is clean
[ ] APPROVED WITH NOTES - Minor cleanup suggested
[ ] CHANGES REQUESTED - Simplification needed
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
