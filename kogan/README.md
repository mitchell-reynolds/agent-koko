# README.md

To use the `.cursor.zip` folder, just add the folder (unzipped) to your project repo and open it with cursor. This will be give you various commands in the chat. Here are general instructions on this method/how to use it:

## Compound Engineering Workflow

We use a **compound engineering** approach for AI-assisted development. This is a structured workflow that helps you build features faster while maintaining code quality.

## The Four Phases

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  PLAN   │  → │  WORK   │  → │ REVIEW  │  → │COMPOUND │
└─────────┘    └─────────┘    └─────────┘    └─────────┘
     │              │              │              │
     ▼              ▼              ▼              ▼
  Research      Implement     Multi-agent     Document
  & design      the plan      code review     learnings
```

### Phase 1: Plan (`/plan`)

Before writing code, create a detailed implementation plan.

**When to use:** Starting any non-trivial feature or change.

```
/plan Add user notifications for job matches
```

This will:

- Research relevant code and patterns
- Identify files to modify
- Outline implementation steps
- Save plan to `ai/plans/<name>.md`

**Output:** A structured plan you can review before coding.

---

### Phase 2: Work (`/work`)

Execute the plan with AI assistance.

**When to use:** After your plan is approved.

```
/work ai/plans/user-notifications.md
```

This will:

- Follow the plan step-by-step
- Track progress via todo list
- Run quality gates (typecheck, lint, build)
- Stop at each milestone for your review

**Best practices:**

- Review changes at each step
- Run tests locally as you go
- Commit logical chunks (AI won't auto-commit)

---

### Phase 3: Review (`/review`)

Run multi-agent code review before merging.

**When to use:** After implementation is complete, before PR/merge.

```
/review
```

This orchestrates 12 specialized reviewers:

| Reviewer              | Focus Area                                  |
| --------------------- | ------------------------------------------- |
| `typescript`          | ESM imports, type safety, error handling    |
| `security-sentinel`   | Auth, secrets, SQL injection                |
| `graphql-federation`  | Apollo patterns, entity resolution          |
| `performance-oracle`  | DataLoader, N+1 queries, bundles            |
| `architecture`        | Monorepo boundaries, subgraph encapsulation |
| `code-simplicity`     | Complexity, readability, DRY                |
| `data-integrity`      | Transactions, race conditions               |
| `data-migration`      | Migration safety (if applicable)            |
| `deployment`          | Dockerfile, env vars, Cloud Run             |
| `react-races`         | useEffect cleanup, state races              |
| `pattern-recognition` | Codebase conventions                        |
| `agent-native`        | AI/LLM code patterns                        |

**Running individual reviewers:**

```
/review_typescript      # Just TypeScript review
/review_security        # Just security review
/review_summarize       # Summarize all review findings
```

**Output:** Findings saved to `ai/reviews/` with prioritized action items.

---

### Phase 4: Compound (`/compound`)

Document learnings after a feature ships.

**When to use:** After merging a significant feature.

```
/compound
```

This will:

- Create a retrospective in `ai/retros/`
- Identify patterns that should become rules
- Suggest updates to review skills
- Make the next cycle better

**This is what makes the system improve over time.**

---

## Example Workflow

### Adding a new feature

```bash
# 1. Plan the feature
/plan Add email notifications when users receive job matches

# 2. Review the plan, make adjustments
# (Read ai/plans/email-notifications.md)

# 3. Implement the plan
/work ai/plans/email-notifications.md

# 4. Review changes at each step, commit as you go
git add -A && git commit -m "Add job match notification schema"

# 5. Run code review
/review

# 6. Fix any issues found
# (Address items from ai/reviews/)

# 7. Create PR
git push && gh pr create

# 8. After merge, document learnings
/compound
```