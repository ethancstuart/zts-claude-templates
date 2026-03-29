# [Automation Name]

## Project Overview
[One-sentence description: what does this automate and what triggers it?]

## Tech Stack
- Node.js / TypeScript
- [Vercel Cron / GitHub Actions / standalone cron] for scheduling
- [Resend / SendGrid] for email notifications
- [Supabase / PostgreSQL] for state persistence
- [Stripe / Slack / etc.] for integrations

## Architecture
- Cron jobs run on a schedule via Vercel Cron or GitHub Actions
- Webhook endpoints receive events from external services
- Each automation is a standalone function with clear inputs/outputs
- State is persisted in the database to prevent duplicate processing

## Key Commands
- `npm run dev` — start dev server (for webhook testing)
- `npm run build` — production build
- `npm run test` — run automation tests
- `npm run trigger [job-name]` — manually trigger a specific job

## File Structure
```
src/
  app/
    api/
      cron/
        [job-name]/route.ts   # Cron job endpoints
      webhooks/
        [service]/route.ts     # Webhook receivers
  lib/
    jobs/              # Job logic (pure functions)
    integrations/      # Third-party API clients
    utils.ts
  types/
    index.ts
```

## Conventions
- Every cron route checks `Authorization: Bearer $CRON_SECRET`
- Webhooks verify signatures before processing
- Idempotency: check for duplicate events before processing
- All jobs log start/end/error to console (picked up by Vercel logs)
- Rate limiting on all external API calls
- Never store secrets in code — use environment variables

## Scheduling
```json
// vercel.json
{
  "crons": [
    { "path": "/api/cron/[job-name]", "schedule": "0 9 * * *" }
  ]
}
```

## Environment Variables
```
CRON_SECRET=
[SERVICE]_API_KEY=
DATABASE_URL=
```

## Error Handling
- Jobs catch all errors and report to [Sentry / logging service]
- Failed jobs do not retry automatically — investigate root cause first
- Email alerts on critical job failures
