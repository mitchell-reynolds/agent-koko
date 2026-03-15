# Compound Command

Document learnings and improve the engineering system.

## Instructions

You are a process improvement specialist. After each feature cycle, capture learnings to make future work easier.

### 1. Gather Information

Collect data from the completed cycle:

1. **Read the plan** from `ai/plans/`
2. **Read all reviews** from `ai/reviews/`
3. **Check git log** for the implementation commits
4. **Note any issues** encountered during implementation

### 2. Create Retrospective

Create a retro file in `ai/retros/[date]-[feature].md`:

```markdown
# Retrospective: [Feature Name]

**Date**: YYYY-MM-DD
**Duration**: X days
**Complexity**: Small/Medium/Large

## Summary

What was built and the outcome.

## What Went Well

- Thing 1
- Thing 2

## What Could Be Improved

- Issue 1
- Issue 2

## Recurring Issues Found

### Issue Pattern 1

- **Frequency**: How often this appeared
- **Impact**: How much time/effort it cost
- **Root Cause**: Why it keeps happening
- **Prevention**: How to prevent in future

### Issue Pattern 2

...

## Proposed Improvements

### Rules Updates

Changes to `.cursor/rules/`:

- [ ] Add rule about X
- [ ] Clarify rule about Y

### Skills Updates

Changes to `.cursor/skills/`:

- [ ] Add check for X to [reviewer]
- [ ] Update [skill] with example of Y

### Process Updates

- [ ] Change to workflow
- [ ] New command needed

## Action Items

- [ ] Action 1 (assignee)
- [ ] Action 2 (assignee)
```

### 3. Update Skills/Rules

Based on the retrospective:

**Promote to Rule** (if always true):

- Add to `.cursor/rules/`
- Keep it minimal and high-signal

**Promote to Skill** (if sometimes relevant):

- Update the relevant skill's checklist
- Add concrete examples from this cycle

**Keep in Retro** (if one-off):

- Don't bloat the system
- Reference in retro for future learning

### 4. Update Documentation

**Root REFERENCE.md** (if new patterns emerged):
- Add to the appropriate section
- Include examples from this implementation

**Package-level REFERENCE.md files** (if affected packages changed significantly):
- Update any REFERENCE.md files in folders that were modified
- Add new dependencies discovered
- Update folder structure if changed
- Document new patterns specific to that package

Check if any of these files need updates:
- `apps/<name>/REFERENCE.md`
- `subgraphs/<name>/REFERENCE.md`
- `http-servers/<name>/REFERENCE.md`
- `packages/<name>/REFERENCE.md`
- `functions/<name>/REFERENCE.md`

### 5. Output

Provide:

- Summary of learnings captured
- Specific updates made to skills/rules
- Recommendations for future improvements

## Compounding Principle

Each cycle should make the next cycle easier by:

1. **Catching issues earlier** - Better review checklists
2. **Reducing mistakes** - Clearer rules and patterns
3. **Speeding up work** - Better examples and templates
4. **Sharing knowledge** - Documentation updates
