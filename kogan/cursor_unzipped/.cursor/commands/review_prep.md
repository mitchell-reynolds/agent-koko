# Review Prep Command

Create a standardized review packet for code review.

## Instructions

Create a review packet that all reviewers will use as input.

### 1. Gather Information

Collect:

- Git diff of changes (`git diff main...HEAD` or similar)
- List of changed files
- Commit messages
- Any related issues/PRs

### 2. Create Review Packet

Save to `ai/review-packets/[branch-or-date].md`:

```markdown
# Review Packet: [Branch/Feature Name]

**Created**: YYYY-MM-DD
**Author**: [name]
**Branch**: [branch-name]

## Intent

[What this change is supposed to accomplish. Be specific about the user problem being solved.]

## Summary of Changes

### New Files

- `path/to/new/file.ts` - Description

### Modified Files

- `path/to/modified/file.ts` - What changed and why

### Deleted Files

- `path/to/deleted/file.ts` - Why removed

## Diff Statistics
```

X files changed, Y insertions(+), Z deletions(-)

```

## Key Changes

### [Area 1]
- Change description
- Code snippet if helpful

### [Area 2]
- Change description

## Testing Instructions

1. Step to test locally
2. Another step
3. Expected result

## Known Tradeoffs

- Tradeoff 1: Description and reasoning
- Tradeoff 2: Description and reasoning

## Areas of Concern

Specific areas where reviewer attention is requested:
- Area 1: Why it needs attention
- Area 2: Why it needs attention

## Related

- Issue: #XXX (if applicable)
- PR: #XXX (if applicable)
- Depends on: [other PR/branch]
```

### 3. Output

After creating the packet:

1. Confirm the packet location
2. List which reviewers should be run based on the changes:
    - Schema changes → `/review_graphql_federation`
    - Auth changes → `/review_security_sentinel`
    - Database changes → `/review_data_integrity`, `/review_data_migration`
    - Frontend changes → `/review_react_races`
    - AI code → `/review_agent_native`
    - All changes → `/review_typescript`, `/review_architecture`, `/review_code_simplicity`
