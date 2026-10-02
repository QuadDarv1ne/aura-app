# Aura

Aura is a calm, practical place to plan your day. Keep tasks, appointments, and imported calendar events together in one workspace, with flexible calendar views and light or dark appearance.

Create task lists, set due dates and recurring tasks, manage color-coded calendars, and import events from `.ics` files.

## Screenshots

![Aura's task and calendar workspace](screenshots/main_page.png)

_The main workspace_

![Aura in dark mode](screenshots/dark_mode.png)

_Dark mode_

![Aura's calendar import dialog](screenshots/import_ics.png)

_Importing events from an `.ics` file_

## Run locally

You’ll need [Node.js](https://nodejs.org/) and a Supabase project.

1. Install dependencies with `npm install`.
2. Create `.env.local` in the project root with your Supabase project URL and public key, then run [`supabase/schema.sql`](supabase/schema.sql) in the Supabase SQL Editor. Enable Email sign-in and add `http://localhost:5173/` to the allowed redirect URLs.

   ```env
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-public-key
   ```

3. Run `npm run dev` and open the local URL printed in the terminal. Create an account or sign in to use your workspace.

Never use a service-role key in `.env.local`; `VITE_` values are exposed in the browser. Supabase Row Level Security keeps workspace data scoped to the signed-in user.
