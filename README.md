# FatCat Property Management

Static "launching soon" page at [fatcatpm.com](https://fatcatpm.com) with a name-and-email waitlist. The earlier marketing page is in git history.

## Stack
- Single `index.html` (no bundler, no framework)
- Vanilla JS + CSS (Inter)

## Editing
Edit `index.html` directly. Commit on a feature branch, push, open PR. GitHub Pages auto-deploys from `main`; a Vercel project (fatcatpm.vercel.app) also builds from this repo.

## Forms
Waitlist → Supabase table `fatcatpm_waitlist` (columns: `name`, `email`, `created_at` default now; anon insert-only via RLS). Same project as NOD-ify (`iubxycckgrplbpdbncfk`).

## Related
- [fatcatam.com](https://fatcatam.com)
- [negotiatorsondemand.com](https://negotiatorsondemand.com) — negotiation training app
