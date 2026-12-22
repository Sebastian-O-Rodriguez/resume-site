# resume-site

Personal resume site for Sebastian Rodriguez.

## Architecture

An Astro site with Tailwind CSS and GSAP, built to a static bundle and served
on Vercel via the `@astrojs/vercel` adapter (plus Vercel Analytics). A small
first-party analytics layer runs on Supabase: a Deno Edge Function
(`record-event`) accepts `pageview`/`click` events and inserts them into a
Postgres table protected by Row-Level Security (anonymous inserts only, no
anonymous reads).

```mermaid
flowchart LR
    SRC[src/pages/*.astro] --> BUILD[astro build]
    BUILD --> STATIC[static / Vercel]
    BROWSER[visitor] -->|pageview / click| FN[record-event<br/>Edge Function]
    FN --> DB[(Supabase Postgres<br/>analytics_events, RLS)]
    DB --> VIEW[daily_events<br/>rollup view]
```

## Status

- **State:** active — personal portfolio site.
- **Deployed:** live at https://sebastianr.dev (Vercel, static).
- **Run:** `npm run dev` (local); `npm run build`; `npm run pdf` (resume PDF).
- **Linear (2026-12-19):** project remains active. The cost cleanup archived 42
  already-terminal issues, but 23 historically archived Todo/Backlog issues
  still represent unfinished scope; no project/repository archival or new
  completion claim was made.
- **Cost controls:** free Vercel/Supabase hosting, analytics and local development
  are preserved. Optional paid Studio AI is off via `openai_api_key = ""` in
  `supabase/config.toml`; Studio itself remains enabled. Deliberate operator
  reactivation requires restoring `"env(OPENAI_API_KEY)"` and restarting the
  local Supabase stack; this can incur paid-provider usage.
- **Remaining account work:** `GUA-912` owns provider-console access, billing and
  key-revocation evidence; configuration changes do not establish cancellation
  or zero ongoing bills. `GUA-905` remains the portfolio closure gate. New
  paused work resumes only with explicit operator authorization and re-scoping.

## Disclosure

This is a personal portfolio artifact, not a commercial product. The site is
static and has no backend for user content, no accounts, and no payments.

The only analytics are first-party: a Supabase-backed event log (`pageview`,
`click`) and Vercel Analytics. The event log is deliberately bounded — it
accepts two event types only, is RLS-gated (anonymous insert-only, no
anonymous read), and uses only the publishable anon key (no service-role key
anywhere in the client).