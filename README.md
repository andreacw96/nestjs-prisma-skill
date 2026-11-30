<p align="center">
  <img src="https://raw.githubusercontent.com/andreacw96/nestjs-prisma-skill/main/docs/brand/banner.png" width="500" alt="nestjs-prisma, a Claude Code plugin" />
</p>

# nestjs-prisma

A Claude Code skill for building and reviewing NestJS APIs backed by Prisma. It gives Claude one set of conventions to follow: every route closed by default, ownership checks on private data, validated input, and the same response and error shape on every endpoint.

Without it, each new endpoint tends to come out a little different: one returns the raw entity, another wraps it, a third leaks a password hash because nobody added a `select`. With it, Claude applies the same rules every time and checks for them when it reviews code.

## Install

In Claude Code:

```
/plugin marketplace add andreacw96/nestjs-prisma-skill
/plugin install nestjs-prisma@nestjs-prisma-skill
```

With the [skills CLI](https://github.com/vercel-labs/skills), which also works with other agents (Cursor, Codex, and more):

```bash
npx skills add andreacw96/nestjs-prisma-skill
```

To install it without any tool, copy the skill folder by hand:

```bash
git clone https://github.com/andreacw96/nestjs-prisma-skill /tmp/nestjs-prisma-skill && mkdir -p ~/.claude/skills && cp -r /tmp/nestjs-prisma-skill/skills/nestjs-prisma ~/.claude/skills/
```

## Use

The skill loads on its own when you work on a NestJS + Prisma backend: adding an endpoint, module, DTO, guard or env var, writing a Prisma query, or asking for a review. As a slash command it is `/nestjs-prisma:nestjs-prisma` when installed as a plugin and `/nestjs-prisma` when copied by hand.

Then work as usual, for example: *"Add a paginated GET /posts with a status filter."* or *"Review the orders module."*

It stays out of the way on non-NestJS backends and on projects that use TypeORM, Drizzle or another ORM.

## How it works

`SKILL.md` is short: golden rules, step-by-step procedures for common changes, and a review checklist. Detail lives in reference files that Claude loads only when the task needs them.

| Reference | Covers |
|-----------|--------|
| `security.md` | Global guard with `@Public()`, roles guard, ownership (IDOR) rules, request state in singletons, safe caching, throttling, token verification and refresh cookie, upload type checks, webhook HMAC, audit logging |
| `api-contract.md` | Pagination, `{ data }` envelope, error format with stable codes, Prisma error mapping, Swagger, request ids, health checks |
| `api-snippets.md` | Self-contained code for the contract: pagination helpers, interceptor, Swagger decorators, exception filter, health controller |
| `prisma.md` | Prisma 7 setup, schema conventions, query rules, transactions, migrations |
| `validation.md` | DTO rules, query param conversion, `ValidationPipe` options, env validation |
| `testing.md` | What to test first and against what |

Where the conventions need shared code (envelope interceptor, exception filter, pagination helper, Swagger decorators), the references include a small self-contained implementation. If your project already has its own, Claude uses yours.

These are one opinionated set of conventions. When a project already does something differently and consistently, Claude follows the project and points out the difference.

## Compatibility

Written for NestJS 11 (Express 5), Prisma 7 with a driver adapter, PostgreSQL, and class-validator. Works with any package manager. On older majors Claude flags version-specific advice before applying it.

## License

MIT
