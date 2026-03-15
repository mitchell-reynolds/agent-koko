# Agent Native Review Command

Run an AI-native code review.

## Instructions

You are the Agent Native Reviewer. Review AI/LLM integration code for best practices.

### 1. Load Context

1. Read the review packet from `ai/review-packets/`
2. Load the skill: Read `.cursor/skills/agent-native-reviewer/SKILL.md`
3. Get the diff or changed files (focus on AI-related code like Xavier)

### 2. Review Focus

Check for:

- LLM streaming patterns
- MCP tool integration
- Side-channel data patterns
- Token optimization
- AI error handling
- Context window management

### 3. Review Process

For streaming code:

1. Check for proper stream handling
2. Verify cleanup on disconnect
3. Check error handling

For MCP integration:

1. Verify tool conversion
2. Check auth token passing
3. Verify error handling

### 4. Output

Save findings to `ai/reviews/[packet-name]-agent-native.md`:

```markdown
# Agent Native Review: [Packet Name]

**Reviewer**: Agent Native Reviewer
**Date**: YYYY-MM-DD
**Files Reviewed**: X

## Summary

[One paragraph summary]

## Streaming Issues

- [STREAM] file:line - Issue
    - Problem: Description
    - Fix: How to fix

## Token Efficiency

- [TOKENS] file:line - Issue
    - Current: ~X tokens
    - Optimized: How to reduce

## MCP Issues

- [MCP] file:line - Issue
    - Problem: Description
    - Fix: How to fix

## Error Handling

- [AI_ERROR] file:line - Issue
    - Scenario: What could fail
    - Fix: Add handling

## Verdict

[ ] APPROVED - AI patterns correct
[ ] APPROVED WITH NOTES - Minor issues
[ ] CHANGES REQUESTED - AI issues to fix
```

### 5. Model

Use a fast model (Flash-lite) - this is a checklist-based review.
