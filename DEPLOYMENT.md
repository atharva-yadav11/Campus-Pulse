# Deployment guide

CampusPulse is a static front-end. The supplied project has no build command or server-side application; Netlify can publish the folder directly.

## 1. Create and configure Supabase

1. Create a Supabase project and note its project URL and browser publishable key.
2. Run `supabase/setup.sql` in the Supabase SQL Editor.
3. Put the project URL and publishable key in `config.js`.
4. Confirm that both tables have Row Level Security enabled and that the policies only allow the authenticated user's own `user_id`.

## 2. Configure Google sign-in

1. In Google Cloud Console, create or select a project and configure the OAuth consent screen.
2. Create an OAuth 2.0 Web application client.
3. In Supabase Dashboard, open Authentication → Providers → Google and enable Google.
4. Copy the Google client ID and client secret into the Supabase provider settings. Keep the client secret in Supabase only; never add it to this repository or browser code.
5. In Google Cloud's authorized redirect URIs, add the callback URL shown by Supabase (typically `https://<project-ref>.supabase.co/auth/v1/callback`).
6. In Supabase Authentication URL Configuration, set the production Site URL and add the deployed site's exact redirect URL to the allowed redirect URLs.

## 3. Deploy with Netlify

1. Sign in to Netlify and choose **Add new site → Import an existing project** to connect this GitHub repository, or use Netlify Drop to upload the project folder.
2. Set the publish directory to the folder containing `index.html` (repository root after the files are uploaded).
3. No build command is required for the current static project.
4. After deployment, add the Netlify URL to Supabase's allowed redirect URLs and Google OAuth authorized JavaScript origins as appropriate.
5. Test Google sign-in, page refresh, data saving, history, sign-out and account deletion.

## 4. Update credentials safely

The browser requires a Supabase project URL and publishable key in `config.js`. These values are intentionally public. Do not put a Supabase secret/service-role key, database password, Google OAuth client secret, or user token in this file.

## 5. Production checklist

- [ ] Confirm the SQL setup ran successfully.
- [ ] Confirm RLS is enabled and test that one account cannot read or modify another user's records.
- [ ] Confirm Google OAuth callback and redirect URLs match the deployed domain.
- [ ] Test account deletion and verify cascading data deletion.
- [ ] Review the privacy notice and provide a contact route for data/privacy questions.
- [ ] Use HTTPS and keep third-party dependencies current.
- [ ] Verify the Netlify deploy and browser console for errors.
