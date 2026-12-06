# Dear Day — run and make it private online

Dear Day is a static website. It works on a computer or phone, and does not need a build step.

## Run it locally

Open `index.html` in a browser, or serve the `outputs` folder with any static file server. For example, if Python is installed, run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

Until you connect a cloud account, entries are kept in this browser's local storage. Use **Settings → Download my data** for a backup. Browser storage is not a cross-device backup.

## Set up private sign-in and sync

The site uses Supabase Auth and a per-user row protected by PostgreSQL row-level security. The browser uses only the project's public anon/publishable key. Never add a `service_role` key, database password, or other secret to this site.

1. Create a Supabase project at [supabase.com](https://supabase.com/) and keep its database password private.
2. In the Supabase dashboard, open **SQL Editor**, paste the SQL below, and run it.
3. In **Authentication → URL Configuration**, add your local URL and your eventual hosted website URL to the allowed redirect URLs. Turn on email confirmation if you want verified accounts.
4. Copy the **Project URL** and the **anon/public** key from the project's API settings into `config.js` (`supabaseUrl` and `supabaseAnonKey`). These two values are intended for browser use; table access is restricted by the SQL policies below.
5. Serve the site over HTTP locally (the Python command above is suitable), open **Settings → Sign in or create account**, and make your account. Check your email if confirmation is enabled.
6. Deploy the contents of this folder to a static host such as Netlify, Vercel, or Cloudflare Pages. Add that site's URL to Supabase's redirect URLs. Keep `config.js` with the public project URL and anon key in the deployed site.

The first time you sign in, existing local journal data is uploaded to your account if it has no cloud row. Signing in on a second device loads that account's saved row. The application saves one private JSON record per user. Photos are resized in the browser before being included in that record. Keep regular exports as an additional backup.

### Database SQL

```sql
create table if not exists public.journal_data (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.journal_data enable row level security;

revoke all on public.journal_data from anon;
grant select, insert, update on public.journal_data to authenticated;

create policy "read own journal" on public.journal_data
  for select to authenticated using ((select auth.uid()) = user_id);

create policy "create own journal" on public.journal_data
  for insert to authenticated with check ((select auth.uid()) = user_id);

create policy "update own journal" on public.journal_data
  for update to authenticated using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);
```

## What's included

- Daily mood check-in, priorities, schedule, notes, gratitude, and a compressed photo memory.
- Monthly and weekly planner, tasks, events, birthdays, reminders, and completion toggles.
- Outfit and memory photo galleries with dates, captions, and tags.
- Searchable dated journal pages, optional prompts, and mood tags.
- Idea notes and a touch-friendly drawing canvas with pen color, size, eraser, clear, and save.
- Vision board, wish list, saved songs and quotes, and flexible daily/weekly routine targets.
- Theme choices, JSON export/import, responsive mobile navigation, and empty states.

The app never autoplays audio. Song links open only when you select them. No private service credentials are included. For a sensitive personal journal, choose a strong unique password, enable email confirmation, and use a private device; the hosted site should use HTTPS (static hosts provide this by default).

For a journal you want only your account to use, create your account first, then disable new user sign-ups in Supabase Authentication settings. Existing sign-in continues to work on your other devices. Keep email confirmation enabled and add only your own email as an account.
