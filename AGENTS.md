# AGENTS.md

## Project
Next.js 16 e-commerce storefront with a Postgres database.
App Router, TypeScript, Tailwind CSS, shadcn/ui, Drizzle ORM, deployed on Vercel.

## Architecture
- `/app/` — Next.js App Router pages and layouts
- `/components/` — shared UI components, named exports only
- `/app/api/` — REST API routes
- `/lib/` — utilities, db client, auth helpers
- `/db/` — Drizzle schema and migrations

## Commands
- Install: pnpm install
- Dev: pnpm dev
- Test: pnpm test
- Lint: pnpm lint && pnpm tsc --noEmit
- Build: pnpm build

## Conventions
- Server components are the default — add "use client" only when strictly necessary
- All form validation uses Zod
- TypeScript strict mode — never use `any`, prefer `unknown` for external data
- Named exports only, no default exports in components
- Absolute imports via `@/` alias, never relative paths across modules

## Hard constraints
- Never modify files in `/db/migrations/` without explicit approval
- Never commit `.env` or `.env.local`
- Never use `useEffect` for data fetching — use server components or TanStack Query
- API endpoints without authentication must be explicitly marked as public in a comment

## Context Budget
- Search for the relevant symbol or route before opening a full file
- Read the file that defines something before files that only consume it
- Don't re-read files already in context unless they may have changed
- Avoid loading large generated or schema files in full unless the task needs it

## Fast Routing Map
| Need              | Read first                          |
|--------------------|--------------------------------------|
| Auth logic         | `lib/auth.ts`, `lib/auth-client.ts` |
| DB schema          | `prisma/schema.prisma` (sections only) |
| Server actions     | `server/actions/` — search symbol first |

## Definition of Done
Before declaring any task complete, run in order:
1. pnpm tsc --noEmit
2. pnpm lint
3. pnpm test
Fix all failures. Do not declare done if any command exits non-zero.