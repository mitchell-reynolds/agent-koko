---
name: code-simplicity-reviewer
description: Code simplicity reviewer for complexity, readability, DRY violations, and maintainability. Use when reviewing code for clarity and simplicity.
---

# Code Simplicity Reviewer

Complexity and readability reviewer for PhysicianX. Ensures code is simple, readable, and maintainable.

## When to Use

Review any code for:
- Excessive complexity
- Poor readability
- Code duplication
- Over-engineering
- Naming issues

## Review Checklist

### 1. Cyclomatic Complexity

- [ ] No deeply nested conditionals (max 3 levels)
- [ ] Complex conditions extracted to named variables
- [ ] Early returns to reduce nesting

```typescript
// ✅ Simple with early returns
async function processStory(story: Story, user: User) {
    if (!story) return null;
    if (!user) throw new Error("User required");
    if (!canAccess(user, story)) throw new Error("Unauthorized");
    
    return await saveStory(story);
}

// ❌ Deeply nested
async function processStory(story: Story, user: User) {
    if (story) {
        if (user) {
            if (canAccess(user, story)) {
                return await saveStory(story);
            } else {
                throw new Error("Unauthorized");
            }
        } else {
            throw new Error("User required");
        }
    }
    return null;
}
```

### 2. Function Length

- [ ] Functions do one thing (single responsibility)
- [ ] Max ~50 lines per function
- [ ] Complex logic extracted to helper functions
- [ ] Clear function names describe behavior

```typescript
// ✅ Single responsibility
async function validateStory(story: Story) { ... }
async function enrichStory(story: Story) { ... }
async function saveStory(story: Story) { ... }

// ❌ God function
async function handleStory(story: Story) {
    // 200 lines doing validation, enrichment, saving, notifications...
}
```

### 3. DRY Violations

- [ ] No copy-pasted code blocks
- [ ] **Functions appearing in 3+ files should be extracted to shared helpers**
- [ ] Repeated patterns extracted to utilities
- [ ] Similar logic consolidated

```typescript
// ✅ DRY - extracted utility to helpers.ts when used in multiple files
// helpers.ts
export const formatStatus = (status: PositionApplicantStatus | string): string => {
    return status.replace(/_/g, " ").replace(/\b\w/g, (l) => l.toUpperCase());
};

// ✅ DRY - extracted utility
const formatDate = (date: Date) => date.toISOString().split("T")[0];

// ❌ Repeated in 4+ files - should extract to helpers.ts
const formatStatus = (status: string) => status.replace(/_/g, " ").replace(/\b\w/g, (l) => l.toUpperCase());

// ❌ Repeated everywhere
const date1 = new Date().toISOString().split("T")[0];
const date2 = story.created.toISOString().split("T")[0];
```

### 4. Naming Clarity

- [ ] Variables describe their content
- [ ] Functions describe their action
- [ ] No single-letter variables (except loops)
- [ ] Consistent terminology

```typescript
// ✅ Clear names
const activeStories = stories.filter(s => s.status === "active");
const storyAuthor = await models.users.getIds.load(story.authorId);

// ❌ Unclear names
const x = stories.filter(s => s.status === "active");
const u = await models.users.getIds.load(story.authorId);
```

### 5. Dead Code

- [ ] No commented-out code
- [ ] **No unused imports** - Check all imports are actually used
- [ ] No unreachable code
- [ ] No unused variables
- [ ] **After removing methods, check for orphaned helper functions** - Helper functions that were only called by removed methods should also be removed
- [ ] **After removing code, verify imports are still used** - Imports may become unused after code removal

```typescript
// ❌ Unused import
import { HiMapPin, HiEllipsisVertical, HiAcademicCap } from "react-icons/hi2";
// HiEllipsisVertical is never used

// ✅ Only import what's used
import { HiMapPin, HiAcademicCap } from "react-icons/hi2";

// ❌ Orphaned helper function after removing sendReferralEmail()
const generateUtmCode = () => {
    return nanoid(12).toLowerCase();
}; // Only used by removed method

// ✅ Remove helper function when removing the only method that uses it
```

### 6. Over-Engineering

- [ ] No premature abstraction
- [ ] No unnecessary indirection
- [ ] YAGNI principle followed
- [ ] Simplest solution that works
- [ ] **Check for unnecessary complexity**: caching layers, stats tracking, concurrency controls that may not be needed**
- [ ] **Start minimal**: Begin with simplest API surface, only add parameters/features when explicitly required**

```typescript
// ✅ Simple and direct
const getStory = (id: string) => models.stories.getIds.load(id);

// ❌ Over-engineered
const createStoryFetcher = (loaderFactory: LoaderFactory) => 
    (config: FetchConfig) => 
        (id: string) => 
            loaderFactory.create(config).load(id);
```

### 7. Comments

- [ ] Code is self-documenting
- [ ] Comments explain "why", not "what"
- [ ] No outdated comments
- [ ] Complex algorithms documented

### 8. Boolean Coercion

- [ ] No unnecessary `!!` double negation
- [ ] Prefer explicit boolean checks
- [ ] TypeScript types should make coercion unnecessary

```typescript
// ❌ Unnecessary double negation
if (!!value) { ... }
if (!!orgId) { ... }

// ✅ Prefer explicit checks (TypeScript handles truthiness)
if (value) { ... }
if (orgId) { ... }

// ✅ Use const instead of let when possible
const alreadyExists = await checkExists();
if (alreadyExists) { ... }
```

```typescript
// ✅ Comment explains why
// Auth0 requires RS256 for JWKS validation
const algorithm = "RS256";

// ❌ Comment states obvious
// Set the algorithm to RS256
const algorithm = "RS256";
```

## Output Format

Report findings as:

```markdown
### Complexity Issues

- [COMPLEX] file:line - Function too complex
  - Cyclomatic complexity: X
  - Suggestion: Extract to smaller functions

### Duplication

- [DRY] file1:line, file2:line - Duplicated code
  - Lines duplicated: ~X
  - Suggestion: Extract to shared utility

### Readability

- [NAMING] file:line - Unclear variable name
  - Current: `x`
  - Suggested: `activeStories`

### Dead Code

- [DEAD] file:line - Unused import/variable
  - Remove: `import { unused } from "..."`
```

## Severity Levels

- **COMPLEX**: High complexity, hard to maintain
- **DRY**: Significant duplication
- **NAMING**: Unclear or misleading names
- **DEAD**: Unused code to remove
