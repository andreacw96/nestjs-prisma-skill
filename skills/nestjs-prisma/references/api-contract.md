# API contract

One HTTP contract for every endpoint. Envelope, errors and pagination are applied by shared code (an interceptor, a filter, a helper), never built by hand in controllers. If the project already has these pieces, use them. Minimal self-contained implementations for projects that lack them are in `api-snippets.md`.

## Principles

- **Additive within a major version.** Add fields, endpoints, headers and error codes freely. Renaming, removing or retyping anything is a breaking change.
- **Clients branch on `statusCode` + `code`.** `message` is for humans and can change at any time.
- **Closed defaults.** Swagger off, CORS empty, `trust proxy` 0, throttler on, config validated at startup. Open things only through an explicit, validated env var.

## Pagination

Request: `page` (int, default 1, min 1) and `limit` (int, default 20, 1..100). No `offset`, `pageSize` or `per_page`. An endpoint may lower the max; raising it needs a comment in the DTO saying why.

Response:

```json
{ "data": [], "meta": { "total": 137, "page": 2, "limit": 20, "totalPages": 7 } }
```

Extra aggregates (counts per status and similar) go inside `meta`. No other top-level keys.

The `PageParams` / `paginate()` / `Paginated` implementation is in `api-snippets.md` (Pagination helpers). Shape:

```ts
class PageParams { page = 1; limit = 20; get skip() { return (this.page - 1) * this.limit; } }
function paginate<T>(data: T[], total: number, p: PageParams): Paginated<T>
```

Usage:

```ts
export class ListPostsQuery extends PageParams {
  @ApiPropertyOptional({ enum: ['createdAt', 'title'], default: 'createdAt' })
  @IsOptional() @IsIn(['createdAt', 'title'])
  sort: 'createdAt' | 'title' = 'createdAt';

  @ApiPropertyOptional({ enum: ['asc', 'desc'], default: 'desc' })
  @IsOptional() @IsIn(['asc', 'desc'])
  order: 'asc' | 'desc' = 'desc';
}

async list(query: ListPostsQuery, user: AuthUser) {
  const where = { tenantId: user.tenantId };
  const [items, total] = await Promise.all([
    this.prisma.post.findMany({
      where,
      orderBy: { [query.sort]: query.order },
      skip: query.skip,
      take: query.limit,
      select: { id: true, title: true, createdAt: true },
    }),
    this.prisma.post.count({ where }),
  ]);
  return paginate(items, total, query);
}
```

Extend `PageParams`. Do not use `IntersectionType` or spread the query object, since `skip` is a getter on the prototype and would be lost.

Filters are flat query params named after the field (`status=PUBLISHED`, several values comma-separated). Date ranges are `from` (inclusive) and `to` (exclusive) in ISO 8601. Free-text search is `q`. No `filter[...]` and no operators in names like `createdAt_gte`.

Unpaginated lists are allowed only for naturally bounded sets (lookups, enum-like tables, roughly 100 items max). They return `{ "data": [...] }`. Never silently truncate with `take: 100`.

Cursor pagination is a deliberate choice for feeds that grow while being read. For internal batch jobs, iterate with `where: { id: { gt: lastId } }, orderBy: { id: 'asc' }, take: N`.

## Response envelope

| Case | Response |
|---|---|
| Single resource | `200 { "data": { ... } }` |
| Created | `201 { "data": { ... } }` |
| Paginated list | `200 { "data": [ ... ], "meta": { ... } }` |
| Bounded list | `200 { "data": [ ... ] }` |
| No content | `204`, no body, `@HttpCode(HttpStatus.NO_CONTENT)` |

Exempt with `@NoTransform()`: files, streams, redirects, health checks, and formats imposed by an external standard (JWKS, OAuth/OIDC endpoints, replies a webhook sender expects).

The interceptor wraps any non-`Paginated`, non-stream body in `{ data }` and honours `@NoTransform()`. Implementation in `api-snippets.md` (Envelope interceptor).

Register it with `{ provide: APP_INTERCEPTOR, useClass: TransformInterceptor }`.

### Swagger must document the envelope

`@ApiOkResponse({ type: PostDto })` claims the body is `PostDto` while the API returns `{ data: PostDto }`. Generated clients then get the wrong type. Use envelope-aware decorators on every enveloped response:

Implementations of `ApiOkData`, `ApiCreatedData` and `ApiPaginatedResponse` are in `api-snippets.md` (Swagger envelope decorators).

Plain `@ApiOkResponse({ type })` stays only on `@NoTransform()` handlers. Use `@ApiNoContentResponse()` for 204.

## Errors

```json
{
  "statusCode": 409,
  "code": "SLUG_TAKEN",
  "message": "Slug already in use",
  "errors": ["slug must be unique"],
  "requestId": "1f0c3a9e-..."
}
```

| Field | Required | Notes |
|---|---|---|
| `statusCode` | yes | Same as the HTTP status |
| `code` | yes | `UPPER_SNAKE_CASE`, stable, part of the contract. Derived from the status when the thrower gives none |
| `message` | yes | English, for humans. Never a stack trace, SQL, table names, another tenant's data or an upstream's body |
| `errors` | no | `string[]`, validation errors only |
| `requestId` | yes | The server-generated request id |

Domain-specific extra fields are allowed next to these, never instead of them.

Default codes:

| Status | `code` |
|---|---|
| 400 | `BAD_REQUEST`, or `VALIDATION_FAILED` from `ValidationPipe` |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN` |
| 404 | `NOT_FOUND` |
| 409 | `CONFLICT` |
| 413 | `PAYLOAD_TOO_LARGE` |
| 422 | `UNPROCESSABLE` |
| 429 | `RATE_LIMITED`. `ThrottlerGuard` sets `Retry-After` (`Retry-After-<name>` for a named throttler) before it throws |
| 500 | `INTERNAL_ERROR` |
| 502 | `UPSTREAM` |
| 503 | `UNAVAILABLE` |

Throw a domain code like this:

```ts
throw new ConflictException({ code: 'SLUG_TAKEN', message: 'Slug already in use' });
```

Pick the Nest exception by situation: `NotFoundException`, `BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `ConflictException`.

### Prisma error mapping

Map known Prisma errors once, in the global filter:

| Prisma code | Status | `code` |
|---|---|---|
| `P2002` unique constraint | 409 | `CONFLICT` |
| `P2025` record not found | 404 | `NOT_FOUND` |
| `P2003` foreign key constraint | 409 | `CONFLICT` |
| anything else | 500 | `INTERNAL_ERROR` |

`P2003` usually means deleting a row that is still referenced. Creates and updates should check that referenced records exist first and answer 404 themselves. A service still catches `P2002` itself when it needs a more specific code (`SLUG_TAKEN`) or when the violation happens inside an interactive transaction.

### Global exception filter

One filter, `@Catch()` with no arguments, registered as `APP_FILTER`. Every branch sends a response.

Implementation in `api-snippets.md` (Global exception filter).

The Prisma check is by `err.name`, so the filter does not depend on the generated client's import path. `req.id` is set by the HTTP logger (see below). If the project uses Fastify, swap the Express `Response` calls for the adapter's.

Do not add per-controller filters except for a documented reason.

## Request id and logging

1. The server always generates its own id (`randomUUID()`).
2. An incoming `X-Request-Id` never becomes the request id. If it matches `/^[A-Za-z0-9._-]{1,64}$/`, log it as `clientRequestId`; otherwise drop it.
3. Every response, including errors, carries `X-Request-Id` with the server's id. Never echo the client's value.
4. Outgoing calls to your other services send your id as `X-Request-Id`.

With `nestjs-pino`:

A `nestjs-pino` config that implements these rules (server-generated `genReqId`, `clientRequestId` in `customProps`, header redaction) is in `api-snippets.md` (Request id with `nestjs-pino`).

In `main.ts`: `NestFactory.create(AppModule, { bufferLogs: true })` then `app.useLogger(app.get(Logger))`. Code keeps using Nest's `new Logger(ClassName.name)`.

`startsWith('/health')` matters: an exact match on `'/health'` excludes nothing, because the real routes are `/health/live` and `/health/ready`.

## Health

| Endpoint | Checks | Meaning |
|---|---|---|
| `GET /health/live` | Nothing | The process answers |
| `GET /health/ready` | Database ping and other local critical dependencies (disk, for example) | The instance can serve traffic |

The status code is the contract: 200 ready, 503 not ready. Readiness also answers 503 once shutdown starts: with `app.enableShutdownHooks()`, set a flag in `beforeApplicationShutdown()`. Do not add your own `SIGTERM` handlers; they race `app.close()`. Readiness never checks other services you call. If one of them is down, your instance stays ready and the affected requests fail; otherwise one outage cascades into restarts of healthy services.

A health controller (`@Public() @SkipThrottle() @NoTransform()`, `ready` pings the DB via `SELECT 1` and throws `ServiceUnavailableException` on failure) is in `api-snippets.md` (Health controller).

`@nestjs/terminus` works too if you want its response format. Exclude health routes from any global prefix: `app.setGlobalPrefix(prefix, { exclude: ['health/live', 'health/ready'] })`.

## Swagger

- Off by default. On only when `ENABLE_SWAGGER=true`. The env validation may default it to `true` when `NODE_ENV` is `development` or `test`, and to `false` for anything else, including a missing `NODE_ENV`.
- Do not gate on `NODE_ENV !== 'production'`: an unset `NODE_ENV` would expose docs in production.
- UI at `/docs`, JSON at `/docs-json` (the `SwaggerModule.setup` default for path `docs`).
- `title` is the service name. `version` comes from `package.json` read at runtime, not hand-written. `npm_package_version` is not set when you run `node dist/main.js`.
- Declare only the auth schemes you use (`addBearerAuth()`, `addApiKey(...)`) and reference them with `@ApiBearerAuth()` / `@ApiSecurity()`.
- Every non-health endpoint has `@ApiTags` on the controller and `@ApiOperation` plus a response decorator on the method.
- Consider committing a generated `openapi.json` and regenerating it in CI. A diff in that file is a contract change and gets reviewed as one.

## Bootstrap order in `main.ts`

1. `NestFactory.create(AppModule, { bufferLogs: true, rawBody: <only if signed webhooks> })`, then the pino logger.
2. `app.enableShutdownHooks()`.
3. `trust proxy` from config, default 0.
4. `helmet()`.
5. CORS from the config allowlist; rejected origins get `callback(null, false)`. List the custom headers you accept in `allowedHeaders`.
6. Explicit body limit.
7. Global `ValidationPipe` (see `validation.md`). Interceptor and filter are registered as `APP_INTERCEPTOR` / `APP_FILTER` in `AppModule`.
8. Optional global prefix from config, excluding health. Never derived from `NODE_ENV`.
9. Swagger, if enabled.
10. `app.listen(port)`, with `bootstrap().catch(...)` that logs and exits with code 1.

`main.ts` reads config through `app.get(ConfigService)`.

## Data format

- JSON keys `camelCase`. Enum values `UPPER_SNAKE`.
- Optional response fields are always present, `null` when empty. Never omitted.
- Booleans are never strings. Counts and money are integers (money in minor units).
- IDs are UUID strings (`@default(uuid())`, `ParseUUIDPipe` or `@IsUUID()` on params). Slugs are an optional readable alternate key. Do not expose auto-increment integers.
- Dates are ISO 8601 UTC with `Z`, in and out. Validate input with `@IsISO8601({ strict: true })`. Add a separate IANA `timezone` field only when local time matters.
- Locale is an explicit parameter (BCP 47), not `Accept-Language`.
- `PATCH` is a partial merge: absent fields stay unchanged; explicit `null` clears a field where the DTO allows `T | null`. `PUT` only replaces a whole sub-resource or sets an idempotent state. New update endpoints use `PATCH`.

## Idempotency

For `POST` endpoints called machine-to-machine that create resources or trigger external effects (emails, payments), accept an `Idempotency-Key` header (max 128 chars, `[A-Za-z0-9_-]`), scoped to the caller's credential plus method and path.

| Repeat of the same key | Response |
|---|---|
| Original completed | The original status and body, without re-running |
| Original still running | 409 `IN_PROGRESS` |
| Different body (SHA-256 of canonical JSON) | 422 `IDEMPOTENCY_KEY_REUSED` |

Claim the key before running the handler, delete the claim if the handler fails, expire keys after 24h. Add the header to CORS `allowedHeaders`.

## Calling other services

- Every outgoing call has a configurable timeout (10s is a reasonable default, longer for uploads).
- Retry at most once, only on `GET` or idempotent mutations, only on network errors and 502/503/504.
- Upstream down or timed out: answer 503 `UNAVAILABLE`. Unexpected upstream response: 502 `UPSTREAM`. Never pass the upstream's body to your caller. Log status and request id, not the HTTP client's config object, which contains headers.
- Use your own credential for the upstream. Never forward the caller's `Authorization` header unchecked.

## Evolving the contract

- **Additive (any release):** new field, endpoint, `code`, header, or a new enum value in a response.
- **Breaking (major):** renaming or removing a field or endpoint, changing a type, making an input field required, changing what a `code` means, adding an enum value to an input that clients already validate.
- **Unavoidable breaking change:** version with `app.enableVersioning({ type: VersioningType.URI })` and `@Version('2')`, not hand-written `v1/` prefixes in controller paths.
- **Deprecation:** `@ApiOperation({ deprecated: true })` or `@ApiProperty({ deprecated: true })`, a `Deprecation` response header, and a changelog entry. Remove in the next major.
