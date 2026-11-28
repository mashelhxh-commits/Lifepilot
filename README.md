# LifePilot — Phase 1 (Foundation)

Take control. Make progress.

**Status: written, not yet built or run.** The environment this was produced in had no network access, so
`npm install`, `npm run build`, `npm test` and the SQL migrations have **not** been executed. Run the steps
below first and send me any errors; that is the verification step for this phase.

## What Phase 1 contains

- Next.js 15 (App Router), React 19, TypeScript, Tailwind 3, zod. Shadcn-style primitives are hand-written in
  `src/components/ui` (Radix is added when Phase 2 needs dialogs).
- Design system: midnight dark theme (default) and warm light theme as CSS variables; Instrument Sans.
- Auth: email register/login, email confirmation, password reset, optional Google, logout, session refresh and
  route protection in `src/middleware.ts` (uses `getUser()`, not `getSession()`).
- 7-step skippable onboarding saved in one database transaction (`complete_onboarding`).
- App shell: collapsible desktop sidebar, mobile top bar + bottom nav with a "More" sheet.
- Home: greeting, date, and counts read from your real rows. Empty state when nothing exists.
- Settings: theme (persisted) and sign out.
- Database: all 21 tables, constraints, indexes, RLS on every table, dev seed, RLS isolation test.
- Security headers, safe redirects, generic auth errors, no secrets in client code.
- If Supabase env vars are missing, the app shows `/setup` instead of pretending to work.

## Not built yet (honest list)

Planner, Goals, Habits, Study & Work, Money, Skills, Insights and Pilot AI pages are labelled placeholders
(Phases 2–4). Profile editing, notifications, export, account deletion, PWA install, sharing cards, CSP and
rate limiting are later phases. The right-hand contextual panel is not built. The language setting is stored
but the UI is English only. E2E tests are not written yet.

## Setup

1. Create a Supabase project (Postgres 15+ is required for `ON DELETE SET NULL (column)`).
2. Run `supabase/migrations/0001_schema.sql`, `0002_rls.sql`, `0003_functions.sql` in order
   (SQL editor, or `supabase db push` with the CLI).
3. Auth settings: set **Site URL** to your app URL; add `<site>/auth/callback` to **Redirect URLs**;
   keep **Confirm email** on. For Google, enable the provider, then set `NEXT_PUBLIC_GOOGLE_AUTH_ENABLED=true`.
4. `cp .env.example .env.local` and fill in the URL, anon key and site URL.
5. `npm install && npm run dev`, open http://localhost:3000.

## Verify

```bash
npm run typecheck && npm run lint && npm test && npm run build
```

RLS check: run `supabase/tests/rls_isolation.sql` in the SQL editor of a **dev** project. It creates two fake
users, proves user B cannot read, change, delete or plant data for user A, that users cannot edit their own
`plan`, and that anonymous access is blocked. Everything is rolled back; success prints a notice.

Optional dev data: sign up `demo@lifepilot.dev`, finish onboarding, then run `supabase/seed.sql`.

## Deploy

Push to Git, import into Vercel, add the same env vars, and set `NEXT_PUBLIC_SITE_URL` to the production URL
(also update Supabase Site URL and redirect URLs).

## Decisions I made

- Every user-owned table has `user_id`; child tables use composite foreign keys `(parent_id, user_id)` so a row
  can never reference another user's parent.
- `profiles.plan` is not writable by users (column-level grants), so premium cannot be self-granted.
- Starter goals from onboarding get category `lifestyle` until the user edits them.
- Onboarding "Skip for now" saves whatever was entered so far and marks setup complete.
- "Detail" (simple/detailed) and "structure" (flexible/structured) are two separate choices.
- Habit entries store the user's local calendar date, unique per habit per day.

## Next step

Phase 2: tasks (CRUD, recurrence, calendar), goals with milestones, habits with streaks, focus timer, and the
real Home dashboard. Start it after Phase 1 builds cleanly.
