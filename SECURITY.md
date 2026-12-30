# Security and authentication notes

This document describes the implementation in this repository. It is not a security audit or a guarantee that a deployed instance is secure.

## Authentication components

- **Google OAuth 2.0** is the identity provider.
- **Supabase Auth** orchestrates the OAuth redirect, validates the provider response and maintains the application session.
- **Supabase JavaScript client v2** is loaded in the browser from jsDelivr and created with the project URL and publishable key in `config.js`.
- **Postgres Row Level Security** protects the `student_data` and `daily_history` tables.

## Request and session flow

1. `index.html` loads the Supabase UMD client, `config.js`, then `cloud.js`.
2. `cloud.js` calls `db.auth.getSession()`. If no session is available, it shows the sign-in button.
3. The sign-in handler calls `db.auth.signInWithOAuth({ provider: 'google', options: { redirectTo: ... } })`. Supabase redirects the browser through Google and back to the configured application URL.
4. On return, the Supabase client reads the session. The app derives its local storage key from the authenticated user's ID.
5. Reads and writes to Supabase are made with the client session. Database RLS evaluates `auth.uid()` and only permits rows where `user_id` matches the authenticated user.
6. The client upserts the current dashboard state to `student_data` and a daily summary to `daily_history`.

## Credential and token handling

| Item | Where it is handled | Public? |
|---|---|---|
| Supabase project URL | `config.js` | Yes |
| Supabase publishable key | `config.js` | Yes; intended for browser clients |
| Google OAuth client ID | Supabase Google provider configuration | Not a secret |
| Google OAuth client secret | Supabase provider configuration | No; keep server-side in Supabase |
| Supabase session/access and refresh tokens | Managed by Supabase Auth client/session storage | No; never copy into source control or logs |
| Supabase secret/service-role key | Not required by this browser app | Never expose in browser or Git |

A publishable key does not authorize unrestricted data access by itself. The database's RLS policies are the primary per-user data boundary. Never disable RLS to work around access errors.

## Local persistence and pending writes

The app stores a per-user copy of dashboard state in browser `localStorage`. It marks pending changes with a separate dirty flag and queues cloud writes. Local browser storage is not encrypted by this app and may be accessible to scripts running in the same origin or to someone with access to the browser profile. Avoid using shared/public devices for sensitive personal information and sign out when finished.

## Account deletion

The UI calls the `delete_my_account` Postgres function after explicit typed confirmation. The function deletes the authenticated row from `auth.users`; the foreign-key `on delete cascade` constraints remove the corresponding application data. Review the function's owner and privileges in your own Supabase project before production use.

## Before publishing or deploying

- Inspect all files and commit history for secrets, private tokens, database passwords and OAuth client secrets.
- Keep RLS enabled and test cross-account isolation with two test users.
- Do not log session tokens or personal data.
- Review the Supabase Auth redirect allowlist.
- Treat the privacy notice and data-retention practices as operational responsibilities of the site owner.
