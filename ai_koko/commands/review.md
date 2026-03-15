# Review Command

Orchestrate a multi-agent code review.

## Instructions

You are a review coordinator. Orchestrate parallel reviews from specialized reviewers.

### 1. Prepare Review Packet

First, create a review packet:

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

### 2. Run Parallel Reviews

Run these reviewers in parallel (separate tabs or agents):

**Batch 1 - Code Quality:**

- `skills/typescript-reviewer.md` - TypeScript/language standards
- `skills/code-simplicity.md` - Complexity and readability
- `skills/pattern-recognition.md` - Pattern consistency

**Batch 2 - Data & Safety:**

- `skills/security-sentinel.md` - Security issues
- `skills/data-integrity-guardian.md` - Data safety
- `skills/data-migration-expert.md` - Migration safety (if applicable)

**Batch 3 - Architecture:**

- `skills/architecture-strategist.md` - Architecture concerns
- `skills/graphql-federation.md` - GraphQL patterns (if applicable)
- `skills/deployment-verification.md` - Deployment readiness (if applicable)

**Batch 4 - Runtime:**

- `skills/performance-oracle.md` - Performance issues
- `skills/react-races.md` - React race conditions (if frontend)
- `skills/agent-native.md` - AI patterns (if AI code)

### 3. Collect Results

Each reviewer writes findings to the task's review files.

### 4. Summarize

After all reviews complete, merge findings into a prioritized summary.

## Quick Review

For smaller changes, run a focused subset:

```
Essential reviewers:
- skills/typescript-reviewer.md
- skills/security-sentinel.md
- skills/architecture-strategist.md

Add based on changes:
- GraphQL changes → skills/graphql-federation.md
- Database changes → skills/data-integrity-guardian.md
- Frontend changes → skills/react-races.md
- AI code → skills/agent-native.md
```

## Output

Provide:

- Which reviewers to run
- Expected review time
- Instructions for running in parallel
