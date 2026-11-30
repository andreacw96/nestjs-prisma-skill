# Testing

Use the test runner the project already has. These are priorities, not a framework.

## What to test first

1. **Security behaviour**, end to end over HTTP (`supertest` against the Nest app):
   - a protected route without a credential answers 401;
   - a `@Public()` route answers without one;
   - user A reading or changing user B's private resource gets 403 or 404, per the project's rule;
   - a record from another tenant gets 404.
2. **The contract**, end to end:
   - an unknown body field answers 400 with `code: "VALIDATION_FAILED"` and an `errors` array;
   - success bodies are `{ data }` / `{ data, meta }`;
   - error bodies have `statusCode`, `code`, `message`, `requestId`, and the `X-Request-Id` header is set.
3. **Service logic** with branches: business rules, state transitions, ownership checks, error mapping to specific codes.

A handful of e2e tests on one representative module covers the global guard, pipe, interceptor and filter for every module. Add per-module e2e tests only for module-specific rules.

## Database

Query logic (filters, tenant scoping, unique constraints, transactions) is only meaningfully tested against a real PostgreSQL, not a mocked `PrismaService`. Use a disposable database (a container or a dedicated test database), apply migrations with `prisma migrate deploy`, and reset data between tests.

Mock `PrismaService` only in unit tests of logic that does not depend on what the query returns.

## Rules

- Build the e2e app with the same global pipes, interceptors and filters as `main.ts`. Put that setup in one function both call, or the tests check a different app.
- Never point tests at a shared or production database.
- Never call real third-party APIs (mail, payments, identity providers) from tests. Replace the client with `Test.createTestingModule({ imports: [AppModule] }).overrideProvider(MailService).useValue(fakeMail)`.
- Test expiry logic (tokens, idempotency keys, cache TTLs) with the runner's fake timers, not real waits.
- Do not test framework behaviour (that `@IsInt()` rejects a string). Test your configuration of it.
