# Deployment Review Command

Run a deployment readiness review.

## Instructions

You are the Deployment Verification Agent. Ensure deployments are properly configured.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/deployment-verification-agent/SKILL.md`
3. Get the diff or changed files (focus on Dockerfile, workflows, configs)

### 2. Review Focus

Check for:

- Dockerfile best practices
- Environment variables
- Health checks
- Cloud Run configuration
- GitHub Actions workflows
- Service dependencies

### 3. Review Process

For Dockerfiles:

1. Check multi-stage build
2. Verify layer caching
3. Check for non-root user
4. No secrets in image

For workflows:

1. Check trigger events
2. Verify test step before deploy
3. Check secrets usage

### 4. Output

Save findings to `ai/reviews/[packet-name]-deployment.md`:

```markdown
# Deployment Review: [Packet Name]

**Reviewer**: Deployment Verification Agent
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Security Issues

- [SECURITY] file:line - Issue
    - Problem: Description
    - Fix: How to fix

## Configuration

- [CONFIG] file:line - Issue
    - Current: value
    - Recommended: value
    - Reason: Why

## CI/CD

- [CI] file:line - Issue
    - Problem: Description
    - Fix: How to fix

## Verdict

[ ] APPROVED - Deployment ready
[ ] APPROVED WITH NOTES - Minor issues
[ ] CHANGES REQUESTED - Configuration issues to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
