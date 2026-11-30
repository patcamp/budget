# Budget — Pay-Period Tracker

Multi-user pay-period budget dashboard. Tracks spending per semi-monthly pay period with reversible DB-enforced locking, multi-period analytics, recurring expenses, CSV import, investment DCA tracking, and configurable salary/hourly paycheck breakdowns. Users sign in with Supabase Auth (email/password); every table is scoped per-user by `auth.uid()` RLS policies — the database, not the UI, is the data-protection layer.

**Stack:** Next.js 14 (App Router) + TypeScript + Supabase (Postgres + Auth) + Recharts, deployed on Vercel. No ORM/migration CLI, no Tailwind/CSS modules. Unit tests run with Vitest.

## Commands

```bash
npm run dev     # local dev server (http://localhost:3000)
npm run build   # production Next.js build
npm run start   # run production build
npm run lint    # Next.js ESLint
npm test        # vitest run (pure helpers in lib/)
```

## Environment

Requires `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in `.env.local` (see `.env.local.example`). The anon key is safe client-side; access control lives in Supabase RLS.

## Architecture

- `app/` — App Router entry point. `app/layout.tsx` sets metadata and runs a pre-hydration theme script. `app/(app)/layout.tsx` gates on Supabase Auth, fetches all app state via `loadPageData()`, and renders the 4 tab routes (`/`, `/overview`, `/investments`, `/admin`). `app/api/quotes/route.ts` proxies Yahoo Finance quotes server-side.
- `components/api/` — Flat, single-domain Supabase modules (no JSX, no React imports, no cross-imports between `api/` files).
- `components/ui/` — Client components (`"use client"`). Never import `supabase` directly — all DB and quote calls go through `components/api/`.
- `lib/` — Supabase client singleton, schema-mirrored TypeScript types (`types.ts`), themes (`themes.ts`), and pure helpers (`paycheck.ts`, `dates.ts`, `pace.ts`, `csv.ts`, `draftStorage.ts`) with colocated Vitest suites (`*.test.ts`).
- `supabase/` — `schema.sql` is the manual single source of truth for tables, triggers, and RLS policies (run in the Supabase SQL Editor).
- `scripts/generate-theme-css.py` — Regenerates `:root[data-theme="..."]` CSS blocks from `@radix-ui/colors` to stdout.

## Auth & Data Flow

`app/(app)/layout.tsx` checks `getSession()` on mount and subscribes to `onAuthChange`: no session renders `AuthScreen`; a session calls `loadPageData()` (8 parallel queries: `pay_periods`, `categories`, `expenses`, `paycheck_config`, `investments`, `investment_purchases`, `recurring_expenses`, `profiles`). If a new account is missing config, categories, or periods, `setupNewUser()` seeds starter data idempotently and refetches.

All data lives in `useState` in `app/(app)/layout.tsx` and is shared via `useBudgetData()` (wrapped in `ToastProvider`). Every mutation calls `onRefresh` (`loadAll`) for a full refetch — no optimistic UI, no realtime subscriptions, no local cache patching. The session stays in `localStorage` via `supabase-js`, so data fetching is client-side (no server components or middleware).

## Global Invariants

- **Strict layer boundaries:** `components/ui/` never imports `supabase` or `supabase-js` types; `components/api/` modules never import from each other.
- **No hardcoded user-specific data:** Never hardcode names, employers, or salary figures in UI code. Display name/company come from `profiles`; pay figures come from `paycheck_config`.
- **Wrap DB money values in `Number(...)`:** Postgres `numeric(10,2)` values can arrive as strings — always coerce with `Number(...)` before arithmetic.
- **No inline-defined React components:** Define helper components at module scope so React does not remount inputs on every render.
- **Theme tokens, not hardcoded structural hex:** Use inline `style={{...}}` with CSS custom properties from `app/globals.css` (`var(--bg-page)`, `var(--bg-panel)`, `var(--border)`, `var(--text)`, `var(--accent)`, etc.). Reserve `app/globals.css` for resets, theme definitions, and responsive/pseudo-element classes (`720px` breakpoint). Do not add Tailwind or CSS modules.
- **Local calendar dates only:** Use `lib/dates.ts` helpers for `YYYY-MM-DD` dates — never `Date#toISOString().slice(0, 10)`.
- **Manual schema sync:** Keep `lib/types.ts` in 1:1 sync with `supabase/schema.sql`. Append new SQL additively and provide the user the exact statements to run in the Supabase SQL Editor.

## Scoped Cursor Rules

Detailed conventions auto-attach from `.cursor/rules/` when editing matching files:

- `.cursor/rules/app-routing.mdc` — `app/` layout, route pages, URL filter sync, `/api/quotes`
- `.cursor/rules/styling-and-themes.mdc` — CSS variables, 10 themes, status colors, responsive classes
- `.cursor/rules/components-ui.mdc` — UI component contracts, mutation pattern, locking UX
- `.cursor/rules/components-api.mdc` — `components/api/` domain modules and DB write rules
- `.cursor/rules/lib-helpers.mdc` — `lib/` pure helpers, types, and Vitest expectations
- `.cursor/rules/supabase-schema.mdc` — Postgres tables, RLS, triggers, and manual migrations
