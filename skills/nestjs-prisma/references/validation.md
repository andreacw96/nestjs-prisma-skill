# Validation

## Global `ValidationPipe`

```ts
app.useGlobalPipes(
  new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }),
);
```

- `whitelist` strips properties without decorators.
- `forbidNonWhitelisted` turns unknown properties into a 400 instead of silently dropping them.
- `transform` builds real DTO instances, so defaults and getters work.

Leave `enableImplicitConversion` off. It converts by TypeScript type and has surprising results (`"false"` becomes `true` for a boolean). Convert explicitly per field instead.

```ts
// Wrong: ?archived=false arrives as true
new ValidationPipe({ transform: true, transformOptions: { enableImplicitConversion: true } });

// Right: convert per field
@Transform(({ value }) => (value === 'true' ? true : value === 'false' ? false : value))
@IsBoolean()
archived?: boolean;
```

Do not repeat in services what the DTO already validates.

## DTO rules

- One class per input shape, in `<module>/dto/`, named `<Action><Resource>Dto` (`CreatePostDto`, `UpdatePostDto`).
- Every field has `@ApiProperty()` or `@ApiPropertyOptional()` and at least one class-validator decorator.
- Optional fields: `@IsOptional()` and `field?: T`.
- Every string has a `@MaxLength`. Unbounded strings are a storage and DoS problem.
- Every array has `@IsArray()` and `@ArrayMaxSize()`. Validate items with `{ each: true }`.
- Nested objects: `@ValidateNested()` plus `@Type(() => ChildDto)`. Without `@Type`, nested fields are not validated.
- IDs: `@IsUUID()` in bodies, `ParseUUIDPipe` on route params.
- Route params use a built-in pipe (`ParseIntPipe`, `ParseUUIDPipe`, `ParseEnumPipe`, `ParseBoolPipe`, `ParseArrayPipe`) rather than a custom one. Query params still go through a DTO (see below).
- Dates: `@IsISO8601({ strict: true })`.
- Enums: `@IsEnum(MyEnum)` or `@IsIn([...])`.
- Update DTOs: `PartialType(CreatePostDto)` imported from `@nestjs/swagger`, so the Swagger metadata carries over. Use `PickType` / `OmitType` from the same package to reshape.
- Fields the client must not set (`id`, `ownerId`, `tenantId`, `role`, timestamps) are not in the DTO at all. Identity comes from `@CurrentUser()`.

```ts
export class CreatePostDto {
  @ApiProperty({ example: 'Hello world', maxLength: 200 })
  @IsString()
  @MinLength(1)
  @MaxLength(200)
  title: string;

  @ApiPropertyOptional({ type: [String], maxItems: 10 })
  @IsOptional()
  @IsArray()
  @ArrayMaxSize(10)
  @IsString({ each: true })
  @MaxLength(40, { each: true })
  tags?: string[];
}
```

## Query parameters

Everything in a query string arrives as a string. Convert before validating.

```ts
// Number
@ApiPropertyOptional()
@IsOptional()
@Type(() => Number)
@IsInt()
@Min(0)
minPrice?: number;

// Boolean: only "true" and "false" are accepted; anything else fails @IsBoolean
@ApiPropertyOptional()
@IsOptional()
@Transform(({ value }) => (value === 'true' ? true : value === 'false' ? false : value))
@IsBoolean()
archived?: boolean;

// Comma-separated list: ?status=DRAFT,PUBLISHED
@ApiPropertyOptional({ enum: PostStatus, isArray: true })
@IsOptional()
@Transform(({ value }) => (typeof value === 'string' ? value.split(',') : value))
@IsEnum(PostStatus, { each: true })
status?: PostStatus[];
```

Read query params through a DTO (`@Query() query: ListPostsQuery`), never as raw `@Query('page')` strings. Paginated query DTOs extend `PageParams` (see `api-contract.md`, code in `api-snippets.md`).

## Env validation

Validate config at startup with the same library as the DTOs. Invalid config stops the process.

```ts
// configs/env.validation.ts
enum NodeEnv { Development = 'development', Test = 'test', Production = 'production' }

export class EnvironmentVariables {
  @IsEnum(NodeEnv)
  NODE_ENV: NodeEnv;

  @Type(() => Number) @IsInt() @Min(1) @Max(65535)
  PORT: number = 3000;

  @IsString()
  DATABASE_URL: string;

  @Transform(({ value }) => (value === 'true' ? true : value === 'false' ? false : value))
  @IsBoolean()
  ENABLE_SWAGGER: boolean;

  @Type(() => Number) @IsInt() @Min(0)
  TRUST_PROXY_HOPS: number = 0;
}

export function validate(raw: Record<string, unknown>) {
  // Swagger defaults to on only in development and test; unset NODE_ENV means off
  const swaggerDefault = String(['development', 'test'].includes(String(raw.NODE_ENV)));
  const env = plainToInstance(EnvironmentVariables, { ENABLE_SWAGGER: swaggerDefault, ...raw });
  const errors = validateSync(env);
  if (errors.length > 0) throw new Error(errors.toString());
  return env;
}

// app.module.ts
ConfigModule.forRoot({ isGlobal: true, cache: true, validate }),
```

- Every env var the app reads is in this class: port, CORS origins, log level, throttle limits, feature switches.
- `NODE_ENV` is a closed enum.
- Each default lives here and nowhere else. No `process.env.PORT ?? 8080` in `main.ts`.
- Read values with `config.getOrThrow<T>('NAME')`.
