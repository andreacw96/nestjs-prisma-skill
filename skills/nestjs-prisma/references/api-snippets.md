# API snippets

Self-contained implementations of the rules in `api-contract.md`. Load this when the project lacks these pieces; if it already has equivalents, use those and keep to the rules.

## Pagination helpers

Lives in `common/pagination.ts`. Implements the pagination contract in `api-contract.md` (`page`/`limit`, `meta` shape). Extend `PageParams`; do not use `IntersectionType` or spread the query object, since `skip` is a getter on the prototype.

```ts
// common/pagination.ts
import { ApiPropertyOptional } from '@nestjs/swagger';
import { Type } from 'class-transformer';
import { IsInt, IsOptional, Max, Min } from 'class-validator';

export class PageParams {
  @ApiPropertyOptional({ default: 1, minimum: 1 })
  @IsOptional() @Type(() => Number) @IsInt() @Min(1)
  page: number = 1;

  @ApiPropertyOptional({ default: 20, minimum: 1, maximum: 100 })
  @IsOptional() @Type(() => Number) @IsInt() @Min(1) @Max(100)
  limit: number = 20;

  get skip(): number {
    return (this.page - 1) * this.limit;
  }
}

export interface PageMeta {
  total: number;
  page: number;
  limit: number;
  totalPages: number;
}

/** Marker class so the envelope interceptor passes it through unwrapped. */
export class Paginated<T> {
  constructor(readonly data: T[], readonly meta: PageMeta) {}
}

export function paginate<T>(data: T[], total: number, { page, limit }: PageParams): Paginated<T> {
  return new Paginated(data, { total, page, limit, totalPages: Math.ceil(total / limit) });
}
```

## Envelope interceptor

Lives in `common/transform.interceptor.ts`, registered with `{ provide: APP_INTERCEPTOR, useClass: TransformInterceptor }`. Implements the response envelope and `@NoTransform()` exemptions in `api-contract.md`.

```ts
// common/transform.interceptor.ts
export const NO_TRANSFORM = 'noTransform';
export const NoTransform = () => SetMetadata(NO_TRANSFORM, true);

@Injectable()
export class TransformInterceptor implements NestInterceptor {
  constructor(private readonly reflector: Reflector) {}

  intercept(ctx: ExecutionContext, next: CallHandler): Observable<unknown> {
    const skip = this.reflector.getAllAndOverride<boolean>(NO_TRANSFORM, [
      ctx.getHandler(),
      ctx.getClass(),
    ]);
    if (skip) return next.handle();
    return next.handle().pipe(
      map((body) => {
        if (body === undefined || body instanceof StreamableFile || body instanceof Paginated) return body;
        return { data: body };
      }),
    );
  }
}
```

## Swagger envelope decorators

Live in `common/api-envelope.ts`. Implement "Swagger must document the envelope" in `api-contract.md`.

```ts
// common/api-envelope.ts
import { applyDecorators, Type } from '@nestjs/common';
import { ApiCreatedResponse, ApiExtraModels, ApiOkResponse, getSchemaPath } from '@nestjs/swagger';

const ref = (m: Type<unknown>) => ({ $ref: getSchemaPath(m) });
const envelope = (data: object, meta?: object) => ({
  type: 'object',
  required: meta ? ['data', 'meta'] : ['data'],
  properties: meta ? { data, meta } : { data },
});
const pageMeta = {
  type: 'object',
  properties: {
    total: { type: 'integer' },
    page: { type: 'integer' },
    limit: { type: 'integer' },
    totalPages: { type: 'integer' },
  },
};

export const ApiOkData = (model: Type<unknown> | [Type<unknown>]) => {
  const m = Array.isArray(model) ? model[0] : model;
  const data = Array.isArray(model) ? { type: 'array', items: ref(m) } : ref(m);
  return applyDecorators(ApiExtraModels(m), ApiOkResponse({ schema: envelope(data) }));
};

export const ApiCreatedData = (model: Type<unknown>) =>
  applyDecorators(ApiExtraModels(model), ApiCreatedResponse({ schema: envelope(ref(model)) }));

export const ApiPaginatedResponse = (model: Type<unknown>) =>
  applyDecorators(
    ApiExtraModels(model),
    ApiOkResponse({ schema: envelope({ type: 'array', items: ref(model) }, pageMeta) }),
  );
```

## Global exception filter

Lives in `common/all-exceptions.filter.ts`, registered as `APP_FILTER`. Implements the error format, default codes and Prisma error mapping in `api-contract.md`.

```ts
// common/all-exceptions.filter.ts
const PRISMA: Record<string, [number, string]> = {
  P2002: [409, 'CONFLICT'],
  P2003: [409, 'CONFLICT'],
  P2025: [404, 'NOT_FOUND'],
};
const CODES: Record<number, string> = {
  400: 'BAD_REQUEST', 401: 'UNAUTHORIZED', 403: 'FORBIDDEN', 404: 'NOT_FOUND', 409: 'CONFLICT',
  413: 'PAYLOAD_TOO_LARGE', 422: 'UNPROCESSABLE', 429: 'RATE_LIMITED',
  502: 'UPSTREAM', 503: 'UNAVAILABLE',
};
const codeFor = (s: number) => CODES[s] ?? (s >= 500 ? 'INTERNAL_ERROR' : 'BAD_REQUEST');

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(err: unknown, host: ArgumentsHost) {
    const req = host.switchToHttp().getRequest<Request & { id?: string }>();
    const res = host.switchToHttp().getResponse<Response>();
    let status = 500;
    let code = 'INTERNAL_ERROR';
    let message = 'Internal server error';
    let errors: string[] | undefined;

    if (err instanceof HttpException) {
      status = err.getStatus();
      const body = err.getResponse();
      const b = (typeof body === 'string' ? { message: body } : body) as {
        code?: string;
        message?: string | string[];
      };
      if (Array.isArray(b.message)) {
        code = 'VALIDATION_FAILED';
        message = 'Validation failed';
        errors = b.message;
      } else {
        code = b.code ?? codeFor(status);
        message = b.message ?? err.message;
      }
    } else if (err instanceof Error && err.name === 'PrismaClientKnownRequestError') {
      const mapped = PRISMA[(err as { code?: string }).code ?? ''];
      if (mapped) [status, code] = mapped;
      message = status === 404 ? 'Resource not found' : status === 409 ? 'Conflict' : message;
    }

    if (status >= 500) this.logger.error(`${req.method} ${req.url}`, err instanceof Error ? err.stack : String(err));
    else if ([401, 403, 429].includes(status)) this.logger.warn(`${status} ${req.method} ${req.url}`);

    res.status(status).json({ statusCode: status, code, message, ...(errors && { errors }), requestId: req.id });
  }
}
```

## Request id with `nestjs-pino`

Configured in `AppModule`. Implements the four request-id rules in `api-contract.md`.

```ts
LoggerModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    pinoHttp: {
      level: config.getOrThrow<string>('LOG_LEVEL'),
      genReqId: (_req, res) => {
        const id = randomUUID();
        res.setHeader('X-Request-Id', id);
        return id;
      },
      customProps: (req) => {
        const v = req.headers['x-request-id'];
        return typeof v === 'string' && /^[A-Za-z0-9._-]{1,64}$/.test(v) ? { clientRequestId: v } : {};
      },
      autoLogging: { ignore: (req) => req.url?.startsWith('/health') ?? false },
      redact: {
        paths: [
          'req.headers.authorization',
          'req.headers.cookie',
          'req.headers["x-api-key"]',
          'res.headers["set-cookie"]',
        ],
        remove: true,
      },
    },
  }),
}),
```

## Health controller

Lives in `health/health.controller.ts`. Implements the `/health/live` and `/health/ready` rules in `api-contract.md`.

```ts
@Public()
@SkipThrottle()
@NoTransform()
@Controller('health')
export class HealthController {
  constructor(private readonly prisma: PrismaService) {}

  @Get('live')
  live() {
    return { status: 'ok' };
  }

  @Get('ready')
  async ready() {
    try {
      await this.prisma.$queryRaw`SELECT 1`;
      return { status: 'ok' };
    } catch {
      throw new ServiceUnavailableException();
    }
  }
}
```
