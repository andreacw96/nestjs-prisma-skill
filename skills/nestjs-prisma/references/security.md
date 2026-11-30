# Security

## Global guard, `@Public()`, `@CurrentUser()`

Register the auth guard as `APP_GUARD` so every route is protected unless it opts out. The opt-out is metadata read through `Reflector`.

```ts
// decorators/public.decorator.ts
import { SetMetadata } from '@nestjs/common';
export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);

// inside your global auth guard's canActivate()
const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
  context.getHandler(),
  context.getClass(),
]);
if (isPublic) return true;
// ...verify the credential, then set request.user
```

```ts
// decorators/current-user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
export const CurrentUser = createParamDecorator(
  (_: unknown, ctx: ExecutionContext) => ctx.switchToHttp().getRequest().user,
);
```

Handlers take `@CurrentUser() user: AuthUser` and never read `req.user` directly. Type `AuthUser` to match what your guard puts there.

## Ownership checks (IDOR)

Apply ownership checks to private resources and destructive actions. Public reads need none.

| Resource | Check |
|---|---|
| Public (published post, public profile) | None |
| Private (draft, account data, messages) | `ownerId === user.id`, or an admin role |
| Destructive action on someone else's resource | `ownerId === user.id`, or an admin role |
| Admin-only endpoint | A separate roles guard, e.g. `@Roles('admin')` |
| Record in another tenant | 404, identical to a missing record. Neither the message nor the logs say it exists |

```ts
async findDraft(id: string, user: AuthUser) {
  const draft = await this.prisma.post.findFirst({
    where: { id, tenantId: user.tenantId, status: 'DRAFT' },
    select: { id: true, title: true, body: true, authorId: true },
  });
  if (!draft) throw new NotFoundException();
  if (draft.authorId !== user.id && !user.roles.includes('admin')) {
    throw new ForbiddenException();
  }
  return draft;
}
```

Scoping by `tenantId` in the `where` clause is what makes the cross-tenant case a 404. In multi-tenant apps every query includes it, and the value always comes from the credential.

If you prefer not to reveal that a private record exists to other users in the same tenant, return 404 there too. Pick one behaviour per project.

## Hide internal fields

Use an explicit `select` on queries that return entities with internal columns. Never return password hashes, refresh token hashes, external identity-provider ids, internal flags or audit columns.

```ts
return this.prisma.user.findUnique({
  where: { id: user.id },
  select: { id: true, username: true, email: true, bio: true, avatarUrl: true },
});
```

`select` is the primary defence. A response DTO with `@Expose()` and `excludeExtraneousValues: true` is a second layer, useful when one entity feeds several response shapes.

## Rate limiting

`@nestjs/throttler` is global on every HTTP service. Auth and expensive endpoints get tighter limits. `ttl` is in milliseconds.

```ts
@Throttle({ default: { limit: 5, ttl: 60_000 } })
@Post('login')

@Throttle({ default: { limit: 3, ttl: 300_000 } })
@Post('forgot-password')
```

Key the limit on the authenticated user when there is one and fall back to the IP:

```ts
@Injectable()
export class UserThrottlerGuard extends ThrottlerGuard {
  protected async getTracker(req: Record<string, any>): Promise<string> {
    return req.user?.id ? `user:${req.user.id}` : req.ip;
  }
}
```

`APP_GUARD` providers run in the order they are registered. Register the auth guard first so `req.user` is set when the throttler runs.

Behind a reverse proxy, set `trust proxy` from config, e.g. `app.set('trust proxy', config.getOrThrow<number>('TRUST_PROXY_HOPS'))` with a default of `0`. Without it every client shares the proxy's IP and one abusive client throttles everyone. Never trust `X-Forwarded-For` beyond the configured hop count.

## Refresh token cookie

The refresh token goes in an `httpOnly` cookie, never in a response body. The access token can go in the body.

```ts
@Public()
@Post('refresh')
async refresh(@Req() req: Request, @Res({ passthrough: true }) res: Response) {
  const { accessToken, refreshToken } = await this.auth.rotate(req.cookies?.refresh_token);
  res.cookie('refresh_token', refreshToken, {
    httpOnly: true,
    secure: this.config.get('NODE_ENV') !== 'development',
    sameSite: 'strict',
    path: '/auth',
    maxAge: 30 * 24 * 60 * 60 * 1000,
  });
  return { accessToken };
}
```

- `passthrough: true` keeps the interceptor and filter working with `@Res()`.
- `secure` defaults to on and is relaxed only in development.
- `path` limits where the browser sends the cookie.
- Reading `req.cookies` needs `cookie-parser` registered in `main.ts`.
- Rotate the refresh token on every use and store only a hash of it.

## File uploads

Check the real type from magic bytes. The `Content-Type` header and the file extension are chosen by the client.

```ts
import { fileTypeFromBuffer } from 'file-type';

const ALLOWED = new Set(['image/jpeg', 'image/png', 'image/webp']);

const type = await fileTypeFromBuffer(file.buffer);
if (!type || !ALLOWED.has(type.mime)) {
  throw new BadRequestException({ code: 'INVALID_FILE_TYPE', message: 'Unsupported file type' });
}
```

- `file-type` is ESM-only. A CommonJS Nest build can load it on a Node version with `require(esm)` support, or with TypeScript `module: "nodenext"` so `await import('file-type')` stays a real dynamic import.
- Set a size limit in the upload interceptor (`FileInterceptor('file', { limits: { fileSize } })`) and keep the global body limit small.
- SVG is text and has no magic bytes. Reject it, or sanitize it before storing.
- Store uploads under generated names, never the client's filename.

## Incoming webhooks: raw body and HMAC

Enable the raw body only when the app receives signed webhooks: `NestFactory.create(AppModule, { rawBody: true })`. Read `req.rawBody` only in webhook controllers.

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

function validSignature(rawBody: Buffer, signature: string | undefined, secret: string): boolean {
  if (!signature) return false;
  const expected = Buffer.from(createHmac('sha256', secret).update(rawBody).digest('hex'));
  const given = Buffer.from(signature);
  return expected.length === given.length && timingSafeEqual(expected, given);
}

@Public()
@Post('webhooks/provider')
@HttpCode(HttpStatus.NO_CONTENT)
receive(@Req() req: RawBodyRequest<Request>, @Headers('x-signature') sig?: string) {
  if (!validSignature(req.rawBody!, sig, this.config.getOrThrow('WEBHOOK_SECRET'))) {
    throw new UnauthorizedException();
  }
  // enqueue the work, answer fast
}
```

- Sign and verify the raw bytes. Re-serialized JSON will not match.
- Use the provider's exact scheme (header name, hex or base64, timestamp in the signed string). If the provider signs a timestamp, reject requests outside a tolerance window (e.g. 5 minutes) to stop replays.
- Answer 2xx quickly and do slow work asynchronously.

For outgoing webhooks, the [Standard Webhooks](https://www.standardwebhooks.com/) format is a good default. If users supply the target URL, require `https`, do not follow redirects, set a timeout, and block private and loopback addresses at connect time (SSRF).

## Audit log for sensitive actions

Record an audit entry for: account deletion, password or 2FA change, role or permission change, data export, and admin actions on other users' data.

Include: actor id, action, target resource id, IP, timestamp. Do not include the request body.

Decide once per project whether a failed audit write fails the action. Fire-and-forget with a logged `.catch()` is fine for most apps. If you need a guaranteed trail, write the audit row in the same Prisma transaction as the change.

## Bootstrap hardening

- `helmet()` with defaults. Disabling a header needs a written reason.
- CORS from an allowlist in config. For a rejected origin call `callback(null, false)`; `callback(new Error())` turns into a 500.
- An explicit JSON body limit, e.g. `app.useBodyParser('json', { limit: '1mb' })`.
- Swagger off unless explicitly enabled (see `api-contract.md`).

## Logging

Redact at least `authorization`, `cookie`, any API key header and `set-cookie` in the HTTP logger. Sanitize URLs that carry tokens in the query string before they reach the log.

## Dependencies

Run the package manager's audit in CI (`pnpm audit --audit-level=high`, `npm audit --audit-level=high`) and fail on high or critical.
