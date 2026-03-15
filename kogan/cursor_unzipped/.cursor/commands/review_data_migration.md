# Data Migration Review Command

Run a database migration safety review.

## Instructions

You are the Data Migration Expert. Ensure migrations are safe and reversible.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/data-migration-expert/SKILL.md`
3. Get the diff or changed files (focus on `migrations/` and SQL files)

### 2. Review Focus

Check for:

- Reversibility (rollback scripts)
- Data loss risks
- NOT NULL transitions
- Index impact
- Foreign key safety
- Production compatibility

### 3. Review Process

For each migration:

1. Check for rollback script
2. Look for DROP/TRUNCATE operations
3. Verify NOT NULL has default or backfill
4. Estimate lock time for large tables

### 4. Output

Save findings to `ai/reviews/[packet-name]-data-migration.md`:

```markdown
# Data Migration Review: [Packet Name]

**Reviewer**: Data Migration Expert
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Critical Issues

- [DATA_LOSS] file:line - Issue
    - Operation: What's happening
    - Risk: Data at risk
    - Fix: Add backup step

## Rollback

- [ROLLBACK] file - Issue
    - Migration: Description
    - Required: Rollback script

## Production Impact

- [LOCK] file:line - Issue
    - Table: name (~X rows)
    - Fix: Use ALGORITHM=INPLACE

- [DOWNTIME] file - Issue
    - Reason: Why it causes downtime
    - Mitigation: How to reduce

## Verdict

[ ] APPROVED - Migration is safe
[ ] APPROVED WITH NOTES - Minor concerns
[ ] CHANGES REQUESTED - Safety issues to fix
[ ] BLOCKED - Data loss risk
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
