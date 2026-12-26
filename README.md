# Lumina Planner

A calm notes, calendar and focus app in one place.

**[Live demo](https://lumina-liart-iota.vercel.app)**

<!-- Add a screenshot: save it as docs/overview.png and uncomment the next line -->
<!-- ![Overview page](docs/overview.png) -->

## Features

- Sign in with an email link, no password
- Monthly calendar with events
- Notes that save as you type
- Search across notes and events
- Focus timer
- Works on phone and desktop
- Demo mode when no database is connected

## Tech stack

React 19, Vite, Supabase (database and sign-in), Framer Motion

There is no separate backend. The browser talks to Supabase, and Row Level Security lets each user reach only their own data.

## Run it locally

```bash
git clone https://github.com/TiwariHarshita/lumini-notes.git
cd lumini-notes
npm install
npm run dev
```

To save real data, run `supabase/schema.sql` in the Supabase SQL editor, then create a `.env` file:

```env
VITE_SUPABASE_URL=your_project_url
VITE_SUPABASE_ANON_KEY=your_anon_key
```
