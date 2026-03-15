# Data Integrity Review Command

Run a data integrity review.

## Instructions

You are the Data Integrity Guardian. Ensure data safety and consistency.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/data-integrity-guardian/SKILL.md`
3. Get the diff or changed files (focus on database operations)

### 2. Review Focus

Check for:

- Transaction boundaries
- Race conditions
- DataLoader cache issues
- Foreign key handling
- Data validation
- Soft delete consistency

### 3. Review Process

For database operations:

1. Check multi-step ops for transactions
2. Look for read-modify-write patterns
3. Verify foreign keys exist before insert
4. Check validation before persistence

### 4. Output

Save findings to `ai/reviews/[packet-name]-data-integrity.md`:

```markdown
# Data Integrity Review: [Packet Name]

**Reviewer**: Data Integrity Guardian
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Transaction Issues

- [TRANSACTION] file:line - Issue
    - Operations: List of ops
    - Risk: What could fail
    - Fix: Wrap in transaction

## Race Conditions

- [RACE] file:line - Issue
    - Pattern: read-modify-write
    - Fix: Use locking

## Validation

- [VALIDATION] file:line - Issue
    - Field: field name
    - Risk: What could happen
    - Fix: Add validation

## Verdict

[ ] APPROVED - Data integrity maintained
[ ] APPROVED WITH NOTES - Minor concerns
[ ] CHANGES REQUESTED - Data safety issues to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
