# Review Summarize Command

Merge all review findings into a prioritized action list.

## Instructions

You are the Review Synthesizer. Merge findings from all reviewers into actionable priorities.

### 1. Load All Reviews

Read all review files from `ai/reviews/[packet-name]-*.md`

### 2. Synthesize Findings

1. **Deduplicate** - Same issue found by multiple reviewers
2. **Prioritize** - Order by severity and impact
3. **Group** - Related issues together
4. **Actionable** - Clear fix for each item

### 3. Output

Save to `ai/reviews/[packet-name]-SUMMARY.md`:

```markdown
# Review Summary: [Packet Name]

**Date**: YYYY-MM-DD
**Reviewers**: List of reviewers that ran
**Total Findings**: X

## Executive Summary

[2-3 sentences on overall code quality and key concerns]

## Must Fix Before Merge

These issues must be addressed:

### 1. [Issue Title]

- **Severity**: Critical/High
- **Found by**: [Reviewer(s)]
- **Location**: file:line
- **Issue**: Description
- **Fix**: Specific remediation
- **Effort**: Small/Medium/Large

### 2. [Issue Title]

...

## Should Fix

These issues should be addressed but aren't blocking:

### 1. [Issue Title]

...

## Nice to Have

Optional improvements:

### 1. [Issue Title]

...

## Reviewer Verdicts

| Reviewer          | Verdict          | Key Concerns |
| ----------------- | ---------------- | ------------ |
| Security Sentinel | APPROVED/CHANGES | Brief note   |
| TypeScript        | APPROVED/CHANGES | Brief note   |
| ...               | ...              | ...          |

## Overall Verdict

[ ] **APPROVED** - Ready to merge
[ ] **APPROVED WITH NOTES** - Can merge, address notes later
[ ] **CHANGES REQUESTED** - Fix must-fix items before merge
[ ] **BLOCKED** - Critical issues prevent merge

## Next Steps

1. Step 1
2. Step 2
3. Run `/compound` after merge to capture learnings
```

### 4. Model

Use Opus (expensive model) for synthesis - this requires reasoning across multiple inputs.
