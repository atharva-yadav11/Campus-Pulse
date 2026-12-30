# CampusPulse

A responsive student dashboard for organising attendance, assignments, events, to-dos and wellbeing habits. CampusPulse uses Google sign-in and Supabase so each student can access their own saved dashboard and daily history.

**Live demo:** https://friendly-lily-65c968.netlify.app

## Features

- Google OAuth sign-in through Supabase Auth.
- Personal dashboard data stored in Supabase Postgres.
- Attendance, academic timeline, tasks, events and health-habit tracking.
- Daily snapshots and up to 90 days of history in the dashboard.
- Local browser persistence and a queued cloud-save flow.
- Account sign-out and in-app account/data deletion.
- Responsive layouts for desktop and mobile.

## Technology and tools

| Tool / service | Role in this project |
|---|---|
| HTML5 | Page structure and dashboard markup. |
| CSS | Styling and responsive presentation (styles are included in the HTML). |
| Vanilla JavaScript | Dashboard interactions, local state, persistence and application logic. |
| Supabase Auth | Creates and maintains the signed-in user session. |
| Google OAuth 2.0 | Identity provider used by the Supabase Google sign-in flow. |
| Supabase Database (Postgres) | Stores each user's dashboard state and daily history. |
| PostgreSQL Row Level Security (RLS) | Restricts table access to rows belonging to the authenticated user. |
| Supabase JavaScript client v2 | Browser SDK, loaded from jsDelivr in `index.html`. |
| Netlify | Static website hosting and deployment. |
| Google Fonts | Inter and Pixelify Sans typography. |
| GitHub | Source control and project documentation. |

## Project structure

```text
Campus-Pulse/
├── index.html             # Dashboard markup, styles and browser SDK loading
├── script.js              # Dashboard UI and client-side application logic
├── cloud.js               # Supabase session, cloud persistence and history
├── config.js              # Supabase project URL and browser publishable key
├── privacy.html           # Privacy information page
├── assets/                # Images and interface artwork
└── supabase/
    └── setup.sql          # Database tables, RLS policies and account deletion RPC
```

## Quick start

1. Create a Supabase project.
2. Open the Supabase SQL Editor and run [`supabase/setup.sql`](supabase/setup.sql).
3. Set the Supabase project URL and **publishable** browser key in `config.js`. Never use a secret or service-role key in browser code.
4. Configure Google as an OAuth provider in Supabase. Follow [DEPLOYMENT.md](DEPLOYMENT.md) for the provider and redirect settings.
5. Open the project through a local static web server or deploy it to Netlify. The app uses browser JavaScript and does not require a build step.

## Authentication and data flow

1. The page loads the Supabase JavaScript SDK, `config.js`, and `cloud.js`.
2. `cloud.js` creates a Supabase client and checks for an existing Auth session.
3. If no session exists, the user can start Google OAuth via Supabase Auth. Supabase handles the provider redirect and returns the user to the configured site URL.
4. With a session, the app uses the authenticated user's ID to scope its local storage key and database requests.
5. Dashboard state is upserted into `student_data`; a compact daily snapshot is upserted into `daily_history`.
6. RLS policies use `auth.uid() = user_id` to enforce per-user access in the database, independently of client-side filters.

See [SECURITY.md](SECURITY.md) for credential handling and security notes.

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for the complete Netlify, Supabase and Google OAuth setup, including redirect URLs and production checks.

## Privacy

See [privacy.html](privacy.html). The deployed service stores account identity details and dashboard information in Supabase. Review and update the privacy notice before operating a public instance for other users.

## Important security notes

- `config.js` contains a Supabase URL and a publishable key. A publishable key is designed to be present in browser code; it is not a substitute for database security.
- Never publish Supabase secret/service-role keys, database passwords, Google OAuth client secrets, access tokens, refresh tokens, or private environment files.
- Keep RLS enabled and verify the policies in your own Supabase project before collecting real user data.
- The SQL account-deletion function is privileged; review its ownership and execution permissions before deploying.

## Credits

This repository documents the tools and implementation included in the project. Update this section if you add contributors, third-party assets, or additional services.

## License

No license is currently specified. Unless a license is added, standard copyright restrictions apply to reuse of this repository.
