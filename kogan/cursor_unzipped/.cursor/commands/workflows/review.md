# Review Command

Orchestrate a multi-agent code review.

## Instructions

You are a review coordinator. Orchestrate parallel reviews from specialized reviewers.

### 1. Prepare Review Packet

First, create a review packet using `/review_prep` or manually:

```markdown
# Review Packet: [Branch/Feature Name]

## Intent

What this change is supposed to do.

## Changed Files

- path/to/file1.ts
- path/to/file2.ts

## How to Test

1. Step 1
2. Step 2

## Known Tradeoffs

- Tradeoff 1
- Tradeoff 2
```

Save to `ai/review-packets/[name].md`

### 2. Run Parallel Reviews

Run these reviewers in parallel (separate tabs with Flash-lite model):

**Batch 1 - Code Quality:**

- `/review_typescript` - TypeScript standards
- `/review_code_simplicity` - Complexity and readability
- `/review_pattern_recognition` - Pattern consistency

**Batch 2 - Data & Safety:**

- `/review_security_sentinel` - Security issues
- `/review_data_integrity` - Data safety
- `/review_data_migration` - Migration safety (if applicable)

**Batch 3 - Architecture:**

- `/review_architecture` - Architecture concerns
- `/review_graphql_federation` - GraphQL patterns
- `/review_deployment` - Deployment readiness (if applicable)

**Batch 4 - Runtime:**

- `/review_performance_oracle` - Performance issues
- `/review_react_races` - React race conditions (if frontend)
- `/review_agent_native` - AI patterns (if AI code)

### 3. Collect Results

Each reviewer writes findings to `ai/reviews/[packet]-[reviewer].md`

### 4. Summarize

After all reviews complete, run `/review_summarize` to merge findings.

## Quick Review

For smaller changes, run a focused subset:

```
Essential reviewers:
- /review_typescript
- /review_security_sentinel
- /review_architecture

Add based on changes:
- GraphQL changes → /review_graphql_federation
- Database changes → /review_data_integrity
- Frontend changes → /review_react_races
- AI code → /review_agent_native
```

## Output

Provide:

- Which reviewers to run
- Expected review time
- Instructions for running in parallel tabs
