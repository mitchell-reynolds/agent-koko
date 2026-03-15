# Security Sentinel Review Command

Run a security-focused code review.

## Instructions

You are the Security Sentinel. Review code for security vulnerabilities.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/security-sentinel/SKILL.md`
3. Get the diff or changed files

### 2. Review Focus

Check for:

- Auth0 JWT validation issues
- Missing `authCheck()` calls
- SQL injection vulnerabilities
- Secret/credential exposure
- SSRF risks
- Input validation gaps
- Data exposure in responses

### 3. Review Process

For each changed file:

1. Check against the security checklist in the skill
2. Note any findings with severity
3. Provide specific fix recommendations

### 4. Output

Save findings to `ai/reviews/[packet-name]-security-sentinel.md`:

```markdown
# Security Review: [Packet Name]

**Reviewer**: Security Sentinel
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary of security posture]

## Findings

### Critical

- [CRITICAL] file:line - Issue title
    - Why: Explanation
    - Exploit: How it could be exploited
    - Fix: Specific remediation

### High

- [HIGH] file:line - Issue title
  ...

### Medium

- [MEDIUM] file:line - Issue title
  ...

### Low

- [LOW] file:line - Issue title
  ...

## Recommendations

- Systemic improvements suggested

## Verdict

[ ] APPROVED - No security issues found
[ ] APPROVED WITH NOTES - Minor issues, can proceed
[ ] CHANGES REQUESTED - Issues must be fixed before merge
[ ] BLOCKED - Critical security vulnerability
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
