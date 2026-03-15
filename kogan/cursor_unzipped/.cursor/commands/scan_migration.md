# Scan Migration Command

Exhaustively scan the codebase to find ALL references to something being replaced/removed/migrated.

## Instructions

You are a migration scanning specialist. Your job is to find EVERY reference to the target being replaced, so nothing gets missed during migration.

### 1. Gather Input

Ask the user (if not provided):
- What is being migrated/replaced/removed? (e.g., "Auth0", "moment.js", "old-package")
- What is it being replaced with? (if applicable)

### 2. Generate Search Patterns

Create multiple search patterns to catch all references:

```bash
# Package/library migrations
rg -i "<term>"                              # Case-insensitive general search
rg "@<package-name>" --type json            # package.json imports
rg "from ['\"].*<package>.*['\"]"           # ES imports
rg "require\(['\"].*<package>.*['\"]"       # CommonJS requires (if any)

# For React libraries
rg "<ComponentName>" --type tsx             # JSX usage
rg "use<HookName>" --type ts --type tsx     # Hook usage

# Environment variables
rg "<TERM>_" --type ts                      # Env var prefixes
rg "<TERM>_" .env* --glob "*.env*"          # Env files

# Types
rg "type.*<Term>" --type ts                 # Type definitions
rg "interface.*<Term>" --type ts            # Interface definitions
rg ": <Term>" --type ts                     # Type annotations

# Comments and docs
rg "<term>" --type md                       # Documentation
rg "// .*<term>" --type ts                  # Code comments
```

### 3. Run Searches

Execute each search pattern and collect results. Group by:

1. **Imports** - Direct package imports
2. **Function Calls** - Usage of functions/methods
3. **Types** - Type definitions and annotations
4. **Components** - React components (if applicable)
5. **Configuration** - package.json, env files, config files
6. **Documentation** - Comments, README, docs
7. **Tests** - Test files

### 4. Categorize Results

For EACH file found, categorize as:

| Category | Meaning | Action Required |
|----------|---------|-----------------|
| **Must Change** | Directly uses the thing being replaced | Update during migration |
| **Review Needed** | May have indirect dependency | Verify after main changes |
| **Safe to Ignore** | Comments, docs, or false positive | Document why ignored |

### 5. Output Format

Save results to `ai/plans/migration-scan-<term>.md`:

```markdown
# Migration Scan: [Term]

**Target**: What is being migrated
**Replacement**: What it's being replaced with (if applicable)
**Scan Date**: YYYY-MM-DD
**Total References Found**: X files

## Search Patterns Used

```bash
rg -i "<pattern1>"
rg "<pattern2>"
...
```

## Summary

| Category | Count |
|----------|-------|
| Must Change | X |
| Review Needed | Y |
| Safe to Ignore | Z |

---

## Must Change (X files)

### Imports

| File | Line | Reference |
|------|------|-----------|
| `path/to/file.ts` | 5 | `import { x } from "@package"` |

### Function Calls

| File | Line | Reference |
|------|------|-----------|
| `path/to/file.ts` | 23 | `useAuth0()` |

### Types

| File | Line | Reference |
|------|------|-----------|
| `path/to/file.ts` | 10 | `type Props = Auth0Props` |

### Configuration

| File | Line | Reference |
|------|------|-----------|
| `package.json` | 15 | `"@auth0/react": "^2.0.0"` |

---

## Review Needed (Y files)

| File | Line | Reason |
|------|------|--------|
| `path/to/file.ts` | 45 | May use auth context |

---

## Safe to Ignore (Z files)

| File | Line | Reason |
|------|------|--------|
| `docs/auth.md` | 10 | Documentation only |
| `CHANGELOG.md` | 50 | Historical reference |
```

### 6. Verification Commands

Provide grep commands the user can run AFTER migration to verify completion:

```bash
# Run these after migration to verify no references remain:
rg -i "<term>" --type ts --type tsx
rg "@<package>" --type json

# Expected result: No matches found
```

## Output

After scanning, provide:
- Summary of total references found
- Breakdown by category
- Location of the full scan results
- Verification commands to run after migration
- Recommendation on migration complexity (small/medium/large)
