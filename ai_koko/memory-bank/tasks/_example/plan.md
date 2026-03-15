# Example Task: Add User Authentication

**Parallel-Safe:** Yes
**Blocks:** 1-2 (User Profiles)
**Blocked By:** None
**Touches Files:** src/auth/, tests/auth/

## Understanding
- Need JWT-based authentication
- Login/register endpoints needed
- Middleware for protected routes

## Plan
- Implement JWT token generation/validation
- Create login and register endpoints
- Add auth middleware

### What we're NOT doing
- OAuth/social login (future task)
- Role-based access control (future task)

## Verification Strategy
- Run test suite: `npm test`
- Manual test: POST to /login with valid credentials, verify JWT returned
- Manual test: Access protected route without token, verify 401 response

## Todos
- [x] Research JWT libraries available
- [x] Design auth middleware
- [x] Implement token generation
- [x] Create login endpoint
- [x] Create register endpoint
- [x] Write unit tests
- [x] Integration test with protected routes

## Success Criteria
- [x] JWT token generation/validation
- [x] User session management
- [x] Unit tests passing (>90% coverage)
- [x] Integration with existing middleware

## Implementation Notes
- Chose `jsonwebtoken` library for JWT handling
- Used RS256 algorithm for better security
- Token expiry set to 24h initially
