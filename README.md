# Mood Tracker

A web app for quick daily mood check-ins. Users sign up, pick how they feel on a five-point scale (Struggling to Thriving), add an optional note, and see their history and trends on a chart.

**Live demo:** https://v0-mood-tracking-app-tau.vercel.app

## Features

- Email sign-up and login with Supabase Auth
- Five-point mood check-in with an optional note
- Mood history list and a trend chart
- Each user only sees their own entries (Postgres row level security)

## Tech stack

Next.js (App Router) · TypeScript · Supabase (Auth and Postgres) · Recharts · Tailwind CSS · shadcn/ui

## Database

`scripts/001_create_mood_entries.sql` creates the `mood_entries` table (mood 1 to 5, note, timestamp, linked to the user) and turns on row level security so users can read and write only their own rows.

## Run it locally

1. Create a Supabase project and run `scripts/001_create_mood_entries.sql` in its SQL editor.
2. Add a `.env.local` file:

   ```
   NEXT_PUBLIC_SUPABASE_URL=your-project-url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```

3. Install and start:

   ```bash
   pnpm install
   pnpm dev
   ```

Open http://localhost:3000.
