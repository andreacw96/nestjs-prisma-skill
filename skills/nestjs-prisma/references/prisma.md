# Prisma

Written for Prisma 7. Check the installed version before applying the setup section; earlier majors configure the datasource and client differently.

## Setup (Prisma 7)

`prisma.config.ts` at the project root holds the CLI config, including the connection URL. It does not load `.env` by itself.

```ts
// prisma.config.ts
import 'dotenv/config';
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: { path: 'prisma/migrations' },
  datasource: { url: env('DATABASE_URL') },
});
```

This file and scripts outside `src/` are the only places that read env vars directly.

```prisma
// prisma/schema.prisma
generator client {
  provider     = "prisma-client"
  output       = "../src/generated/prisma"
  moduleFormat = "cjs" // for a CommonJS Nest build; drop it for ESM
}

datasource db {
  provider = "postgresql"
}
```

The `prisma-client` generator needs an explicit `output`. Import the client from that path, not from `@prisma/client`. The older `prisma-client-js` generator still works but is the legacy option. Keep the generated folder out of git and run `prisma generate` in the build and in CI.

The runtime client connects through a driver adapter (`@prisma/adapter-pg` for PostgreSQL):

```ts
// modules/prisma/prisma.service.ts
import { Injectable, OnModuleDestroy } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PrismaPg } from '@prisma/adapter-pg';
import { PrismaClient } from '../../generated/prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleDestroy {
  constructor(config: ConfigService) {
    super({ adapter: new PrismaPg({ connectionString: config.getOrThrow<string>('DATABASE_URL') }) });
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}

// modules/prisma/prisma.module.ts
@Global()
@Module({ providers: [PrismaService], exports: [PrismaService] })
export class PrismaModule {}
```

Import `PrismaModule` once in `AppModule`. Inject `PrismaService` everywhere; never instantiate another `PrismaClient`.

## Schema conventions

- IDs: `id String @id @default(uuid())`. Do not expose auto-increment integers.
- Timestamps: `createdAt DateTime @default(now())` and `updatedAt DateTime @updatedAt`.
- Enum values in `UPPER_SNAKE`.
- Add `@@index` on foreign keys and on columns you filter or sort by. PostgreSQL does not index foreign keys for you.
- Multi-tenant tables carry `tenantId` and usually a composite index starting with it.
- Use `@unique` and `@@unique` for invariants. A database constraint beats an application-level check that can race.

## Queries

- **`select` by default** for anything returned to a client. It prevents over-fetching and keeps internal columns out of responses.
- **Scope in `where`.** Put `tenantId` (and owner, when relevant) in the `where` of reads, updates and deletes. `update` and `delete` accept extra non-unique filters next to the unique field, so `update({ where: { id, tenantId } })` fails with `P2025` (mapped to 404) for another tenant's row.
- **Missing records.** When you need the record anyway (ownership check, business rule), fetch it and throw `NotFoundException`. For a plain update or delete, the global filter turns `P2025` into 404.
- **Parallel independent queries** go in `Promise.all`, e.g. `count` and `findMany` for a page.
- **`upsert`** for idempotent syncs from external systems.
- **Avoid N+1.** Load relations with nested `select`/`include`, or batch with `where: { id: { in: ids } }`. Never query inside a loop over results.
- **Bounded reads.** Every `findMany` that can grow has `take`.
- **Raw SQL** only through the tagged templates ``$queryRaw`...` `` and ``$executeRaw`...` ``, which parameterizes values. Never pass user input to `$queryRawUnsafe` or `$executeRawUnsafe`.
- **Batch jobs** iterate with a literal cursor: `where: { id: { gt: lastId } }, orderBy: { id: 'asc' }, take: 500`.

## Transactions

- Read-then-write that must be consistent: interactive transaction, `this.prisma.$transaction(async (tx) => { ... })`. Use `tx` for every query inside, and keep it short. No HTTP calls inside a transaction.
- Independent writes that must all succeed: the array form, `this.prisma.$transaction([a, b])`.
- In PostgreSQL a constraint violation aborts the whole transaction. If you need to react to `P2002` inside one, catch it around the transaction, not inside.
- An outbox row (for webhooks or emails) is written in the same transaction as the state change it describes.

## Errors

Known errors are mapped once in the global exception filter (`P2002` and `P2003` to 409, `P2025` to 404, see `api-contract.md`). Services catch a Prisma error themselves only to return a more specific `code`:

```ts
try {
  return await this.prisma.post.create({ data, select: { id: true, slug: true } });
} catch (err) {
  if (err instanceof Error && err.name === 'PrismaClientKnownRequestError' && (err as { code?: string }).code === 'P2002') {
    throw new ConflictException({ code: 'SLUG_TAKEN', message: 'Slug already in use' });
  }
  throw err;
}
```

## Migrations

- After every `schema.prisma` change: `prisma migrate dev --name <change>` against the local development database, then `prisma generate`. In Prisma 7, `migrate dev` no longer runs `generate` or the seed; run `prisma db seed` when you need it.
- As the agent, run Prisma commands only against a local development database. Do not run `migrate deploy`, `migrate reset`, `db push` or `db execute` against a shared, staging or production database: write the migration, then tell the user which command their deploy pipeline should run.
- What the deploy pipeline should do: apply `prisma migrate deploy` before the new version receives traffic, and never use `db push` on a deployed database.
- If the production image prunes dev dependencies, the Prisma CLI is gone. The pipeline then applies migrations from a separate step or image.
- Destructive changes (drop or rename a column) go in two releases: stop using the column, then drop it.
