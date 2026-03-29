# [Project Name]

## Project Overview
[One-sentence description of what this project does and who it's for.]

## Tech Stack
- Next.js 15+ (App Router)
- TypeScript (strict mode)
- React 19
- Tailwind CSS v4 + shadcn/ui
- Supabase (Postgres + Auth)
- Vercel (hosting)

## Architecture
- Route groups: `(marketing)` for public pages, `(app)` for authenticated routes
- Auth: Supabase Auth with [Google OAuth / email magic link]
- Database: Supabase Postgres with Row Level Security (RLS)
- Middleware: session refresh + route protection

## Key Commands
- `npm run dev` — start dev server (localhost:3000)
- `npm run build` — production build
- `npm run lint` — ESLint
- `vercel` — deploy to Vercel

## File Structure
```
src/
  app/
    (marketing)/     # Public pages (landing, pricing)
    (app)/           # Authenticated routes (dashboard, settings)
    api/             # API routes
    layout.tsx       # Root layout
  components/
    ui/              # shadcn/ui components
    layout/          # Nav, sidebar, footer
    [feature]/       # Feature-specific components
  lib/
    supabase/        # Supabase clients (browser, server, admin)
    utils.ts         # Utility functions
  types/
    index.ts         # TypeScript interfaces
```

## Conventions
- Server components by default; `"use client"` only when needed
- TypeScript strict mode — no `any`
- Mobile-first responsive design
- Dark theme default (next-themes)
- Zod for server action input validation
- Path alias: `@/` resolves to `src/`

## Database
- Supabase Postgres with RLS enabled on all tables
- Migrations in `supabase/migrations/`
- Admin client (`SUPABASE_SERVICE_ROLE_KEY`) for server-only operations
- Browser client for client components, server client for RSCs

## Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

## Important Notes
- `.env.local` is gitignored — never commit secrets
- Always use RLS policies; never trust client-side auth alone
- Prefer server components for data fetching
- Use `revalidatePath()` after mutations
