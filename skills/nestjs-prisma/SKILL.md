---
name: nestjs-prisma
description: Conventions for building and reviewing production NestJS + Prisma HTTP APIs with security-first defaults and one consistent API contract (pagination, { data } envelope, stable error codes). Use when adding or changing a NestJS (Nest.js) endpoint, controller, module (@Module), service or provider (@Injectable), DTO, pipe, guard, interceptor, decorator, exception filter, cron or scheduled job, event listener, env var or config, or a Prisma query or schema change, and when reviewing NestJS code. Do not use for non-NestJS backends (Express-only, Fastify-only, Next.js API routes), for projects that use TypeORM, Drizzle, MikroORM or Sequelize instead of Prisma, or for frontend work.
---

# NestJS + Prisma

Conventions for a NestJS API backed by Prisma. These are this skill's choices, not the only valid ones. If the project already does something differently and consistently, follow the project and mention the difference instead of rewriting it.

## Assumptions

- NestJS 11 on Express 5, Prisma 7 with a driver adapter, PostgreSQL.
- Prisma 8 is not covered. It replaces the generated client, the schema workflow and the CLI, and `npm install prisma` now installs an 8 release candidate, so pin `prisma@7` and `@prisma/client@7`.
- class-validator + class-transformer for DTOs, `@nestjs/config` for config, `@nestjs/swagger` for docs, `@nestjs/throttler` for rate limiting.
- Any package manager. Use the one the lockfile says.
- A global auth guard already exists (JWT, session, API key). This skill does not pick an auth provider.

Check `package.json` first. If a major version differs, say so before applying version-specific advice.

This skill changes source code, schema files and `.env.example`. It never changes a deployed environment: no migrations, config or env changes against shared, staging or production systems. When a change needs one, tell the user what to run.

## Golden rules

1. **Closed by default.** Every route goes through the global auth guard. Opt out per route with `@Public()`; never remove or bypass the guard.
2. **Identity comes from the credential.** User id, tenant id and roles come from the verified token via `@CurrentUser()`. Never from body, query or headers.
3. **Check ownership on private resources.** Load the record and compare its owner to the current user before reading or changing it. A record from another tenant answers 404, exactly like a missing one. See `references/security.md`.
4. **Validate every input.** Global `ValidationPipe` with `whitelist`, `forbidNonWhitelisted`, `transform`. Every DTO field has class-validator decorators and `@ApiProperty`.
5. **Return only what the client needs.** Use Prisma `select` on anything that has internal fields (password hashes, external ids, audit fields).
6. **One response shape.** 2xx JSON is `{ data }` or `{ data, meta }`, applied by a global interceptor. Errors are `{ statusCode, code, message, errors?, requestId }`, applied by one global filter. Controllers never build either by hand.
7. **Clients branch on `code`, never on `message`.** A `code` is contract and never changes meaning.
8. **Config through `ConfigService`.** Every env var is declared in a validated schema; the app refuses to start on invalid config. No `process.env` in `src/` outside `main.ts` bootstrap.
9. **Controllers are thin.** Routing, decorators, DTOs, then one service call. Logic and Prisma calls live in services.
10. **Log with `Logger`, never `console`.** Never log passwords, tokens, `Authorization`/`Cookie` headers or full request bodies.
11. **Side effects that are not the request's job do not block it.** Webhooks, emails, analytics: fire-and-forget with a `.catch()` that logs, or an outbox. Background handlers (`@Cron`, `@OnEvent`, queue processors) catch and log their own errors; do not add a process-wide `unhandledRejection` handler that only logs.
12. **Providers are singletons.** Never store per-request data (user, tenant, request id) on `this` in a service, guard or interceptor. Pass it as an argument, or read it from `nestjs-cls` (AsyncLocalStorage). Avoid `Scope.REQUEST`: it makes every provider that depends on it request-scoped too. See `references/security.md`.

## Procedures

### Add an endpoint

1. Write the DTO(s) in `<module>/dto/`. Query params need `@Type(() => Number)` or a `@Transform`; see `references/validation.md`.
2. Add the service method. Fetch with `select`, throw `NotFoundException` when missing, check ownership if the resource is private.
3. Add the controller method: HTTP verb decorator, `@ApiOperation`, the envelope-aware response decorator (`@ApiOkData`, `@ApiCreatedData`, `@ApiPaginatedResponse`), `@ApiBearerAuth()` unless public.
4. `@HttpCode(HttpStatus.NO_CONTENT)` on handlers that return nothing.
5. Auth routes and expensive routes get a stricter `@Throttle(...)`.
6. Sensitive actions (account delete, password or 2FA change, role change, data export) write an audit entry.
7. Add or update the test for the service method.

Express 5 route syntax: wildcards need a name. Nest 11 rewrites a bare `*` with a warning, but write `*splat` (or `{*splat}` to also match the empty path) yourself. `:param?` is not rewritten and fails: use `{/:param}`.

### Add a module

1. Create `src/modules/<name>/` with `<name>.module.ts`, `<name>.controller.ts`, `<name>.service.ts`, `dto/`. Split into `controllers/` and `services/` folders only past three of each.
2. Export only the providers other modules use. To use a provider from another module, import the module that exports it. Never list the same provider in two modules' `providers`: that creates two instances.
3. No circular module imports. Extract the shared part into its own module or decouple with an event. `forwardRef()` is a last resort and gets a comment saying why.
4. Import providers from their own file, not through a barrel `index.ts`. Barrel re-exports often create import cycles that show up as "Nest can't resolve dependencies" errors.
5. Do not import `PrismaModule` if it is `@Global()` and already in `AppModule`.
6. Register the module in `AppModule` imports.

### Add an env var

1. Add it to the env validation class with type decorators and a default if it has one. The default lives in that one place.
2. Read it with `config.getOrThrow<T>('NAME')` (or `get` with an explicit fallback only if optional).
3. Add it to `.env.example` with a safe placeholder, never a real secret.
4. Feature switches that weaken security (Swagger, CORS origins, trust proxy) default to off and turn on only with an explicit value.

### Add a paginated list

1. Query DTO extends `PageParams` (`page` default 1, `limit` default 20, max 100). Extend the class; do not spread it, since `skip` is a getter.
2. Sorting: `sort` limited by `@IsIn([...])` plus `order=asc|desc`, defaults in the DTO. Filters are flat query params named after the field.
3. In the service, run `count` and `findMany` with the same `where` inside `Promise.all`, and return `paginate(items, total, params)`.
4. Document with `@ApiPaginatedResponse(ItemDto)`.

Full contract is in `references/api-contract.md`; a self-contained `PageParams`/`paginate()` is in `references/api-snippets.md`.

## Review checklist

Report findings in severity order: `[critical]`, then `[high]`, then `[medium]`.

- [ ] `[critical]` Every new route is either behind the global guard or has an intentional `@Public()`.
- [ ] `[critical]` Private resources check ownership; cross-tenant access returns 404, not 403.
- [ ] `[critical]` No user id, tenant id or role read from body, query or headers.
- [ ] `[critical]` No per-request data stored on `this` in a provider; request context comes from arguments or `nestjs-cls`.
- [ ] `[critical]` No `CacheInterceptor` on authenticated or tenant-scoped routes; private cache keys include tenant and user id.
- [ ] `[critical]` Incoming webhooks verify an HMAC over the raw body with a constant-time compare.
- [ ] `[high]` Every DTO field has validator decorators and `@ApiProperty`; numeric and boolean query params are transformed.
- [ ] `[high]` Prisma queries returning user-facing entities use `select`; no password hashes or internal ids leak.
- [ ] `[high]` Auth and expensive endpoints have a stricter throttle.
- [ ] `[high]` No `console.*`, no secrets or full bodies in logs.
- [ ] `[high]` Uploads are checked by magic bytes, not by `Content-Type`.
- [ ] `[medium]` Lists are paginated, or are naturally bounded (under ~100 items) and say so.
- [ ] `[medium]` No hand-built `{ data }` or error bodies in controllers or services.
- [ ] `[medium]` Domain errors throw a Nest exception with a stable `code`.
- [ ] `[medium]` Mutations on missing records 404 instead of surfacing a raw Prisma error.
- [ ] `[medium]` No `process.env` in services; new env vars are in the validation schema.
- [ ] `[medium]` Outgoing calls have a timeout.

## References

Load a reference only when the task touches its area.

| File | Load when |
|---|---|
| `references/security.md` | Auth, roles, ownership checks, request context, caching, throttling, tokens and cookies, uploads, webhooks, audit logging, or any security review |
| `references/api-contract.md` | Pagination, response envelope, error format and codes, Swagger setup, request ids, health checks, bootstrap in `main.ts` |
| `references/api-snippets.md` | Implementing the contract in a project that lacks these pieces (`PageParams`/`paginate()`, envelope interceptor, Swagger envelope decorators, exception filter, pino request id, health controller) |
| `references/prisma.md` | Schema changes, migrations, `PrismaService`, transactions, query shape, Prisma 7 setup |
| `references/validation.md` | Writing or reviewing DTOs, query param parsing, `ValidationPipe` options, env validation |
| `references/testing.md` | Writing or reviewing tests |
