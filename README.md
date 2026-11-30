# Budget — Pay-Period Tracker

A multi-user budget dashboard that tracks spending per semi-monthly pay period, with DB-enforced period locking, daily safe-to-spend pacing, recurring fixed expenses, CSV statement import, investment DCA tracking, and configurable salary or hourly paycheck breakdowns.

Stack: **Next.js 14 (App Router) + TypeScript + Supabase (Postgres + Auth) + Recharts**, deployed on **Vercel**.

---

## 1. Set up Supabase (fresh project)

1. Go to [supabase.com](https://supabase.com) and create a new project.
2. In the left sidebar, go to **SQL Editor > New query**.
3. Paste the entire contents of `supabase/schema.sql` and click **Run**.
   - Creates all tables (`profiles`, `pay_periods`, `categories`, `expenses`, `paycheck_config`, `investments`, `investment_purchases`, `recurring_expenses`), lock and ownership triggers, and per-user `auth.uid()` RLS policies.
   - If you get an error about `gen_random_uuid()`, run `create extension if not exists pgcrypto;` first.
4. Go to **Project Settings > API** and copy:
   - **Project URL** (`https://xxxxx.supabase.co`)
   - **Project API keys > anon public** (`eyJ...`)

---

## 2. Run locally

```bash
npm install
cp .env.local.example .env.local
```

Edit `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...your key...
```

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and register an account. New accounts automatically seed starter categories, a paycheck configuration from signup details, and an initial pay period.

### Scripts

```bash
npm run dev     # local dev server
npm run build   # production build
npm run start   # run production build
npm run lint    # ESLint
npm test        # Vitest unit tests (lib/ pure helpers)
```

---

## 3. Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and import the repository.
2. Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` under **Environment Variables**.
3. Click **Deploy**. Every push to `main` auto-redeploys.

---

## How it works

### Navigation tabs

Four routes under `app/(app)/`: **This Period** (`/`), **Overview** (`/overview`), **Investments** (`/investments`), and **Admin** (`/admin`). All data is fetched once in `app/(app)/layout.tsx` (`loadPageData()` — 8 parallel queries) and shared via React context.

### This Period (`/`)

Day-to-day tracking for the active pay period. Shows a sticky surplus hero with daily safe-to-spend pace, summary cards (Paycheck, Spent with exact cents, Budget), optional hourly day/night hours editor, **Add Expense** form (inline on desktop, bottom sheet on mobile, with `sessionStorage` draft persistence), CSV statement import, collapsible searchable **Statement** with inline editing, budget-vs-actual bar chart, and expandable category tiles. Period and category filters sync to `?period=&category=`.

- **Lock This Period** hides/disables edit controls in the UI and enforces read-only protection via Postgres triggers. **Unlock to Edit** reverses it anytime.
- **+ New Pay Period** creates the next 14-day period, carries paycheck/hours settings forward, and auto-inserts active recurring expense templates.

### Overview (`/overview`)

Read-only multi-period analysis. Select periods via presets (**Last 3**, **Last 6**, **All Time**) or individual toggles (synced to `?periods=`). Displays average paycheck/spend/surplus, income-vs-actual trend chart, per-category over-budget frequency, and CSV transaction export.

### Investments (`/investments`)

Log buys (by dollars or shares) against a ticker + account. Repeated buys merge into one holding with weighted average cost while retaining full purchase history (with undo) and optional pay-period linking. Live prices come from Yahoo Finance via `/api/quotes` (stocks, ETFs, mutual funds like `FXAIX`/`VTSAX`, crypto like `BTC-USD`).

### Admin (`/admin`)

Six sub-tabs:

- **Paycheck** — Salary or Hourly mode (base rate, flat or % night differential, default day/night hours), pre-tax deductions, tax rates, account allocations, real-time preview, and bulk apply to unlocked periods.
- **Pay Periods** — Inline edit or delete unlocked periods (with expense-count warning).
- **Categories** — Add, edit, recolor, reorder, or delete unused categories.
- **Recurring** — Manage per-period fixed/recurring expense templates auto-inserted when creating a new period.
- **Profile** — Edit display name and company.
- **Theme** — Choose from 10 built-in Radix-derived themes.

---

## Project structure

```
budget/
├── app/
│   ├── (app)/
│   │   ├── layout.tsx            # auth gate, loadPageData(), context, nav shell
│   │   ├── page.tsx              # This Period (/) + ?period=&category= sync
│   │   ├── overview/page.tsx     # Overview (/overview) + ?periods= sync
│   │   ├── investments/page.tsx  # Investments (/investments)
│   │   └── admin/page.tsx        # Admin (/admin)
│   ├── api/quotes/route.ts       # authenticated Yahoo Finance proxy
│   ├── layout.tsx                # root HTML shell + pre-hydration theme script
│   └── globals.css               # resets, 10 themes, 720px responsive classes
├── components/
│   ├── api/                      # single-domain Supabase modules (no JSX)
│   │   ├── admin.ts
│   │   ├── auth.ts
│   │   ├── categories.ts
│   │   ├── dashboard.ts
│   │   ├── data.ts               # loadPageData() — 8 parallel queries
│   │   ├── expenses.ts
│   │   ├── investments.ts
│   │   ├── onboarding.ts
│   │   ├── periods.ts
│   │   ├── quotes.ts
│   │   └── recurring.ts
│   └── ui/                       # client components (no direct Supabase imports)
│       ├── AddExpenseForm.tsx
│       ├── AdminPanel.tsx
│       ├── AuthScreen.tsx
│       ├── CategoryTile.tsx
│       ├── CsvImportModal.tsx
│       ├── Dashboard.tsx
│       ├── InvestmentPanel.tsx
│       ├── LoadingSkeleton.tsx
│       ├── Overview.tsx
│       ├── PayPeriodPicker.tsx
│       ├── PeriodFilter.tsx
│       ├── Statement.tsx
│       └── Toast.tsx
├── lib/
│   ├── csv.ts / csv.test.ts
│   ├── dates.ts / dates.test.ts
│   ├── draftStorage.ts / draftStorage.test.ts
│   ├── pace.ts / pace.test.ts
│   ├── paycheck.ts / paycheck.test.ts
│   ├── supabase.ts               # Supabase client singleton
│   ├── themes.ts                 # theme metadata & validation
│   └── types.ts                  # TypeScript interfaces mirroring schema.sql
├── scripts/
│   └── generate-theme-css.py     # regenerates theme CSS blocks from @radix-ui/colors
├── supabase/
│   ├── schema.sql                # full DB schema, triggers & RLS policies
│   └── backlog_data.sql          # optional historical backfill SQL
├── .cursor/rules/                # glob-scoped Cursor rules (.mdc)
├── AGENTS.md                     # always-on AI agent project guide
└── package.json
```

---

## AI / Cursor documentation

Project conventions for Cursor and other AI coding tools live in [`AGENTS.md`](AGENTS.md) (always-on overview and global invariants) and `.cursor/rules/*.mdc` (file-scoped rules that auto-attach when editing matching areas of the codebase).
