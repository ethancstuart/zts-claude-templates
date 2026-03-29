# [Dashboard Name]

## Project Overview
[One-sentence description: what data does this dashboard visualize and for whom?]

## Tech Stack
- Next.js 15+ (App Router)
- TypeScript (strict mode)
- Tailwind CSS v4 + shadcn/ui
- [Recharts / Tremor / Chart.js] for data visualization
- [Supabase / PostgreSQL / API] as data source
- Vercel (hosting)

## Architecture
- Dashboard layout with sidebar navigation
- Data fetching in server components, passed as props to chart components
- Client components only for interactive filters and chart tooltips
- API routes for any data aggregation that's too expensive for RSCs

## Key Commands
- `npm run dev` — start dev server
- `npm run build` — production build
- `npm run lint` — ESLint
- `npm run seed` — seed database with sample data (if applicable)

## File Structure
```
src/
  app/
    (dashboard)/     # Dashboard pages
      overview/      # Main dashboard view
      [metric]/      # Individual metric deep-dives
    api/
      data/          # Data aggregation endpoints
    layout.tsx
  components/
    charts/          # Chart components (bar, line, pie, etc.)
    filters/         # Date range, category, search filters
    cards/           # Stat cards and KPI displays
    ui/              # shadcn/ui components
  lib/
    data/            # Data fetching and transformation
    utils.ts
  types/
    index.ts         # Data models and chart types
```

## Conventions
- Charts are client components (need interactivity); data fetching is server-side
- All data transformations happen in `lib/data/` — keep components presentation-only
- Use consistent color palettes from Tailwind for chart colors
- Responsive: cards stack on mobile, grid on desktop
- Loading skeletons for all async data

## Data Pipeline
- Source: [describe where data comes from]
- Refresh: [real-time / polling / cron / on-demand]
- Caching: [ISR revalidation / React cache / none]

## Environment Variables
```
DATABASE_URL=
[API_KEY]=
```
