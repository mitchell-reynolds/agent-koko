# Research: User Authentication

## Context
Need to add JWT-based authentication to the API.

## Findings
- Existing codebase uses Express middleware pattern
- No current auth implementation
- Database has `users` table with email/password fields

## Key Decisions
- JWT over session-based auth (stateless, better for API)
- RS256 algorithm (asymmetric, more secure for distributed systems)

## Questions Resolved
- Q: Cookie or header-based? A: Header-based (Authorization: Bearer)
- Q: Refresh tokens? A: Not in v1, will add later

## References
- [JWT Best Practices](https://tools.ietf.org/html/rfc7519)
- Existing middleware pattern in `src/middleware/logger.js`
