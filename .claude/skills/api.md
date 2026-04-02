# /api — Create or Fix an API Route / Data Fetching

Build a new API endpoint or fix a data-fetching issue.

## Process

1. **Identify the backend pattern**: Next.js API routes/Server Actions, Express/Fastify routes, SvelteKit endpoints, Nuxt server routes, etc.
2. **Read similar existing endpoints**: Match the project's error-handling pattern, response shape, auth middleware, and HTTP method conventions.
3. **Implement**:
   - Define the HTTP method(s) explicitly.
   - Validate all inputs at the boundary — never trust request data.
   - Return consistent response shapes (e.g., `{ data, error }`).
   - Use appropriate HTTP status codes (200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Internal Server Error).
   - Catch errors and return structured error responses — never let uncaught errors expose stack traces.
4. **Security**:
   - CSRF protection for state-mutating endpoints (POST/PUT/PATCH/DELETE).
   - Rate limiting awareness — note if the endpoint should be rate-limited.
   - Never return sensitive fields (passwords, tokens, full PII) in responses.
   - Parameterize all database queries — never interpolate user input into queries.

## Rules

- Do not log sensitive data (tokens, passwords, full request bodies with PII).
- API keys and secrets must come from environment variables, never be hardcoded.
- Keep route handlers thin — put business logic in service/helper functions.
- CORS: only open CORS if explicitly needed; default to same-origin.

## Output

The route/endpoint file and any required registration. Note any environment variables the caller needs to set.
