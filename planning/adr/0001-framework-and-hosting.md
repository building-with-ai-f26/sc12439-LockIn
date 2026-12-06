# ADR-0001: Framework and hosting

Status: Accepted, 2026-12-06. Decision owner: project owner.

## Context

Lock-In Party v1 is a static site on GitHub Pages whose browser code talks to Supabase Postgres directly. PRD v2 section 15 requires a backend-for-frontend: the browser calls only same-origin endpoints, and all authorization, validation and transactions run on the server. GitHub Pages cannot run server code or set security headers beyond HSTS, so the current hosting cannot meet PRD 15, 17 or 18 at all.

PRD 2.3 lets the engineering agent retain an existing framework or pick an equivalent, provided the deviation is recorded.

## Options

1. **Next.js App Router with TypeScript on Vercel** (PRD recommendation). Route handlers for `/api/v1`, server components for protected pages, Vercel Cron for jobs, Vercel Deployment Protection for previews.
2. **Keep the static site, add Supabase Edge Functions** as the backend. Smaller change, but the PRD's cookie-session, CSRF, header and no-store requirements would have to be implemented in Deno functions behind a static host that still cannot set headers on HTML. Two hosting providers, two deploy pipelines.
3. **SvelteKit or Remix on Vercel.** Equivalent capability; no existing code favours either, and the PRD's suggested repository layout, tooling and skills available to the builder are Next.js-shaped.

## Decision

Option 1. Next.js 15 App Router, TypeScript strict, Tailwind CSS with the PRD 14 tokens, Zod for every request body, Drizzle for migrations and queries, Vitest and Playwright, deployed on Vercel.

The existing public repo stays frozen as the course artifact and keeps serving the product page. v2 is built in a new private repository.

## Consequences

- One codebase, one deploy, one place for headers, cookies and CSRF. Meets PRD 15.2 and 18.4 directly.
- Introduces a build step and a dependency tree where v1 had none. CI with dependency scanning is required (PRD 21.3).
- Vercel Cron is coarse. Jobs must stay idempotent and reconcile overdue state, which the v1 Whoop sync already taught (AGENTS.md).
- Vercel's free tier has limits on cron frequency and function duration; the Pro plan may be needed once real users arrive. Cost is otherwise near zero at friend-group scale.
- Reversible: the domain layer under `src/server` has no Next.js imports, so the HTTP shell could be swapped later.
