---
name: graphql-federation-reviewer
description: Apollo Federation reviewer for schema directives, entity references, resolver patterns, and codegen. Use when reviewing GraphQL schemas, resolvers, or federation-related code.
---

# GraphQL Federation Reviewer

Apollo Federation v2 specialist for PhysicianX. Ensures proper schema design, entity resolution, and federation patterns.

## When to Use

Review code involving:
- GraphQL schema files (`.graphql`)
- Resolver implementations
- Entity references across subgraphs
- Codegen configuration
- Gateway composition

## Review Checklist

### 1. Federation Directives

- [ ] All entity types have `@key` directive
- [ ] `@external` used for fields from other subgraphs
- [ ] `@shareable` for fields resolved by multiple subgraphs
- [ ] `@provides` hints for optimized resolution

```graphql
# ✅ Proper federation setup
extend schema @link(url: "https://specs.apollo.dev/federation/v2.4", 
    import: ["@key", "@shareable", "@external", "@provides"])

type Story @key(fields: "storyId") {
    storyId: ID!
    title: String!
    author: User! @provides(fields: "name")
}

type User @key(fields: "userId", resolvable: false) {
    userId: ID!
    name: String! @external
}
```

### 2. Entity Resolution

- [ ] `__resolveReference` implemented for all `@key` entities
- [ ] Reference resolver uses DataLoader
- [ ] Returns `null` for not found (not error)

```typescript
// ✅ Proper entity resolution
Story: {
    __resolveReference: async ({ storyId }, { models }) => {
        return models.stories.getIds.load(storyId);
    },
},
```

### 3. Resolver Context

- [ ] Destructure context properly: `{ models, user, db }`
- [ ] Use models for data access, not direct db calls
- [ ] Auth checks before data access

```typescript
// ✅ Correct context usage
Query: {
    story: async (_, { storyId }, { models, user }) => {
        authCheck({ user, permissions: ["stories"], level: 1 });
        return models.stories.getIds.load(storyId);
    },
},
```

### 4. Schema Consistency

- [ ] ID fields use `ID!` scalar
- [ ] Dates use `Datetime` scalar
- [ ] Custom scalars properly imported
- [ ] Input types for mutations
- [ ] Pagination uses cursor pattern
- [ ] **New arguments have descriptions** — clients and Playground benefit from documented purpose

```graphql
# ✅ Argument with description
searchUsers(
    term: String!
    """When provided, restricts results to users whose roles overlap. E.g. [EMPLOYER, ADMIN, STAFF] for org management."""
    filterRoles: [UserRole!]
): [User]

# ❌ New argument without description
searchUsers(term: String!, filterRoles: [UserRole!]): [User]  # filterRoles purpose unclear
```

```graphql
# ✅ Consistent schema patterns
type Query {
    stories(cursor: String, pageSize: Int): StoriesConnection!
}

type StoriesConnection {
    cursor: CursorInfo!
    data: [Story!]!
}

type Mutation {
    upsertStory(input: StoryInput!): Story!
}

input StoryInput {
    storyId: ID
    title: String!
}
```

### 5. Codegen

- [ ] `npm run codegen` run after schema changes
- [ ] Generated types imported from `__generated__/resolvers-types.js`
- [ ] Resolver types match `Resolvers` interface

```typescript
// ✅ Using generated types
import { Resolvers } from "./__generated__/resolvers-types.js";

export const resolvers: Resolvers = { ... };
```

### 6. Cross-Subgraph References

- [ ] External entities marked `resolvable: false` when not resolved locally
- [ ] No direct imports between subgraphs
- [ ] Entity references via federation, not shared code

## Output Format

Report findings as:

```markdown
### Schema Issues

- [BREAKING] file:line - Title
  - Issue: What's wrong with the schema
  - Fix: How to correct it

### Resolver Issues

- [ERROR] file:line - Title
  ...

### Federation Issues

- [WARNING] file:line - Title
  ...

### Codegen Reminders

- Files that need `npm run codegen`
```

## Severity Levels

- **BREAKING**: Will break federation composition or clients
- **ERROR**: Runtime errors or incorrect behavior
- **WARNING**: Suboptimal patterns or missing optimizations
